# Java Commons

## High Level

This library contains all the JARs for Lombok, Jackson, and Mockito.  JUnit5.7.0 comes bundled with IntelliJ, so no need to include that here.  This allows whatever project you're building to just pull in this library, and everything is included.

### Mocking static classes with Mockito

```java
import org.mockito.InjectMocks;
import org.mockito.Mock;

public class MockTest {

   @Mock
   MyService myServiceMock;

   @InjectMocks
   MyTestedClass underTest;

   @BeforeAll
   static void setup() {
      underTest = new MyService();
      mockStatic(StaticUtilsClass.class);
   }

   @Test
   public void testMocks() {
      // you can mock either object classes or static utilities classes
      when(myServiceMock.methodWithParameters("1", "2")).thenReturn("3");
      when(StaticUtilsClass.staticMethodWithParameters(myObject)).thenReturn("testString");
      
      String result = underTest.performLogic();
      assertNotNull(result);
   }
}
```

<br>

## Contents

Here's what's under the hood:

### Helpers
<details>
  <summary markdown="span">Input Helper</summary>


A command line-based helper that takes user input and validates it based on a regex parameter.

**Example Usage:**

```java
public class Main {
    public static void main(String[] args) {
        
        // get the user's input
        String input = InputHelper.getInput(
            "Would you like to continue? [Y/N]",
            "[YyNn]{1}",
            "Invalid input, try again!"
        );
        
        // process with result
        if (input.equals("Y") || input.equals("y")) {
            doSomethingWithYes();
        } else {
            doSomethingWithNo();
        }
    }
}

```
</details>

### Loggers
<details>
  <summary markdown="span">Logger</summary>


A configurable logger that logs things to the console or to a file.  

The first parameter in the constructor is a String path where it creates a "support" directory, and within that directory, a `Logs` folder where it will create an `eventLog.log` file and an `errorLog.log` file.  
The second parameter is a `developerMode` boolean that tells the logger if we should use the files for logging or just stick to the console (usually your IDE's console).

**Example Usage:**

```java
public class Main {
    public static void main(String[] args) {
        // initialize the logger
        Logger logger = new Logger("path/to/support/directory", true);
        
        // use the logger
        try {
            doSomething();
            logger.logEvent("Something successfully done!");
        } catch (Exception e) {
            logger.logError("Something went wrong!");
            // or
            logger.logError("Something went wrong, but with an exception!", e);
        }
    }
}
```

The code above will result in log messages that look like this:
```log
[01/02/03 04:05] SomeClassName.SomeMethod - Something successfully done!
[01/02/03 04:05] SomeClassName.SomeMethod:99 - Something went wrong!
[01/02/03 04:05] SomeClassName.SomeMethod:99 - Something went wrong, but with an exception!
                 Exception Details:  Exception message
```

</details>

### Objects
<details>
  <summary markdown="span">RequestProperties</summary>


A builder class to create RequestProperties for use in an API call.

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

       // make the request
       String response = WebUtils.get(url, requestProperties.getProperties());
    }
}
```
</details> 


<details>
  <summary markdown="span">RequestURL</summary>


A builder class to create a URL object for use in an API call.

**Example Usage:**

```java
import java.net.URL;

public class Main {
   public static void main(String[] args) {
      // create the url
      URL url = new RequestURL()
              .withBaseUrl(Constants.BASE_URL)
              .withUrlParam("id", id)
              .withQueryParam("limit", String.valueOf(Constants.LIMIT))
              .buildUrl();
   }
}
```
</details> 

### Utilities
<details>
  <summary markdown="span">CollectionUtils</summary>


A utility class that handles simple collection functions.

**Example Usage:**

```java
import com.mpfthprblmtq.commons.utils.CollectionUtils;

public class Main {
   public static void main(String[] args) {

      List<String> stringList = getStringList();
      if (CollectionUtils.isEmpty(stringList)) {
         // handle an empty (or null) list
         log.debug("stringList is empty!");
      }

      // create a list from given values
      List<String> createdStringList = CollectionUtils.createList("1", "deux", "three");
      assertEquals(3, createdStringList.size());
   }
}
```
</details>  

<details>
  <summary markdown="span">DateUtils</summary>


A utility class that handles the parsing of dates from strings and vice versa.  Currently, the only date formats I have in there are a simple date (MM-dd-yyyy) and a more complicated datetime (MM/dd/yyyy HH:mm:ss) mainly for logging.  But you can pass it your own SimpleDateFormat object and let the utility parse things for you.

**Example Usage:**

```java
import com.mpfthprblmtq.commons.utils.DateUtils;

import java.text.SimpleDateFormat;
import java.util.Date;

public class Main {
    public static void main(String[] args) {
        // get a Date object from a MM-dd-yyyy formatted String
        Date simpleDateFromString = DateUtils.getSimpleDate("03-23-1994");
        // get a Date object from a MM/dd/yyyy HH:mm:ss formatted String
        Date detailDateFromString = DateUtils.getDetailedDateTime("03/23/1994 01:02:03");
        // get a Date object from a custom formatted String
        Date customDateFromString = DateUtils.getCustomDateTime("03 23 1994", new SimpleDateFormat("MM dd yyyy"));

        // get a simple formatted String from a Date object
        String simpleDateString = DateUtils.formatSimpleDate(simpleDateFromString);
        // get a detailed formatted String from a Date object
        String detailedDateString = DateUtils.formatDetailedDateTime(detailDateFromString);
        // get a custom formatted String from a Date object
        String customDateString = DateUtils.formatCustomDateTime(customDateFromString, new SimpleDateFormat("MM dd yyyy"));

        // check if a date is the same as today
        boolean isSame = DateUtils.isDateSameAsToday(new Date());           // will return true since new Date() returns the current day
        boolean isSame = DateUtils.isDateSameAsToday(simpleDateFromString); // will return false since the date being handed to the method is 03/23/1994
    }
}
```
</details>  

<details>
  <summary markdown="span">FileUtils</summary>


A utility class that has some file based methods like listing all files in a directory, cleaning filenames, deleting folders, opening files, a "Show in Folder" function, a utility function to find the starting point in a group of files, and a fully customizable Swing JFileChooser.

**Example Usage:**

```java
import com.mpfthprblmtq.commons.utils.FileUtils;

public class Main {
    public static void main(String[] args) {
        // gets all the files in a directory
        List<File> filesInDirectory = FileUtils.listFiles(new File("path/to/directory"));

        FileUtils.openFile(file);   // will open file with whatever default application is configured for your system
        FileUtils.showInFolder(file);   // will open Finder/File Explorer in the directory the file is in
    }
}
```

</details>

<details>
  <summary markdown="span">RegexUtils</summary>


A utility class that handles searching and finding regex matches in given strings.

**Example Usage:**

```java
import com.mpfthprblmtq.commons.utils.RegexUtils;

import java.util.Arrays;

public class Main {
   public static void main(String[] args) {

      String toCheck = "2022 asdf 7890 what 38";

      // get one match
      String match = RegexUtils.getMatchedGroup(toCheck, "(?<word>[A-Za-z]+)", "word");
      assertEquals("what", match);

      // get all matches
      List<String> matches = RegexUtils.getAllMatchesForGroup(toCheck, "(?<word>[A-Za-z]+)", "word");
      assertEquals(Arrays.asList("asdf", "what"), matches);
      
      // get all matches for each group
      Map<String, String> matches = RegexUtils.getAllMatchesForGroups(
              toCheck, "((?<year>\\d{4})|(?<word>[A-Za-z]+))", Arrays.asList("year", "word"));
      assertEquals(2, matches.size());
      assertEquals(2, matches.get("year").size());
      assertEquals(2, matches.get("word").size());
      assertEquals("2022", matches.get("year").get(0));
      assertEquals("7890", matches.get("year").get(1));
      assertEquals("asdf", matches.get("word").get(0));
      assertEquals("what", matches.get("word").get(1));
   }
}
```
</details>  

<details>
  <summary markdown="span">StringUtils</summary>


A utility class that has some basic null-safe String interpolation functions, like isEmpty, isNotEmpty, some number formatting methods, and a function to check if all elements in an array/list are the same.

**Example Usage:**

```java
import com.mpfthprblmtq.commons.utils.StringUtils;

public class Main {
    public static void main(String[] args) {
        boolean result1 = StringUtils.isEmpty("");  // will return true
        boolean result2 = StringUtils.isEmpty("test");  // will return false
        String result3 = StringUtils.validateString(null);   // will return in a blank string
        String result4 = StringUtils.formatNumber(123456789);    // will return "123,456,789"
    }
}
```
</details>

<details>
  <summary markdown="span">WebUtils</summary>


A utility class for opening web pages.  (That's currently all it has)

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
</details>

### Wrappers

<details>
  <summary markdown="span">JsonWrapper</summary>


A jackson utility for an ObjectMapper, with a builder pattern.  (Really just eliminates the Jackson import)

**Example Usage:**

```java
import com.mpfthprblmtq.commons.wrappers.JsonWrapper;

public class Main {
    public static void main(String[] args) {
        // default wrapper with setter method
        JsonWrapper wrapper = new JsonWrapper();
        wrapper.setProperty(JsonWrapper.ALLOW_COMMENTS, true);

        // wrapper with builder pattern
        JsonWrapper builderWrapper = new JsonWrapper()
                .withProperty(JsonWrapper.ALLOW_COMMENTS, true)
                .withProperty(JsonWrapper.ALLOW_SINGLE_QUOTES, true)
                .withProperty(JsonWrapper.IGNORE_UNDEFINED, true);
    }
}
```
</details>