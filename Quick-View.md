Welcome to the RestAssuredJava wiki!

# **Dependency**


Maven:
<dependency>
      <groupId>io.rest-assured</groupId>
      <artifactId>rest-assured</artifactId>
      <version>5.3.0</version>
      <scope>test</scope>
</dependency>

_Rest Assured has own jsonpath library and rest assured includes JsonPath as transitive dependencies.so No need to add json path dependency explictly if you use maven to downlaod rest assured._

# 
JsonPath For Rest Assured

Package : io.restassured.path.json
Class : JsonPath

_Note that this JsonPath implementation uses [Groovy's GPath](http://groovy-lang.org/processing-xml.html#_gpath) syntax and is not to be confused with Kalle Stenflo's [JsonPath](https://github.com/json-path/JsonPath) implementation._

E.g. given the following Object document:

    {
    	"store": {
    		"book": [
    			{
    				"category": "reference",
    				"author": "Nigel Rees",
    				"title": "Sayings of the Century",
    				"price": 8.95
    			},
    			{
    				"category": "fiction",
    				"author": "Evelyn Waugh",
    				"title": "Sword of Honour",
    				"price": 12.99
    			},
    			{
    				"category": "fiction",
    				"author": "Herman Melville",
    				"title": "Moby Dick",
    				"isbn": "0-553-21311-3",
    				"price": 8.99
    			},
    			{
    				"category": "fiction",
    				"author": "J. R. R. Tolkien",
    				"title": "The Lord of the Rings",
    				"isbn": "0-395-19395-8",
    				"price": 22.99
    			}
    		],
    		"bicycle": {
    			"color": "red",
    			"price": 19.95
    		}
    	}
    }
    


To get a list of all book categories:
 List<String> categories = with(Object).get("store.book.category");
 
Get the first book category:

 String category = with(Object).get("store.book[0].category");
 
Get the last book category: *******Do Note About negative indexing.*********

 String category = with(Object).get("store.book[-1].category");
 
Get all books with price between 5 and 15:

 List<Map> books = with(Object).get("store.book.findAll { book -> book.price >= 5 && book.price <= 15 }");
 
The JsonPath implementation of rest-assured uses a Groovy shell to evaluate expressions so be careful when injecting user input into the expression. For example avoid doing this:

 String name = System.console().readLine();
 List<Map> books = with(Object).get("store.book.findAll { book -> book.author == " + name + " }");
 
Instead use the method like this:
 String name = System.console().readLine();
 List<Map> books = with(Object).param("name", name).get("store.book.findAll { book -> book.author == name }");

## Another Example for CHAT GPT.

1. Dot notation: Rest Assured allows you to extract values from JSON responses using dot notation. Here's an example:

   import io.restassured.RestAssured;
   String json = "{\"name\": \"John\", \"age\": 30, \"city\": \"New York\"}";
   String name = RestAssured
       .given()
       .contentType("application/json")
       .body(json)
       .when()
       .post("/api/endpoint")
       .then()
       .extract()
       .path("name");
   System.out.println(name);  // Accesses the value of "name" property

2. Indexing: If an element is an array in the JSON response, you can use indexing to access specific elements within the array. Here's an example:
   import io.restassured.RestAssured;
   String json = "[{\"name\": \"John\"}, {\"name\": \"Jane\"}, {\"name\": \"Bob\"}]";
   String firstName = RestAssured
       .given()
       .contentType("application/json")
       .body(json)
       .when()
       .post("/api/endpoint")
       .then()
       .extract()
       .path("[0].name");
   System.out.println(firstName);  
// Accesses the name property of the first object in the array
  
3. Wildcards: Rest Assured does not provide built-in wildcard functionality like GPath or JSONPath. However, you can use alternative approaches such as converting the JSON response to a `List` and iterating over it. Here's an example:
   import io.restassured.RestAssured;
   import io.restassured.path.json.JsonPath;
   String json = "[{\"name\": \"John\"}, {\"name\": \"Jane\"}, {\"name\": \"Bob\"}]";
   List<String> names = JsonPath.from(json).getList("name");
   for (String name : names) {
       System.out.println(name);  // Prints the value of "name" property for each object in the array
   }
4. Filtering: Rest Assured does not provide direct filtering capabilities. However, you can use other techniques, such as using Java streams or iterating over the JSON response manually, to achieve filtering. Here's an example using Java streams:
   import io.restassured.RestAssured;
   import io.restassured.path.json.JsonPath;
   String json = "[{\"name\": \"John\", \"age\": 30}, {\"name\": \"Jane\", \"age\": 25}, {\"name\": \"Bob\", \"age\": 40}]";
   List<String> filteredNames = JsonPath.from(json)
       .getList("findAll { it.age > 30 }.name");
   System.out.println(filteredNames);  // Prints the names of objects with age greater than 30

##  Tare other interesting methods that we can use on collections in Groovy as well, for example:

find – finds the first item matching a closure predicate
collect – collect the return value of calling a closure on each item in a collection
sum – Sum all the items in the collection
max/min – returns the max/min values of the collection

# Static imports

In order to use REST assured effectively it's recommended to statically import methods from the following classes:

io.restassured.RestAssured.*
io.restassured.matcher.RestAssuredMatchers.*
org.hamcrest.Matchers.*

