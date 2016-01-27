# Technology stack

## Java 8
The language level used is Java 8. We always use newest syntax and API.

## Spring Framework
The application is based on the Spring Framework, this primarily includes:
* Configuration using @Configuration
* Dependency injection using @Resource
* Caching using @Cacheable

## JavaFX 8
As an UI framework, we use JavaFX 8. Due to lack of quality and compatibility, we do *not* use ControlsFX.
UIs are defined in FXML files. To edit them, [get SceneBuilder]](http://gluonhq.com/open-source/scene-builder/)).

## Gradle
We use Gradle as a build automation system. This includes dependency resolution.

## JUnit, Hamcrest & Mockito
For unit testing, JUnit is used. Hamcrest is used for assertions, for mocking we use Mockito.

## IntelliJ IDEA
The best Java IDE ever.
## SLF4J with Logback
SLF4J is a logging framework abstraction. As a logging framework, we use Logback.

# General architecture

[![Overview of Downlord's FAF Client's architecture](http://micheljung.github.io/downlords-faf-client/images/architecture.png)](http://micheljung.github.io/downlords-faf-client/images/architecture.png)

# Java packages

Packages are divided  [by feature, not layer](http://www.javapractices.com/topic/TopicAction.do?Id=205)

There's still a bit a package mess, especially the package `com.faforever.client.legacy`, this will be cleaned up as we work.