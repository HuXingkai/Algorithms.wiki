## 记一次 “No converter found for return value of type”异常

### 一、缘由

问题的缘由，来自springboot应用中一个第三方jar包的引入。引入完之后，发现调用jar包中提供的服务，报了如下异常：

~~~java
org.springframework.http.converter.HttpMessageNotWritableException: No converter found for return value of type: class com.huawei.it.foundation.bizservice.common.vo.ResultVO
	at org.springframework.web.servlet.mvc.method.annotation.AbstractMessageConverterMethodProcessor.writeWithMessageConverters(AbstractMessageConverterMethodProcessor.java:220) ~[spring-webmvc-5.2.15.RELEASE.jar:5.2.15.RELEASE]
	at org.springframework.web.servlet.mvc.method.annotation.RequestResponseBodyMethodProcessor.handleReturnValue(RequestResponseBodyMethodProcessor.java:181) ~[spring-webmvc-5.2.15.RELEASE.jar:5.2.15.RELEASE]
~~~

然后搜索了相关的异常，给出的常见原因如下：

Typically, this exception occurs when Spring fails to fetch the properties of a returned object.
The most typical cause of this exception is usually that the **returned object doesn't have any public getter methods for its properties**.By default, Spring Boot relies on the [Jackson library](https://www.baeldung.com/jackson) to do all the heavy lifting of serializing/deserializing request and response objects.So, another **common cause of our exception could be missing or using the wrong Jackson dependencies**.

In short, the general guideline for such an exception is to check for the presence of:

- Default constructor

- Getters

- Jackson dependencies

  Please bear in mind that the [exception type](https://github.com/spring-projects/spring-framework/commit/c32299f734521e907585de50d70a46dcd8018f13#diff-ea43e736983102ff93143d5a8e5a0e63837233bafa3a5f8bae78256211ed9113) has changed from *java.lang.IllegalArgumentException* to *org.springframework.http.converter.HttpMessageNotWritableException.*

  参考地址：https://www.baeldung.com/spring-no-converter-found

总结来说，就是先检查下报No Convert的类（上述异常中是ResultVO）是否有getter方法、以及项目里面是否有jackson的依赖。
按照此说法，检查了一下我们的项目：项目中使用了额lombok，所以getter、setter方法是自动生成的，并没有问题。项目的依赖中，也明确依赖了jakson的相关jar包。（主要是jackson-core、jackson-databind）

这就尴尬了。找了提供jar包的团队，人家说我们的工程没问题啊，其他人使用也是没问题的。然后一顿对比maven 依赖版本、排包，改间接依赖为主动依赖......不幸的是，一顿操作猛如虎，定睛一看原地杵。

### 二、破题

既然都说没问题，咱就到异常的源码去，看看到底发生了什么吧。毕竟代码是不会骗人的。
我们到报这个错的异常中去（HttpMessageNotWritableException）**AbstractMessageConverterMethodProcessor.java:220**: AbstractMessageConverterMethodProcessor.writeWithMessageConverters

~~~java
HttpServletRequest request = inputMessage.getServletRequest();
List<MediaType> acceptableTypes = getAcceptableMediaTypes(request);
List<MediaType> producibleTypes = getProducibleMediaTypes(request, valueType, targetType);
if (body != null && producibleTypes.isEmpty()) {
	throw new HttpMessageNotWritableException(
		"No converter found for return value of type: " + valueType);
}
~~~

![image-20220307165601761](http://image.huawei.com/tiny-lts/v1/images/225b5468b2735618b70c33b755cd73d2_1987x1113.png)

错误的原因，是这个producibleTypes为空。这个东西是干什么用的呢？他其实就是[web的内容协商机制](https://blog.csdn.net/qq_29718835/article/details/117150459)。简单的说，就是客户端接收能力的不同，服务端返回不同媒体类型的数据。举例来说，就是前端希望服务端返回JSON格式的数据，但是服务端并没有找到对应的converter去转换，所以这里就报了异常。既然producibleTypes为空，那我们进到获取它的方法中去：

~~~java
protected List<MediaType> getProducibleMediaTypes(HttpServletRequest request, Class<?> valueClass, 		@Nullable Type targetType) {
	Set<MediaType> mediaTypes =(Set<MediaType>)   request.getAttribute(HandlerMapping.PRODUCIBLE_MEDIA_TYPES_ATTRIBUTE);
    if (!CollectionUtils.isEmpty(mediaTypes)) {
        return new ArrayList<>(mediaTypes);
    }
    else if (!this.allSupportedMediaTypes.isEmpty()) {
        List<MediaType> result = new ArrayList<>();
        for (HttpMessageConverter<?> converter : this.messageConverters) {
            if (converter instanceof GenericHttpMessageConverter && targetType != null) {
                if (((GenericHttpMessageConverter<?>) converter).canWrite(targetType, valueClass, null)) {
                    result.addAll(converter.getSupportedMediaTypes());
                }
            }
            else if (converter.canWrite(valueClass, null)) {
                result.addAll(converter.getSupportedMediaTypes());
            }
        }
        return result;
    }
    else {
        return Collections.singletonList(MediaType.ALL);
    }
}
~~~

从代码中可以看到，这里有个foreach 的循环，遍历了this.messageConverters。如果当前converter能转换为GenericHttpMessageConverter，targeType!=null，并且可以进行转换。则表明这个converter可以使用。则放到返回的result List中。而方法getProducibleMediaTypes返回是空。也就是说明this.messageConverters中没有一个满足使用的converter。

我们打个断点，看看this.messageConverters：
![image-20220307205021270](http://image.huawei.com/tiny-lts/v1/images/a2e854a39574bab4f9ef14ae1f4bf9f0_1498x1049.png)

这里面只有4个converter。如果熟悉内容协商机制的小伙伴应该看出问题了。[Spring默认是给我们初始化了了8个converter的](https://www.baeldung.com/spring-httpmessageconverter-rest)：By default, the following *HttpMessageConverter*s instances are pre-enabled:

- *ByteArrayHttpMessageConverter* – converts byte arrays
- *StringHttpMessageConverter* – converts Strings
- *ResourceHttpMessageConverter* – converts *org.springframework.core.io.Resource* for any type of octet stream
- *SourceHttpMessageConverter* – converts *javax.xml.transform.Source*
- *FormHttpMessageConverter* – converts form data to/from a *MultiValueMap<String, String>*.
- *Jaxb2RootElementHttpMessageConverter* – converts Java objects to/from XML (added only if JAXB2 is present on the classpath)
- ***MappingJackson2HttpMessageConverter*** – converts JSON (added only if Jackson 2 is present on the classpath)
- ***MappingJacksonHttpMessageConverter*** – converts JSON (added only if Jackson is present on the classpath)
- *AtomFeedHttpMessageConverter* – converts Atom feeds (added only if Rome is present on the classpath)
- *RssChannelHttpMessageConverter* – converts RSS feeds *(added only if Rome is present on the classpath)*

可以看到，MappingJackson2HttpMessageConverter和MappingJacksonHttpMessageConverter，就是为了转换JSON用的，this.messageConverters也确实缺少这些。然后从说明（added only if Jackson is present on the classpath）来看，也解释了上面提到的，要引入Jackson依赖的缘由。

既然是spring的converter的初始化出现了异常，那我们就要看看这个东西是谁负责生成出来的。这里就涉及到springboot的MVC相关知识了。[spring boot其实是为spring mvct提供了默认的配置的](added only if Jackson is present on the classpath)。

The auto-configuration adds the following features on top of Spring’s defaults:

- Inclusion of `ContentNegotiatingViewResolver` and `BeanNameViewResolver` beans.
- Support for serving static resources, including support for WebJars (covered [later in this document](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#web.servlet.spring-mvc.static-content)).
- Automatic registration of `Converter`, `GenericConverter`, and `Formatter` beans.
- Support for `HttpMessageConverters` (covered [later in this document](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#web.servlet.spring-mvc.message-converters)).
- Automatic registration of `MessageCodesResolver` (covered [later in this document](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#web.servlet.spring-mvc.message-codes)).
- Static `index.html` support.
- Automatic use of a `ConfigurableWebBindingInitializer` bean (covered [later in this document](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#web.servlet.spring-mvc.binding-initializer)).

负责springboot自动配置mvc的类是WebMvcAutoConfiguration 。如果想客制化一些MVC相关的配置（interceptors, formatters, view controllers, and other features），可以

* 实现WebMvcConfigurer接口
* 继承**WebMvcConfigurationSupport**

我们看下WebMvcAutoConfiguration：

~~~java
@Configuration
@ConditionalOnWebApplication(type = Type.SERVLET)
@ConditionalOnClass({ Servlet.class, DispatcherServlet.class, WebMvcConfigurer.class })
@ConditionalOnMissingBean(WebMvcConfigurationSupport.class)
@AutoConfigureOrder(Ordered.HIGHEST_PRECEDENCE + 10)
@AutoConfigureAfter({ DispatcherServletAutoConfiguration.class,
        TaskExecutionAutoConfiguration.class, ValidationAutoConfiguration.class })
public class WebMvcAutoConfiguration {
    //...省略
    /**
     * Configuration equivalent to {@code @EnableWebMvc}.
     */
    @Configuration
    public static class EnableWebMvcConfiguration extends DelegatingWebMvcConfiguration {
        private final WebMvcProperties mvcProperties;
        private final ListableBeanFactory beanFactory;
        private final WebMvcRegistrations mvcRegistrations;
        public EnableWebMvcConfiguration(
                ObjectProvider<WebMvcProperties> mvcPropertiesProvider,
                ObjectProvider<WebMvcRegistrations> mvcRegistrationsProvider,
                ListableBeanFactory beanFactory) {
            this.mvcProperties = mvcPropertiesProvider.getIfAvailable();
            this.mvcRegistrations = mvcRegistrationsProvider.getIfUnique();
            this.beanFactory = beanFactory;
        }
        @Bean
	   @Override
		public RequestMappingHandlerAdapter requestMappingHandlerAdapter(
				@Qualifier("mvcContentNegotiationManager") ContentNegotiationManager contentNegotiationManager,
				@Qualifier("mvcConversionService") FormattingConversionService conversionService,
				@Qualifier("mvcValidator") Validator validator) {
			RequestMappingHandlerAdapter adapter = super.requestMappingHandlerAdapter(contentNegotiationManager,conversionService, validator);
adapter.setIgnoreDefaultModelOnRedirect(this.mvcProperties == null || this.mvcProperties.isIgnoreDefaultModelOnRedirect());
			return adapter;
		}
        @Bean
        @Primary
        @Override
        public RequestMappingHandlerMapping requestMappingHandlerMapping() {
            // Must be @Primary for MvcUriComponentsBuilder to work
            return super.requestMappingHandlerMapping();
        }
        @Override
        protected RequestMappingHandlerMapping createRequestMappingHandlerMapping() {
            if (this.mvcRegistrations != null
                    && this.mvcRegistrations.getRequestMappingHandlerMapping() != null) {
                return this.mvcRegistrations.getRequestMappingHandlerMapping();
            }
            return super.createRequestMappingHandlerMapping();
        }
    }
~~~

requestMappingHandlerAdapter bean中：有这样一个方法：super.requestMappingHandlerAdapter(contentNegotiationManager,conversionService, validator);跟进到方法中，发现其调用了adapter.setMessageConverters(getMessageConverters())方法。我们到getMessageConverters()看下：

~~~java
protected final List<HttpMessageConverter<?>> getMessageConverters() {
    if (this.messageConverters == null) {
        this.messageConverters = new ArrayList<>();
        configureMessageConverters(this.messageConverters);
        if (this.messageConverters.isEmpty()) {
            addDefaultHttpMessageConverters(this.messageConverters);
        }
        extendMessageConverters(this.messageConverters);
    }
    return this.messageConverters;
	}
~~~

configureMessageConverters和extendMessageConverters是两个空方法，用于客制化的继承。重点在addDefaultHttpMessageConverters：

~~~java
protected final void addDefaultHttpMessageConverters(List<HttpMessageConverter<?>> messageConverters) {
    messageConverters.add(new ByteArrayHttpMessageConverter());
    messageConverters.add(new StringHttpMessageConverter());
    messageConverters.add(new ResourceHttpMessageConverter());
    messageConverters.add(new ResourceRegionHttpMessageConverter());
    try {
        messageConverters.add(new SourceHttpMessageConverter<>());
    }
    catch (Throwable ex) {
        // Ignore when no TransformerFactory implementation is available...
    }
    messageConverters.add(new AllEncompassingFormHttpMessageConverter());

    if (romePresent) {
        messageConverters.add(new AtomFeedHttpMessageConverter());
        messageConverters.add(new RssChannelHttpMessageConverter());
    }

    if (jackson2XmlPresent) {
        Jackson2ObjectMapperBuilder builder = Jackson2ObjectMapperBuilder.xml();
        if (this.applicationContext != null) {
            builder.applicationContext(this.applicationContext);
        }
        messageConverters.add(new MappingJackson2XmlHttpMessageConverter(builder.build()));
    }
    else if (jaxb2Present) {
        messageConverters.add(new Jaxb2RootElementHttpMessageConverter());
    }

    if (jackson2Present) {
        Jackson2ObjectMapperBuilder builder = Jackson2ObjectMapperBuilder.json();
        if (this.applicationContext != null) {
            builder.applicationContext(this.applicationContext);
        }
        messageConverters.add(new MappingJackson2HttpMessageConverter(builder.build()));
    }
    else if (gsonPresent) {
        messageConverters.add(new GsonHttpMessageConverter());
    }
    else if (jsonbPresent) {
        messageConverters.add(new JsonbHttpMessageConverter());
    }

    if (jackson2SmilePresent) {
        Jackson2ObjectMapperBuilder builder = Jackson2ObjectMapperBuilder.smile();
        if (this.applicationContext != null) {
            builder.applicationContext(this.applicationContext);
        }
        messageConverters.add(new MappingJackson2SmileHttpMessageConverter(builder.build()));
    }
    if (jackson2CborPresent) {
        Jackson2ObjectMapperBuilder builder = Jackson2ObjectMapperBuilder.cbor();
        if (this.applicationContext != null) {
            builder.applicationContext(this.applicationContext);
        }
        messageConverters.add(new MappingJackson2CborHttpMessageConverter(builder.build()));
    }
}
~~~

这里就很清晰了，springboot默认为mvc配置了很多converter。这里的if语句：if (jackson2Present) {} 也呼应了前文（added only if Jackson is present on the classpath）。

此外，我们注意到WebMvcAutoConfiguration类头上有一个注解：@ConditionalOnMissingBean(WebMvcConfigurationSupport.class)表示如果spring容器中没有注入WebMvcConfigurationSupport类或者其子类实现时才注入改配置。而WebMvcConfigurationSupport是mvc能力的主要配置类,一般将@EnableWebMvc加到应用启动类来开启mvc能力,或者使用另外一种高级实现,直接从此类扩展并根据需要重写方法。我们在项目启动的日志里搜一下这个bean：

~~~java
WebMvcAutoConfiguration:
      Did not match:
         - @ConditionalOnMissingBean (types: org.springframework.web.servlet.config.annotation.WebMvcConfigurationSupport; SearchStrategy: all) found beans of type 'org.springframework.web.servlet.config.annotation.WebMvcConfigurationSupport' springMvcConfiguration (OnBeanCondition)
      Matched:
         - @ConditionalOnClass found required classes 'javax.servlet.Servlet', 'org.springframework.web.servlet.DispatcherServlet', 'org.springframework.web.servlet.config.annotation.WebMvcConfigurer' (OnClassCondition)
         - found 'session' scope (OnWebApplicationCondition)
~~~

从启动日志里，可以明显看到，由于容器中注入了一个springMvcConfiguration的bean（WebMvcConfigurationSupport的子类），springboot并没有开启自动的配置。我们找一个这个bean：springMvcConfiguration。通过定位，这个类确实是我们的第三方的jar包引入的！也就是说这个定制的mvc配置，看起来仿佛是引起我们项目报错的原因：“[当通过继承 WebMvcConfigurationSupport 的形式来实现 MVC 配置时，会对 Spring Boot 默认的 MVC 配置进行顶替。一旦进行顶替，Spring Boot 默认提供的那些约定优于配置的功能可能就会失效，比如静态资源访问不到、返回数据不成功，当然还有开篇提到的参数绑定失效的问题](https://blog.51cto.com/u_15254813/2855616)”。

我们验证一下，先把第三方的dependency去掉 --> 在自己项目里的加上RestController接口并调用 --> 正常返回。
重新加上第三方的dependency依赖 --> 调用自己项目里的RestController接口 --> No Converter异常。

但是还有个疑问没有解决：为什么人家项目自己的代码，可以正常的运行呢？

### 三、深入

为了验证，我去掉了第三方的依赖，在自己的项目里通过相同的方式（继承WebMvcConfigurationSupport类）添加了自定义的配置（完全照抄了jar包中的bean：springMvcConfiguration）。启动项目，同样由于已经有了WebMvcConfigurationSupport的bean。自动化的配置bean：WebMvcAutoConfiguration NOT Match。这时候再调用自己的RestController接口，**返回正常！！！**这说明，同样的配置类，在自己的项目中使用，是没有问题的。但是以jar包的形式提供出去，就会导致mvc 的自动化配置异常！

既然是WebMvcConfigurationSupport搞得鬼，我么深入一下，看看这个类里面都做了什么：

~~~java
/**
 * This is the main class providing the configuration behind the MVC Java config.
 * It is typically imported by adding {@link EnableWebMvc @EnableWebMvc} to an
 * application {@link Configuration @Configuration} class. An alternative more
 * advanced option is to extend directly from this class and override methods as
 * necessary, remembering to add {@link Configuration @Configuration} to the
 * subclass and {@link Bean @Bean} to overridden {@link Bean @Bean} methods.
 * For more details see the javadoc of {@link EnableWebMvc @EnableWebMvc}.
 */
public class WebMvcConfigurationSupport implements ApplicationContextAware, ServletContextAware {
    //...省略
    @Bean
	@SuppressWarnings("deprecation")
	public RequestMappingHandlerMapping requestMappingHandlerMapping(
			@Qualifier("mvcContentNegotiationManager") ContentNegotiationManager contentNegotiationManager,
			@Qualifier("mvcConversionService") FormattingConversionService conversionService,
			@Qualifier("mvcResourceUrlProvider") ResourceUrlProvider resourceUrlProvider) {

		RequestMappingHandlerMapping mapping = createRequestMappingHandlerMapping();
    }
        //...省略
   @Bean
	public RequestMappingHandlerAdapter requestMappingHandlerAdapter(
			@Qualifier("mvcContentNegotiationManager") ContentNegotiationManager contentNegotiationManager,
			@Qualifier("mvcConversionService") FormattingConversionService conversionService,
			@Qualifier("mvcValidator") Validator validator) {

		RequestMappingHandlerAdapter adapter = createRequestMappingHandlerAdapter();
		adapter.setContentNegotiationManager(contentNegotiationManager);
		adapter.setMessageConverters(getMessageConverters());     
        //...省略
~~~

从类头的注释可知，WebMvcConfigurationSupport默认是通过@EnableWebMvc导入的，用于开启mvc的相关配置，也可以由添加了 @Configuration的子类继承一些方法，实现个性配置。这些配置，就是这个类中一众的@Bean标注的方法。通过这些bean的实例化，实现了配置的加载。可以看到，WebMvcConfigurationSupport中有个@Bean 的requestMappingHandlerMapping方法。里面也有个createRequestMappingHandlerAdapter()。是不是有点眼熟？是的，这就是springboot自动mvc 配置WebMvcAutoConfiguration中分析的方法。他们其实是一个东西（详细可以参考[springboot之mvc原理(三)-自定义注册](https://cloud.tencent.com/developer/article/1797847)、[SpringBoot MVC自动配置失效](http://www.yaowenming.com/A/ke5jWK8gdr/)），这里不详细展开。这里要关注的是，既然有相同的方法，那么也会进入到getMessageConverters()中，从而初始化上文分析到的一些converter，在需要转换的时候提供使用。

那么现在的结论就是：
项目中手动继承WebMvcConfigurationSupport --> 正常初始化了requestMappingHandlerAdapter bean --> 正常初始化converters --> 返回正常。

那项目中jar包类继承WebMvcConfigurationSupport 时，requestMappingHandlerAdapter bean 以及converters是不是没有初始化呢？

我们重新加上了第三方依赖，去掉了手动继承的WebMvcConfigurationSupport。在WebMvcConfigurationSuppor、SpringMvcConfigurationt相关的bean方法中打上断点，启动项目后，仅仅WebMvcConfigurationSuppor中的@Bean 方法中的断点生效，WebMvcConfigurationSupport中的，全部跳过。也就是说，**jar包中对于WebMvcConfigurationSupport的客制化继承，屏蔽了springboot的WebMvcAutoConfiguration自动配置，而且自己本身也没有对齐父类WebMvcConfigurationSupport的Bean进行初始化，导致mvc配置丢失。**

这里我们有理由怀疑，在相关bean的加载、或者是实例化的过程中出问题了。OK，那我们跟一下springboot[容器的启动过程](https://www.cnblogs.com/lay2017/p/11494581.html)。

~~~java
public ConfigurableApplicationContext run(String... args) {
    // 声明一个Context容器
    ConfigurableApplicationContext context = null;
    // 获取监听器
    SpringApplicationRunListeners listeners = getRunListeners(args);
    // 调用监听器的启动
    listeners.starting();

    try {
        // 创建并配置Environment（这个过程会加载application配置文件）
        ConfigurableEnvironment environment = prepareEnvironment(listeners, applicationArguments);
        // 根据应用类型创建对应的Context容器
        context = createApplicationContext();

        // 刷新Context容器之前的准备
        prepareContext(context, environment, listeners, applicationArguments, printedBanner);
        // 刷新Context容器
        refreshContext(context);
        // 刷新Context容器之后处理
        afterRefresh(context, applicationArguments);

        // Context容器refresh完毕发布
        listeners.started(context);

        // 触发Context容器refresh完以后的执行
        callRunners(context, applicationArguments);
    } catch (Throwable ex) {}

    try {
        // Context启动完毕，Runner运行完毕发布
        listeners.running(context);
    } catch (Throwable ex) {}

    return context;
}
~~~

run方法中，prepareContext和afterRefresh之间的refreshContext方法正是ioc容器刷新的入口方法。我们继续跟进AbstractApplicationContext的refresh方法:

~~~java
public void refresh() throws BeansException, IllegalStateException {
		synchronized (this.startupShutdownMonitor) {
			// Prepare this context for refreshing.
			prepareRefresh();

			// Tell the subclass to refresh the internal bean factory.
			ConfigurableListableBeanFactory beanFactory = obtainFreshBeanFactory();

			// Prepare the bean factory for use in this context.
			prepareBeanFactory(beanFactory);

			try {
				// Allows post-processing of the bean factory in context subclasses.
				postProcessBeanFactory(beanFactory);

				// Invoke factory processors registered as beans in the context.
				invokeBeanFactoryPostProcessors(beanFactory);

				// Register bean processors that intercept bean creation.
				registerBeanPostProcessors(beanFactory);

				// Initialize message source for this context.
				initMessageSource();

				// Initialize event multicaster for this context.
				initApplicationEventMulticaster();

				// Initialize other special beans in specific context subclasses.
				onRefresh();

				// Check for listener beans and register them.
				registerListeners();

				// Instantiate all remaining (non-lazy-init) singletons.
				finishBeanFactoryInitialization(beanFactory);

				// Last step: publish corresponding event.
				finishRefresh();
			}

~~~

从annotation或者xml的Bean配置 --> 内存中的BeanDefinition的过程的实现，是在调用Bean工厂的后置处理器的时候完成，也就是invokeBeanFactoryPostProcessors方法。继续一步一步的跟进：

![image-20220308165247870](http://image.huawei.com/tiny-lts/v1/images/9800a45485bc8362600206ea85c78e4e_2250x641.png)

我们看到是ConfigurationClassPostProcessor也就是它完成BeanDefinition注册这项工作。

~~~java
public void processConfigBeanDefinitions(BeanDefinitionRegistry registry) {
    List<BeanDefinitionHolder> configCandidates = new ArrayList<>();
    String[] candidateNames = registry.getBeanDefinitionNames();

    for (String beanName : candidateNames) {
        BeanDefinition beanDef = registry.getBeanDefinition(beanName);
        if (ConfigurationClassUtils.isFullConfigurationClass(beanDef) ||
                ConfigurationClassUtils.isLiteConfigurationClass(beanDef)) {
            // 
        } else if (ConfigurationClassUtils.checkConfigurationClassCandidate(beanDef, this.metadataReaderFactory)) {
            // 默认仅有主类被添加
            configCandidates.add(new BeanDefinitionHolder(beanDef, beanName));
        }
    }

    //

    // 解析被 @Configuration 注解的类
    ConfigurationClassParser parser = new ConfigurationClassParser(
            this.metadataReaderFactory, 
            this.problemReporter, 
            this.environment,
            this.resourceLoader, 
            this.componentScanBeanNameGenerator, 
            registry);

    Set<BeanDefinitionHolder> candidates = new LinkedHashSet<>(configCandidates);
    // 
    do {
        // 解析的核心方法
        parser.parse(candidates);
        parser.validate();
        // 
        candidates.clear();
        // 
    } while (!candidates.isEmpty());
    // 
}
~~~

![image-20220308165538051](http://image.huawei.com/tiny-lts/v1/images/a4293dbbf2825bc6b21b6f93992356cb_1699x756.png)

通过断点可以看到，项目中的主类将作为配置类，并进入到了后续的[解析过程](https://www.cnblogs.com/lay2017/p/11504047.html)中去。

~~~java
public void parse(Set<BeanDefinitionHolder> configCandidates) {
    for (BeanDefinitionHolder holder : configCandidates) {
        BeanDefinition bd = holder.getBeanDefinition();
        try {
            if (bd instanceof AnnotatedBeanDefinition) {
                parse(((AnnotatedBeanDefinition) bd).getMetadata(), holder.getBeanName());
            }
            else if (bd instanceof AbstractBeanDefinition && ((AbstractBeanDefinition) bd).hasBeanClass()) {
                parse(((AbstractBeanDefinition) bd).getBeanClass(), holder.getBeanName());
            }
            else {
                parse(bd.getBeanClassName(), holder.getBeanName());
            }
        }
        catch (BeanDefinitionStoreException ex) {
            throw ex;
        }
        catch (Throwable ex) {
            throw new BeanDefinitionStoreException(
                "Failed to parse configuration class [" + bd.getBeanClassName() + "]", ex);
        }
    }

    this.deferredImportSelectorHandler.process();
}
~~~

这里先通过parse方法，对主类进行解析，然后再调用this.deferredImportSelectorHandler.process()方法，处理import注解。这个这里先提出来，后续再讲。我们层层进到parse中去。

~~~java
protected final void parse(AnnotationMetadata metadata, String beanName) throws IOException {
    processConfigurationClass(new ConfigurationClass(metadata, beanName));
}

protected void processConfigurationClass(ConfigurationClass configClass, Predicate<String> filter) throws IOException {
    // 忽略
    // Recursively process the configuration class and its superclass hierarchy.
    SourceClass sourceClass = asSourceClass(configClass, filter);
    do {
        // 这里包含了解析单个配置类的核心逻辑
        sourceClass = doProcessConfigurationClass(configClass, sourceClass, filter);
    }
    while (sourceClass != null);

    this.configurationClasses.put(configClass, configClass);
}
~~~

![image-20220308170546113](http://image.huawei.com/tiny-lts/v1/images/19d72d985e7330cd4500b182a28f5b52_1862x664.png)

doProcessConfigurationClass方法将会完成解析的主要工作，但是又会返回一个新的sourceClass用于解析。而这个新的sourceClass会是当前上一个sourceClass的父类。所在解析过程是一个递归过程，由主类开始，向超类逐层向上递归解析处理。继续跟进doProcessConfigurationClass方法：

~~~java
protected final SourceClass doProcessConfigurationClass(ConfigurationClass configClass, SourceClass sourceClass)
        throws IOException {
    //

    // 处理@ComponentScan注解
    Set<AnnotationAttributes> componentScans = AnnotationConfigUtils.attributesForRepeatable(sourceClass.getMetadata(), ComponentScans.class, ComponentScan.class);
    if (!componentScans.isEmpty() &&
            !this.conditionEvaluator.shouldSkip(sourceClass.getMetadata(), ConfigurationPhase.REGISTER_BEAN)) {
        // 遍历@ComponentScan的属性值
        for (AnnotationAttributes componentScan : componentScans) {
            // 解析扫描
            Set<BeanDefinitionHolder> scannedBeanDefinitions = this.componentScanParser.parse(componentScan, sourceClass.getMetadata().getClassName());
            // 
        }
    }

    // 

    // 判断是否有超类
    if (sourceClass.getMetadata().hasSuperClass()) {
        String superclass = sourceClass.getMetadata().getSuperClassName();
        if (superclass != null && !superclass.startsWith("java") &&
                !this.knownSuperclasses.containsKey(superclass)) {
            this.knownSuperclasses.put(superclass, configClass);
            // 返回待解析的超类
            return sourceClass.getSuperClass();
        }
    }

    // 没有超类，则解析完毕
    return null;
}
~~~

主要的是两点：

#### 1）@ComponentScan注解解析，扫描并注册BeanDefinition

首先我们main方法所在的主类是被@SpringbootApplication注解所标注的，而@SpringbootApplication组合了@ComponentScan。所谓解析主类的时候将会处理@ComponentScan注解。解析@ComponentScan的主要工作的实现由ComponentScanAnnotationParser这个解析器来完成。通常这个解析器完成之后，被扫描到的BeanDefinition将会被注册到BeanFactory当中。
跟进ComponentScanAnnotationParser这个解析器的parse方法：

~~~java
public Set<BeanDefinitionHolder> parse(
    AnnotationAttributes componentScan, 
    final String declaringClass) {
    ClassPathBeanDefinitionScanner scanner = new ClassPathBeanDefinitionScanner(this.registry, componentScan.getBoolean("useDefaultFilters"), this.environment, this.resourceLoader);

    //

    Set<String> basePackages = new LinkedHashSet<>();
    // 从basePackages配置获取扫描路径
    String[] basePackagesArray = componentScan.getStringArray("basePackages");
    for (String pkg : basePackagesArray) {
        String[] tokenized = StringUtils.tokenizeToStringArray(this.environment.resolvePlaceholders(pkg),
                ConfigurableApplicationContext.CONFIG_LOCATION_DELIMITERS);
        Collections.addAll(basePackages, tokenized);
    }
    // 从basePackageClasses获取扫描路径
    for (Class<?> clazz : componentScan.getClassArray("basePackageClasses")) {
        basePackages.add(ClassUtils.getPackageName(clazz));
    }
    if (basePackages.isEmpty()) {
        // 默认添加当前被解析类的路径作为根路径
        basePackages.add(ClassUtils.getPackageName(declaringClass));
    }

    // 

    // 扫描目标路径
    return scanner.doScan(StringUtils.toStringArray(basePackages));
}
~~~

![image-20220308171154037](http://image.huawei.com/tiny-lts/v1/images/67413376e4ee4ef100920c0c97275593_1466x586.png)

通过basePackages路径的扫描，将此路径下的所有Bean扫描出来，然后注册。

![image-20220308171811025](http://image.huawei.com/tiny-lts/v1/images/330538abc599a1153f10d645daf3f06f_2388x1333.png)



#### 2）获取超类向上递归。从当前被解析的类元数据中获取超类，如果超类存在且需要被解析那么就当做返回值返回回去，从而被外层的方法给递归处理。

主类中配置的ComponentScan扫描的类被注册之后，我们回到doProcessConfigurationClass方法。

~~~java
// Process any @Import annotations
processImports(configClass, sourceClass, getImports(sourceClass), filter, true);

// Process any @ImportResource annotations
AnnotationAttributes importResource =
    AnnotationConfigUtils.attributesFor(sourceClass.getMetadata(), ImportResource.class);
//
// Process individual @Bean methods
Set<MethodMetadata> beanMethods = retrieveBeanMethodMetadata(sourceClass);
for (MethodMetadata methodMetadata : beanMethods) {
    configClass.addBeanMethod(new BeanMethod(methodMetadata, configClass));
}
// Process default methods on interfaces
processInterfaces(configClass, sourceClass);

// Process superclass, if any
if (sourceClass.getMetadata().hasSuperClass()) {
    String superclass = sourceClass.getMetadata().getSuperClassName();
    if (superclass != null && !superclass.startsWith("java") &&
        !this.knownSuperclasses.containsKey(superclass)) {
        this.knownSuperclasses.put(superclass, configClass);
        // Superclass found, return its annotation metadata and recurse
        return sourceClass.getSuperClass();
    }
}
~~~

针对每一个扫描出来的bean，先递归检查其需要的配置bean，并进行注册。处理完后，放到processConfigurationClass方法最后面的configurationClasses这个map中去。到这里就把当前项目中（basePackage路径下，这个配置就是[Component](https://www.baeldung.com/spring-component-scanning)所影响的），扫描到的所有的bean都注册完毕了。
然后处理主类的 @Import annotations、 Process superclass等。等到这些都处理完毕后。回到parse方法：

~~~java
public void parse(Set<BeanDefinitionHolder> configCandidates) {
    for (BeanDefinitionHolder holder : configCandidates) {
        BeanDefinition bd = holder.getBeanDefinition();
        try {
            if (bd instanceof AnnotatedBeanDefinition) {
                parse(((AnnotatedBeanDefinition) bd).getMetadata(), holder.getBeanName());
            }
           //
    this.deferredImportSelectorHandler.process();
}
~~~

现在要处理this.deferredImportSelectorHandler.process：

~~~java
public void process() {
    List<DeferredImportSelectorHolder> deferredImports = this.deferredImportSelectors;
    this.deferredImportSelectors = null;
    try {
        if (deferredImports != null) {
            DeferredImportSelectorGroupingHandler handler = new DeferredImportSelectorGroupingHandler();
            deferredImports.sort(DEFERRED_IMPORT_COMPARATOR);
            deferredImports.forEach(handler::register);
            handler.processGroupImports();
        }
    }
}
public void processGroupImports() {
    for (DeferredImportSelectorGrouping grouping : this.groupings.values()) {
        Predicate<String> exclusionFilter = grouping.getCandidateFilter();
        grouping.getImports().forEach(entry -> {
        try {
           processImports(configurationClass, asSourceClass(configurationClass, exclusionFilter),
              Collections.singleton(asSourceClass(entry.getImportClassName(), exclusionFilter)),
                               exclusionFilter, false);
            }
          //
    }
}

~~~

![image-20220308183819854](http://image.huawei.com/tiny-lts/v1/images/e4b400fec2b42ceebec52bf75acdd536_1683x1254.png)

前期处理主类的时候processImports，调用了this.deferredImportSelectorHandler.handle(configClass, (DeferredImportSelector) selector)方法，把AutoConfigurationImportSelector存到了this.deferredImportSelectors中。

grouping.getImports()中，重新拿到了AutoConfigurationImportSelector，并调用了其process方法：

~~~java
public void process(AnnotationMetadata annotationMetadata, DeferredImportSelector deferredImportSelector) {
    Assert.state(deferredImportSelector instanceof AutoConfigurationImportSelector,
                 () -> String.format("Only %s implementations are supported, got %s",
                                     AutoConfigurationImportSelector.class.getSimpleName(),
                                     deferredImportSelector.getClass().getName()));
    AutoConfigurationEntry autoConfigurationEntry = ((AutoConfigurationImportSelector) deferredImportSelector)
        .getAutoConfigurationEntry(getAutoConfigurationMetadata(), annotationMetadata);
    this.autoConfigurationEntries.add(autoConfigurationEntry);
    for (String importClassName : autoConfigurationEntry.getConfigurations()) {
        this.entries.putIfAbsent(importClassName, annotationMetadata);
    }
}
~~~

这里面的getAutoConfigurationMetadata()方法，从“META-INF/spring-autoconfigure-metadata.properties”配置文件中，拿到了自动装配类过滤相关的配置。然后从getAutoConfigurationEntry（）方法中，从spring.factories文件里获得 EnableAutoConfiguration key对应的所有自动装配引导类（这些类是当前项目下所有的jar包下META-INF/spring.factories中所配置的类），并去掉一些重复的（因为有可能用户自定义引入了一些重复的类）【更详细的参考：https://blog.csdn.net/Aqu415/article/details/107676073】，最终向容器返回候选者集合并由容器执行后续逻辑。

这里我们看一下待处理的自动配置类：终于看到了熟悉的类了：WebMvcAutoConfiguration，这个之后的jalor开头的，是引入第三方jalor的jar的配置类。

![image-20220308200516342](http://image.huawei.com/tiny-lts/v1/images/32472c39061c678d3fa2c9cc48bb9fbd_1164x1593.png)

对于上述的，通过自动配置导入的类，通过foreach循环调用了processImports(configClass, sourceClass, getImports(sourceClass), filter, true);方法，对相应的bean进行注册（重新调用了processConfigurationClass方法）
我们对断点加上条件，看一下WebMvcAutoConfiguration这个bean初始化的情况。

![image-20220308225706680](http://image.huawei.com/tiny-lts/v1/images/9d67e13fcd3cbdd52236424b5f91af9a_1785x712.png)

这里回到了processConfigurationClass方法中。

![image-20220308225943161](http://image.huawei.com/tiny-lts/v1/images/61a1d93ca3571413eab18e0494657b6c_1327x614.png)

由于WebMvcAutoConfiguration存在内部类，所以这里先递归将其内部类先处理完毕。处理器内部类的方法，也是递归调用processConfigurationClass()方法。

~~~java
protected final SourceClass doProcessConfigurationClass(
    ConfigurationClass configClass, SourceClass sourceClass, Predicate<String> filter)
    throws IOException {

    if (configClass.getMetadata().isAnnotated(Component.class.getName())) {
        // Recursively process any member (nested) classes first
        processMemberClasses(configClass, sourceClass, filter);
    }
~~~

首先是WebMvcAutoConfigurationAdapter这个内部类。它implements WebMvcConfigurer。提供了一些列的bean方法。

![image-20220308230505801](http://image.huawei.com/tiny-lts/v1/images/b6ebc0ea96f079a13b341fed4ea39ae8_1648x606.png)

其次是EnableWebMvcConfiguration这个内部类。它extends DelegatingWebMvcConfiguration，而DelegatingWebMvcConfiguration 又extends WebMvcConfigurationSupport。所以我们重点看一下他的注册过程。

通过@Bean methods的处理，把EnableWebMvcConfiguration本身的Bean放到beanMethods中。

![image-20220308231512953](http://image.huawei.com/tiny-lts/v1/images/83695bc3688e842cdb9ef38b9565c6fd_1501x617.png)

然后递归处理器父类：

![image-20220308231741303](http://image.huawei.com/tiny-lts/v1/images/aff3225581cde6be4f45427aec38bb93_1508x790.png)

**如果这个父类已经处理过了，那么this.knownSuperclasses中就会有值，就不继续处理了**。否则递归处理器父类。我们直接看递归到WebMvcConfigurationSupport的时候：同样经过相同的处理，我们看到，**WebMvcConfigurationSupport类中，相关的@Bean方法的Bean全部加到了子类EnableWebMvcConfiguration中了**。

![image-20220308232504757](http://image.huawei.com/tiny-lts/v1/images/6645981e9106177d8622ba8e607f61cd_1237x836.png)

递归处理完之后，把当前处理类加到 this.configurationClasses中去。

![image-20220308232818126](http://image.huawei.com/tiny-lts/v1/images/a2d715e193c27e19f0218b6e8093aedb_1582x866.png)

由于在加载beanFactory中，我们看到第三方jalor的jar的配置类springMvcConfiguration的处理还在后面。我们通过条件断点，直接到它的注册过程：
![image-20220308233750041](http://image.huawei.com/tiny-lts/v1/images/2aa4050dc39a0586345969a015c22db6_1302x892.png)

它这里同样先把自己@Bean method的方法放到了beanMethods 中以备后续实例化。**但在递归处理父类时，虽然他也是WebMvcConfigurationSupport的子类，但是WebMvcConfigurationSupport已经递归过了，已经在knownSuperclasses中了，所以WebMvcConfigurationSupport相关的@Bean方法不会加到springMvcConfiguration中去。**

至此，我们可以解释为什么同样的配置类，在自己的项目中使用，是没有问题的。但是以jar包的形式提供出去，就会导致mvc 的自动化配置异常的原因了。

**因为当继承WebMvcConfigurationSupport的配置类在jar包中时，它的加载顺序是默认靠后的（从上述分析可知，springboot先通过componentScan扫描主类包路径，先加载次路径下的Bean，然后处理springboot自动化配置相关的Bean，这时候WebMvcConfigurationSupport中的@Bean就已经加载到EnableWebMvcConfiguration中去了，最后才是其他的配置类），所以导致jar包中的配置类springMvcConfiguration没有继承到WebMvcConfigurationSupport的@Bean Method。而在实例化过程中，由于项目中已经有了WebMvcConfigurationSupport的实现类：springMvcConfiguration，springboot的自动化配置bean WebMvcAutoConfiguration会not match。而继承了WebMvcConfigurationSupport的EnableWebMvcConfiguration也没有实例化。导致mvc相关配置加载不全。从而报错。**

### 四、解决

指导了原理，解决方案也就出来了。无非两种：

* 让jar包中继承**WebMvcConfigurationSupport**的配置类先注册，从而继承**WebMvcConfigurationSupport**的所有相关初始化@Bean。
* 让EnableWebMvcConfiguration去实例化。

对于第一种情况，我们可以在@SpringBootApplication(scanBasePackages = {"com.huawei.it.xxx"})中，调整scanBasePackages的路径，让主类扫描的时候就把相关jar包扫进去，先于EnableWebMvcConfiguration去注册。其实这也是为什么继承WebMvcConfigurationSupport的配置类在项目中，而不是在jar包时，不会报错的原因。

针对第二种情况，我们可以从EnableWebMvcConfiguration的注解看到，开启@EnableWebMvc注解（可以加到启动类上），既可以实例化EnableWebMvcConfiguration。因为这个注解会自动导入DelegatingWebMvcConfiguration

~~~java
Configuration equivalent to @EnableWebMvc.

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@Documented
@Import(DelegatingWebMvcConfiguration.class)
public @interface EnableWebMvc {
}
~~~

参考：

Springboot启动WEB解读 https://zhuanlan.zhihu.com/p/399365605
深入理解SpringBoot的过滤条件--AutoConfigure https://juejin.cn/post/6844903645553623047
spring 自动加载配置 https://cloud.tencent.com/developer/article/1432121 https://blog.csdn.net/Aqu415/article/details/107676073 http://www.yaowenming.com/A/ke5jWK8gdr/
Spring的Bean实例化过程 https://juejin.cn/post/6929672218322731022 https://www.cnblogs.com/yewy/p/13111816.html
[springboot启动流程（目录）](https://www.cnblogs.com/lay2017/p/11478237.html)
Spring Component Scanning https://www.baeldung.com/spring-component-scanning
Customizing spring mvc auto configuration https://github.com/spring-projects/spring-boot/issues/2870 https://blog.51cto.com/u_15254813/2855616 https://cloud.tencent.com/developer/article/1797847
HttpMessageConverter 原理和源码 https://qsli.github.io/2016/11/29/HttpMessageConverter/
SpringBoot之@EnableAutoConfiguration注解 https://blog.csdn.net/zxc123e/article/details/80222967





