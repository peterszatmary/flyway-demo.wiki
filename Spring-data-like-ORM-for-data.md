# Spring data like ORM for data

## Person.java

```java
@Entity
@Table(name="person")
public @Data class Person {
    @Id
    @GeneratedValue
    @Column(name="id")
    private int id;
    @Column(name="name")
    private String name;
}
```

## PersonRepository.java

```java
public interface PersonRepository extends CrudRepository<Person, Long> {
    @Query("select u from Person u where u.name = :name")
    List<Person> findByName(String name);
}
```

## And you can use it simply 

```java
personRepository.findByName("Name")
```