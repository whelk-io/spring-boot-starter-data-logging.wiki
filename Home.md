Spring-Boot starter for reducing logging boilerplate with Spring-AOP annotations. Takes advantage of tracing and logging capabilities in Spring-Data, Spring-Cloud-Sleuth, and Lombok.

## Basic Example

Given a <code>[Spring-Data-JPA](https://spring.io/projects/spring-data-jpa)</code> entity: 

````java
@Data
@Entity
public class Foo {

    @Id
    @GeneratedValue(strategy = IDENTITY)
    private Long id;

    @Column
    private String name;

    @Version
    private int version;

}
````

And a <code>[Spring-Data-REST](https://spring.io/projects/spring-data-rest)</code> <code>[RepositoryRestResource](https://docs.spring.io/spring-data/rest/docs/current/reference/html/#repository-resources)</code>:

````java
@RepositoryRestResource
public interface FooRepository extends JpaRepository<Foo, Long> { }
````

And a <code>[Spring-Data-REST](https://spring.io/projects/spring-data-rest)</code> <code>[RepositoryEventHandler](https://docs.spring.io/spring-data/rest/docs/2.0.0.M1/reference/html/events-chapter.html)</code>:
````java
@Slf4j
@Component
@RepositoryEventHandler
public class FooEventHandler {

    @HandleAfterCreate
    public void handleCreate(final Foo foo) {
        log.info("foo created, do something");
    }

}
````

When creating entity by REST
````
curl -X POST \
     -H 'Content-Type: application/json' \
     -d '{ "name": fubar" }' \
     localhost:8080/foos 
````

Observe logs generated
````log
2020-07-04 12:17:19.583  INFO [foo,6aaf12d29bafd856,6aaf12d29bafd856,true] 21978 --- [nio-8080-exec-2] com.example.demo.event.FooEventHandler   : foo created, do something
````

At the method `handleCreate(..)`, add annotation <code>[@Log.Around](https://github.com/whelk-io/spring-boot-starter-data-logging/blob/master/src/main/java/io/whelk/spring/data/logging/aop/Log.java)</code> from <code>[Spring-Boot-Starter-Data-Logging](https://github.com/whelk-io/spring-boot-starter-data-logging)</code>:

````java
@Slf4j
@Component
@RepositoryEventHandler
public class FooEventHandler {

    @Log.Around
    @HandleAfterCreate
    public void handleCreate(final Foo foo) {
        log.info("foo created, do something");
    }

}
````

Observe logs generated
````log
2020-07-04 12:20:37.652 DEBUG [foo,99b86b1544f68f1a,99b86b1544f68f1a,true] 21978 --- [nio-8080-exec-5] com.example.demo.event.FooEventHandler   : before [method=handleCreate, args=(Foo(id=2, name=fubar, version=0))]

2020-07-04 12:20:37.653  INFO [foo,99b86b1544f68f1a,99b86b1544f68f1a,true] 21978 --- [nio-8080-exec-5] com.example.demo.event.FooEventHandler   : foo created, do something

2020-07-04 12:20:37.653 DEBUG [foo,99b86b1544f68f1a,99b86b1544f68f1a,true] 21978 --- [nio-8080-exec-5] com.example.demo.event.FooEventHandler   : after [method=handleCreate]
````