A utility class that interacts with web pages and API calls.

## Opening Web Pages

WebUtils provides a function that opens a web page in the user's default browser.

[`Source Code`](https://github.com/mpfthprblmtq/commons/blob/main/java-commons/src/main/java/com/mpfthprblmtq/commons/utils/WebUtils.java#L31-L46)

**Example Usage:**

```java
import com.mpfthprblmtq.commons.utils.WebUtils;

public class Main {
    public static void main(String[] args) {
        String url = "https://github.com/mpfthprblmtq/commons/tree/main/java-commons";
        WebUtils.openPage(url); // will open the url in the system's default browser
    }
}
```

## Making API Calls

WebUtils also provides a get and post function for simple API functions.  As part of the commons library, there are two objects you should use with the get and post calls, `RequestURL` and `RequestProperties`.

### RequestURL

A builder class to create a URL object for use in an API call.

[`Source Code`](https://github.com/mpfthprblmtq/commons/blob/main/java-commons/src/main/java/com/mpfthprblmtq/commons/objects/RequestURL.java)

**Example Usage:**

```java
import java.net.URL;

public class Main {
   public static void main(String[] args) {
       private final String BASE_URL = "http://localhost:8080/{id}";
       private final int LIMIT = 10;
       
      // create the url
      URL url = new RequestURL()
              .withBaseUrl(BASE_URL)
              .withUrlParam("id", id)
              .withQueryParam("limit", String.valueOf(LIMIT))
              .buildUrl();
   }
}
```

The above code will create a new URL object that looks like this:

```
http://localhost:8080/id?limit=10
```

### RequestProperties

A builder class to create RequestProperties for use in an API call.  The `properties` field is a Map<String, String> that is used as headers on the request.

[`Source Code`](https://github.com/mpfthprblmtq/commons/blob/main/java-commons/src/main/java/com/mpfthprblmtq/commons/objects/RequestProperties.java)

**Example Usage:**

```java
public class Main {
    public static void main(String[] args) {
       // set up the request
       RequestProperties requestProperties = new RequestProperties()
               .withProperty("Accept", "application/json")
               .withProperty("Content-Type", "application/json")
               .withProperty("Authorization", "Bearer " + token.getToken())
               .build();
    }
}
```

`RequestProperties` also has a String `body` field that gets added to the request for POST requests.

```java
import com.fasterxml.jackson.databind.ObjectMapper;

public class Main {
    public static void main(String[] args) {
        ObjectMapper mapper = new ObjectMapper();
        
        Map<String, String> bodyMap = new HashMap<>();
        bodyMap.put("bodyKey", "bodyValue");
        String bodyString = mapper.writeValueAsString(bodyMap);

        // set up the request
        RequestProperties requestProperties = new RequestProperties()
                .withProperty("Accept", "application/json")
                .withProperty("Content-Type", "application/json")
                .withProperty("Authorization", "Bearer " + token.getToken())
                .withBody(bodyString)
                .build();
    }
}
```

### All Together

Building the `RequestURL` and `RequestProperties` will allow you to make the API call, which can look like this:

```java
public class Main {
    public static void main(String[] args) {
        private final String BASE_URL = "http://localhost:8080/{id}";
        private final int LIMIT = 10;

        // create the url
        URL url = new RequestURL()
                .withBaseUrl(BASE_URL)
                .withUrlParam("id", id)
                .withQueryParam("limit", String.valueOf(LIMIT))
                .buildUrl();
        
        // set up the request
        RequestProperties requestProperties = new RequestProperties()
                .withProperty("Accept", "application/json")
                .withProperty("Content-Type", "application/json")
                .withProperty("Authorization", "Bearer " + token.getToken())
                .build();

        // make the request
        ResponseObject response = WebUtils.get(url, requestProperties, ResponseObject.class);
    }
}
```