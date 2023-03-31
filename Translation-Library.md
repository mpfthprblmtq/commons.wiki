A fully fleshed out translation library capable of taking either JSON or YAML file input with key/value translation 
pairs, and the availability as either using a static version or an object version for autowiring or dependency injection.

## Setting Up

You'll need either a JSON or YAML file that contains all your translations.  The file will be mapped to 
[this object](https://github.com/mpfthprblmtq/commons/blob/main/java-commons/src/main/java/com/mpfthprblmtq/commons/translation/model/Dictionary.java),
so your file will need to look like one of the examples below.

The `subDictionaryPaths` field is a list of file paths that lead to other translation files.  Those files will look just
like the main files, and you can have any nested translation files as you want.  This eliminates a common problem with
some other translation libraries where your translation files can get super monolithic.  Separating the files out like
this allows you to potentially break out multiple translation files into more manageable files broken up by feature,
page/window, or use case.

The `dictionaryValues` field is a map that contains the key/value pairs for your keys and their translated values.

```json
{
  "subDictionaryPaths": [
    "/resources/path/to/subDictionary.json",
    "/resources/path/to/other/subDictionary.json"
  ],
  "dictionaryValues": {
    "HELLO_WORLD": "Hello, world!",
    "GOODBYE_WORLD": "Goodbye, world!"
  }
}
```

or

```yaml
subDictionaryPaths:
  - /resources/path/to/subDictionary.yaml
  - /resources/path/to/other/subDictionary.yaml
dictionaryValues:
  HELLO_WORLD: Hello, world!
  GOODBYE_WORLD: Goodbye, world!
```

It would benefit you to include the locale **in xx-XX format**, as that is what the library will use to determine the
`java.util.Locale` to attribute your translation file to.  The library can automatically discern the Locale from the
filepath in other formats, such as en_US, eng-USA, or eng_USA, but for the most efficient processing, you should use the
ISO2 version with a hyphen separating the language and country tags.  
If the library is not able to discern the Locale from the file path or name, you will get an exception stating that the
Locale could not be found.

A good example of a file path like that would be `/resources/translations/en-US/en-US.yaml` or something similar. 

## How to Implement and Use

### Translation Instance

Using the Object-Oriented variant of the translation library allows you to use dependency injection for use across your
entire application.  This approach allows for more direct control over your translation libraries.

```java
import com.mpfthprblmtq.commons.translation.TranslationInstance;
import com.mpfthprblmtq.commons.utils.CollectionUtils;

import java.util.Locale;

public class Main {

    TranslationInstance translation;

    public static void main(String[] args) {

        // initialize the translation instance with a list of translation files
        translation = new TranslationInstance(CollectionUtils.createList(
                "/resources/translations/en-US.yaml", "/resources/translations/de-DE.yaml"));

        // set the locale to use
        translation.setCurrentLocale(Locale.forLanguageTag("en-US"));
        
        // use the translation
        assertEquals("Hello, world!", translation.t("HELLO_WORLD"));
    }
}
```

### Static Implementation

Using the static implementation allows you to simply initialize the static instance of the translation library.
This approach allows for less control, but would be best suited for smaller applications where you don't have 
dependency injection or similar practices.

```java
import com.mpfthprblmtq.commons.translation.TranslationInstance;
import com.mpfthprblmtq.commons.utils.CollectionUtils;

import static com.mpfthprblmtq.commons.translation.Translation.t;

import java.util.Locale;

public class Main {

    TranslationInstance translation;

    public static void main(String[] args) {

        // initialize the translation library with a list of translation files
        Translation.initializeTranslationFiles(CollectionUtils.createList(
                "/resources/translations/en-US.yaml", "/resources/translations/de-DE.yaml"));
        
        // set the locale to use
        Translation.setCurrentLocale(Locale.forLanguageTag("de-DE"));
        
        // use the translation function t
        assertEquals("Hello, world!", t("HELLO_WORLD"));
    }
}
```

Note the use of the static import of the `t` function.

## Other Tips/Tricks

### Retrieving supported Locales

Both the static implementation and the object implementation provide a `getSupportedLocales()` method that returns the list of all Locales that the translation library currently supports, based on the files it was initialized with.  You can use this method to provide a list of supported Locales for the user to choose in your application.

### Substitutions in Translations

You are also able to use substitutions in your translations.  Add the `{}` characters anywhere you'd like to have a substitution in your translated string, then you can use an overloaded `t` method to pass in as many substitutions you need.  Take, for example, this german:

```yaml
dictionaryValues:
  I_HAVE_BANANAS: Ich habe {} Bananen!
```

Then, when you want to use substitutions, you would call the `t` function like this:

```java
t("I_HAVE_BANANAS", 3);
```

This will result in the text "Ich habe 3 Bananen!" which translates to "I have 3 bananas!"

### Best Practices

It would be wise to store all of your translation keys in a file separate from everything else.  That way, if you need to make a change to any of your keys for some reason, you would only need to modify it in this one file, and the changes will reflect in your whole application.  For instance, you can have a file called `TranslationConstants.java` which might look something like this:

```java
public class TranslationConstants {
    public static final String HELLO_WORLD = "HELLO_WORLD";
    public static final String GOODBYE_WORLD = "GOODBYE_WORLD";
}
```