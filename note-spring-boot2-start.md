从一个简单的例子说起:

```java
@SpringBootApplication(
        exclude = {
                DataSourceAutoConfiguration.class,
                DataSourceTransactionManagerAutoConfiguration.class,
                JooqAutoConfiguration.class
        })
public class StartApplication extends SpringBootServletInitializer {

    public static void main(String[] args) {
        SpringApplication.run(StartApplication.class, args);
    }
}
```
`SpringApplication.run(StartApplication.class)`启动应用容器,注意到`StartApplication`附加了`SpringBootApplication`注解,这个注解是谜底的入口,代码中注释:

```java
public ConfigurableApplicationContext run(String... args) {
		StopWatch stopWatch = new StopWatch();
		stopWatch.start();
		ConfigurableApplicationContext context = null;
		FailureAnalyzers analyzers = null;
		configureHeadlessProperty();
		SpringApplicationRunListeners listeners = getRunListeners(args);
		listeners.starting();
		try {
			ApplicationArguments applicationArguments = new DefaultApplicationArguments(
					args);
			ConfigurableEnvironment environment = prepareEnvironment(listeners,
					applicationArguments);
			Banner printedBanner = printBanner(environment);
			context = createApplicationContext();//缺省构建AnnotationConfigApplicationContext
			analyzers = new FailureAnalyzers(context);
			prepareContext(context, environment, listeners, applicationArguments,
					printedBanner);//关键,将StartApplication.class
//注册到AnnotationConfigApplicationContext持有的AnnotatedBeanDefinitionReader中.因为接下来
//的容器初始化对注册到其中的StartApplication初始化.
			refreshContext(context);//调用AnnotationConfigApplicationContext.refresh()
//初始化容器,过程中Spring framework会缺省注入大量的BeanPostProcessor,这个其中就包含对诸如
//@Configuration/@ComponentScan...等注解的处理,回头看SpringBootApplication注解的代码,就
//会发现这个注解其实就是一个框,装了
//@SpringBootConfiguration/@EnableAutoConfiguration/@ComponentScan这么几个注解,因此在
//StartApplication这个bean被初始化的时候,通过BeanPostProcessor会扫描整个应用装载应用中所有
//涉及到的bean定义.这里@ComponentScan如果不设置value,缺省是扫描附加这个注解类所在的包及其所有
//的子包,因此一般情况下类似StartApplication所在的包是整个应用的root包.
			afterRefresh(context, applicationArguments);
			listeners.finished(context, null);
			stopWatch.stop();
			if (this.logStartupInfo) {
				new StartupInfoLogger(this.mainApplicationClass)
						.logStarted(getApplicationLog(), stopWatch);
			}
			return context;
		}
		catch (Throwable ex) {
			handleRunFailure(context, listeners, analyzers, ex);
			throw new IllegalStateException(ex);
		}
	}
```