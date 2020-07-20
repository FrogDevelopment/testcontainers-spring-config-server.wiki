# Configuration
Spring cloud config server testcontainer can be ready to use just by declaring its dependency in build.gradle :

`testImplementation "com.thanksys.testcontainers:testcontainers-config-server:1.0.0"`

With that in place, we will have a Spring Config Server launched as container, and Spring Config Client will be automatically configured to fetch properties through it.


# Customization

In order to have custom property, like fetching properties on different branch than **master**, we need to update or add custom _bootstrap-test.yml_ file in src/test/resources spring project path and override default properties as needed. 

Here are the default, customizable values embedded by default with the dependency : 
```yaml
testcontainer:
  config-server:
    enabled: true                                             # Enable/Disable configuration of config server on startup.
    docker:
      image: frogdevelopment/testcontainer-config-server      # Docker image to use.
      tag: Hoxton.SR6                                         # Docker tag to use.
    git:
      uri: XXXXXXX                                            # Remote Git repository to use.
      branch: master                                          # Branch of the repository to use.
      clone-on-start: true                                    # Flag to indicate that the repository should be cloned on startup (not on demand). Generally leads to slower startup but faster first query.
      refresh-rate: 30                                        # Time (in seconds) between refresh of the git repository, defaults to 30 seconds.
      timeout: 15                                             # Timeout (in seconds) for obtaining HTTP or SSH connection (if applicable), defaults to 5 seconds.
    server:
      port: 8888                                # Server HTTP port.
      wait-timeout: 60                          # Duration (in seconds) of waiting time until container treated as started, defaults to 60 seconds
      health-path: /actuator/health             # Path to the actuator health's endpoint, default to "/actuator/health".
```

It is possible to locally enable/disable the run of the testcontainer by setting the property embedded.config-server.enabled to false:
```java
@SpringBootTest(properties = {
        "testcontainer.config-server.enabled=false",
        "spring.cloud.config.enabled=false"
})
```
or
```java
@TestPropertySource(properties = {
        "testcontainer.config-server.enabled=false",
        "spring.cloud.config.enabled=false"
})
```

# Running with local spring-config-server instead of Testcontainers

As it can take a little more time at the beginning when building locally. If many tests are done, we can disable test containers and use a running locally spring cloud config server.

bootstrap-test.yml
```yaml
spring:
  cloud:
    config:
      uri: http://localhost:8888
      label: feature/XXX-n

testcontainer:
  config-server:
    enabled: false
```

Here is a docker compose config file to launch local config server

docker-compose.yml
```yaml
  spring-config-server:
    container_name: spring-config-server
    image: frogdevelopment/testcontainer-config-server:Hoxton.SR6
    ports:
      - 8888:8080
    environment:
      SPRING_CLOUD_CONFIG_SERVER_GIT_URI: git@github.FrogDevelopment/testcontainer-spring-config-server.git
      SPRING_CLOUD_CONFIG_SERVER_GIT_DEFAULT_LABEL: develop
      SPRING_CLOUD_CONFIG_SERVER_GIT_TIMEOUT: 15
      SPRING_CLOUD_CONFIG_SERVER_GIT_REFRESH_RATE: 30
      SPRING_CLOUD_CONFIG_SERVER_GIT_CLONE_ON_START: 'false'
```