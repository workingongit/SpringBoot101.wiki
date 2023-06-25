## Features of SpringBoot

Two pillars on which SpringBoot stands :-

**IOC (Inversion of Control)**  

Instead of you doing the task someone else is doing the task for you. Instead of you creating the object SpringBoot will create object for you. You obiviously have to tell SpringBoot to create the object adding **@Component** annotation. Object Lifecycle is now managed by Spring , you dont have to worry about how object is created and where this object is stored. 

Now once the object is created it is stored in **IOC container or Application Context** (this will be seen in logs , IOC container is just hypothetical term). It will be stored in memory, once you run the app again older Application Context will be deleted.

Every information stored in Application Context is form of **Bean**. Bean is an alias to all the things which are stored in the container and having a scope(Singleton or Prototype ,etc). Bean can be any object of classes or properties or some other thing 

In short , Asking spring to create something which is stored in container and accessible throughout the lifecycle of spring. Once the server stops this container gets deleted as it stored in memory

**DI (Dependency Injection)**

Dependency and Injection. Something which already exists in IOC container ie bean, we can refrence this bean in any other class . Injecting the bean which already exists in IOC container
Advantage of DI 
- If we have 100 classes , you will have to create various instance of that particular class everyehere . This will increase the space where as in DI you will have to create just one instance of the class 

**IOC** ----> **Bean** ----> **Dependency Injection**

If a class is not a bean then you wont be able to inject any other bean . Annotation for injecting bean from IOC container to the current class is **@Autowired** 

```bash
Creating shared instance of Singleton bean 
```

This means you are able to run the same bean in different classes. If we dont save singletone bean  in IOC container we wont acheive sharing of instance.

### UseCase-1

If there are 3 classes :- Demo , DemoController & DemoService

***DemoController***
```bash
@Autowired
DemoService demoService;

@GetMapping("/")
public String demoFunc(){
DemoService demoServ = new DemoService;
System.out.println(demoServ.getDemo().getName()); //null or NPE
return String.valueOf(new Random().nextInt());
}
```
New object demoServ is created in between when the object is invoked. DemoServive is not a bean now , it is a standalone java class ,therefore underlying autowiring wont work for this.

***DemoService***
```bash
@Component
Class DemoService {
@Autowired
Demo demo;

public Demo getDemo(){
System.out.println(demo.getName()); 
}
}
```

***Demo***
```bash
@Getter
@Setter
Class Demo{
Integer id;
String name;
}
```

### UseCase-2

***DemoController2***
```bash
@Autowired
DemoService demoService;

@GetMapping("/")
public String demoFunc(){
DemoService demoServ = new DemoService;
System.out.println(demoServ.getDemo().getName()); //null or NPE
return String.valueOf(new Random().nextInt());
}
```

In case scope is declared Prototype, demoService beans will be created if it is referenced and will be different from the bean created by demoService bean in DemoController class. Across the class the it would be same but in case of two different class it might be different.


***DemoController***
```bash
@Autowired
DemoService demoService;

@GetMapping("/")
public String demoFunc(){
DemoService demoServ = new DemoService;
System.out.println(demoServ.getDemo().getName()); //null or NPE
return String.valueOf(new Random().nextInt());
}
```


***DemoService***
```bash
@Component
@Scope("Prototype")
Class DemoService {
@Autowired
Demo demo;

public Demo getDemo(){
System.out.println(demo.getName()); 
}
}
```

Scope by default is Singleton. If scope is declared as Prototype bean will be created only when it is referenced otherwise it wont get created. It wont get stored in IOC container. It create a reference of DemoService and attaches to DemoController. It is not shared instance as the instance changes.

***Demo***
```bash
@Getter
@Setter
Class Demo{
Integer id;
String name;
}
```

Inheritance does not have to do with annotation it inherit the function not annotation. There also it will be two different instances.

***DemoService***
```bash
@Component
@Scope("Prototype")
Class DemoService {
@Autowired
Demo demo;

public DemoService(){
System.out.println("Create instance of demoservice" , this);
}

public DemoService(Obj A, Obj B){
System.out.println("Create instance of demoservice" +a+" "+b);
}

/* 
 *  More than one parameterized contructor 
 *  will lead to problem as spring will not be 
 *  able to know which contructor to call
*/
public DemoService(Obj A){
System.out.println("Create instance of demoservice" +a);
}

public Demo getDemo(){
System.out.println(demo.getName()); 
}
}
```
Whenenver we defining parameterized constructor of a bean, we always need to pass beans as a paramater to the contructor. ***In case of multiple constuctor , you can tell spring which contructor to invoke by adding @Autowired annotation***

How to configure beans which are not object ?

We can define a custom property in application.properties and this property will be stored in application context and is considered as bean . Pass parameter as property and not as a object
```bash
//Constuctor injection 
public DemoService(Obj A, Obj B, @Value("${my_prop}") String prop){
System.out.println("Create instance of demoservice" +a+" "+b+" "+prop);
}
```

Instead of autowiring at constructor level we run add property at class level. prop will be initialized after constructor is called.
```bash
//Field injection
@Value("${my_prop}") 
String prop;

public DemoService(Obj A, Obj B){
System.out.println("Create instance of demoservice" +a+" "+b+" "+prop); // prop value will be null
}
```

Two beans below :- 
```bash
@Component
class A{

}
```

```bash
@Component
class B{

}
```
**@Autowired injection** 

Field Injection
```bash
@Autowired
DemoService demoService;
```

Constructor Injection
```bash
private DemoService demoService;
public DemoService(DemoService demoService){
this.demoService = demoService;
}
```

**@Target**

@RestContoller has @Target which tells it can be applied to class, interface or enum. Cannot be applied to parameter

@Autowired cannot be applied to class

How to create a bean of class which is not defined as bean ?

Define your own config class

@Component applicable to class level 
@Bean - Is applicable to method

```bash
@Configuration //Config is created as bean 
Class Config {
@Bean // ArrayList is created as bean
public ArrayList<Integer> mapper(){
return new ArrayList<>();  
}
}
```


# SpringBoot Database Connectivity

For Performing any DDL and DML operations

***DDL - Data Definition Language*** - Working on schema - index , alter , create new table

***DML - Data Manipulation Language*** - insert into , update, delete

Create CRUD api for a Shopping Cart

```bash
Connection connection = DriverManager.getConnection("jdbc:mysql://localhost:3306/jdbl-23","root","");

Statement statement = connection.createStatement(); //Create empty statement

statement.executeQuery("select * from test where id =1");

```


```bash
//Giving id as 10 does not make any sense as userequestbody does not accept argument as id
{
    "firstName":"Old",
    "lastName":"Singh",
    "email":"ac123@google.com",
    "age":80,
    "id":20
}
```





