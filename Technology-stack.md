## Java 11
The language level used is Java 11. We always use newest syntax and API. See [lambda functions](http://tutorials.jenkov.com/java/lambda-expressions.html) and [method references](https://www.codementor.io/eh3rrera/using-java-8-method-reference-du10866vx). Also the [stream API](https://winterbe.com/posts/2014/07/31/java8-stream-tutorial-examples/) is commonly used.

## Spring Framework
The application is based on the Spring Framework, this primarily includes:
* Configuration using @Configuration (creating objects (services etc.))
* Dependency injection using @Inject for injection into the constructor(accessing objects (services etc.))
* Caching using @Cacheable

_See the [docs](http://docs.spring.io/spring/docs/5.0.0.M4/spring-framework-reference/htmlsingle/)_

## JavaFX 11
As an UI framework, we use JavaFX 11. Due to lack of quality and compatibility, we do *not* use ControlsFX.
UIs are defined in FXML files. To edit them, [get SceneBuilder](http://gluonhq.com/open-source/scene-builder/).
Be aware that you need to import jfoenix.jar from [Jfoenix](http://www.jfoenix.com/) in the Scene Builder for [JFoenix Controls](http://www.jfoenix.com/documentation.html) to work. Include like this:
![Use Jar-Manager](https://user-images.githubusercontent.com/19996713/40580772-54a4b9e8-6146-11e8-93e9-46508dea317c.png)

## Gradle
We use Gradle as a build automation system. This includes dependency resolution.

## JUnit, Hamcrest & Mockito
For unit testing, JUnit is used. Hamcrest is used for assertions, for mocking we use Mockito.

## IntelliJ IDEA
The best Java IDE ever.
## SLF4J with Logback
SLF4J is a logging framework abstraction. As a logging framework, we use Logback.
