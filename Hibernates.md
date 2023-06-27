
# Hibernates

Spring JPA is a contract and the implementation of the functionality is written in hibernates. If you dont use JPA you have to micro manage the things like create connection ,close connection ,execute query, etc. You should include driver as with hibernates instead of manually writing the query hibernates writes the query for you.

Whenever you run any JPA application you need to provide database url 


```bash
spring.datasource.url = jdbc:mysql://localhost:3306/users
spring.datasource.username = root
spring.datasource.password = 
```

Difining anything extra will not harm you but not defining the things which are required will lead your application to fail

T -> Object you want to store. In our case it would be user object . Using the object it will parse the properties of object and perform the operation/query accordingly
ID -> Datatype of primary key. Integer can be other properties as well. How does hibernates knows what is the primary key using @Id in the object
```bash
public interface JpaRepository<T, ID>
```

Look for all dependency associated with the given dependency
```bash
mvn dependency:tree -Dincludes=velocity:velocity
```
This will construct the entire tree
```bash
mvn dependency:tree
```
