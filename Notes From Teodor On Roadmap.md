# Notes From Teodor On Roadmap

There's two major choices that remain:
1. How to do database integration
2. Whether to serve HTML as-is, og use a single page app

## Database integration
Play has good options to writing SQL queries manually and parsing the result of these using an object-relational-model (ORM). This is a way to describe how java classes relate to database tables. The result is not having to clutter java code with inline SQL queries. I have used Ebean before, which worked fine, but will be discontinued in future versions of Play Framework. Play's roadmap suggests we use Java Persistence API (JPA), which is standard java, and not from a third party, such as Ebean.

### JPA
I have no experience using JPA, so I'll leave some links:
[How to setup JPA with Play](https://www.playframework.com/documentation/2.2.x/JavaJPA). This lets Play know it has to download and compile JPA and bundle it with the web application.
[How to use JPA](http://www.javaworld.com/article/2077817/java-senderstanding-jpa-part-1-the-object-oriented/java-se/understanding-jpa-part-1-the-object-oriented-paradigm-of-data-persistence.html?page=2). Tutorial on how to use JPA, showing how to use it in code.

There is also a [https://typesafe.com/activator/template/play-spring-data-jpa](template) that could prove useful.

## Hybridaweb as a single page app
A *single page application* is one that allways "stays at the same page" and loads boxes of information as it needs to. Examples include [google.com], [linkedin.com] and [github.com]. This is achieved using javascript instead of HTML for links.
- **A traditional web page** asks the server for *the entire page* at hybrida.no/newsfeed
- **A single page application** only requests the *data it needs to to populate* the newsfeed (a set of newsposts, each with a header, content, author, etc.)

Single page applications are in general considered "harder", because there is another programming language involved (javascript). One also has to write some logic in the backend (java), and some logic in the frontend (javascript), and switch between both.

### Sending data with JSON
For a single page application, the best way to send the data is through JSON. A typical JSON file looks like this:
```json
{
   "username": "teodorlu",
   "stephfather": "Anakin",
   "age": 23,
   "favourite_languages": ["russian", "haskell"]
}
```

Translating between java objects, json objects and javascript objects then becomes necessary.
- **Java -> JSON** is made simple by Play: ``toJson(Object o)`` and ``fromJson(Json j)`` in ``play.libs.Json``.
- JSON objects are really just javascript objects (JSON is short for Javascript Object Notation), so no problems there, the objects arrive in the correct format.
