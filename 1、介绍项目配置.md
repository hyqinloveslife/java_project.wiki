# Welcome to the my workspace
## 一、项目背景
随着spring boot框架的流行，越来越多的公司都是采用的spring boot搭建的框架。我之前只会简单的搭建ssm框架，现在有spring boot将这些整合了，所以有必要学习一下。
## 二、搭建spring boot+mybatis
+ 1、Intellij idea菜单栏File->new->project。
+ 2、选择左侧栏中spring initializr，右侧选择jdk版本，以及默认的Service URL，点击next。
+ 3、然后填写项目的Group、Artifact等信息，helloworld阶段选默认就可以了，点击next。
+ 4、左侧点击Web，中间一侧选择Web，然后左侧选择SQL，中间一侧选择JPA、Mybatis、MYSQL（LZ数据库用的是mysql，大家可以选择其他DB），点击next。
+ 5、填写Project name 等信息，然后点击Finish。
加载默认配置
```yuml
#默认使用配置
spring:
  profiles:
    active: dev

#公共配置与profiles选择无关
mybatis:
  typeAliasesPackage: com.xdd.entity
  mapperLocations: classpath:mapper/*.xml


---

#开发配置
spring:
  profiles: dev

  datasource:
    url: jdbc:mysql://localhost:3306/test
    username: root
    password: root
    driver-class-name: com.mysql.jdbc.Driver
```
