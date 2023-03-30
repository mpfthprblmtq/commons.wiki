A utility class that has some basic null-safe String interpolation functions:

* `isEmpty()`/`isNotEmpty()`: Null safe function to see if a string is null/blank/empty or not
* `validateString()`: Function that returns the toString() function of the object passed in is not null, else returns an
empty string
* `equals()`/`equalsIgnoreCase()`: Null safe function to see if two Strings are equal
* `truncateWithEllipses()`/`truncateWithEllipsesTrailing()`: Truncates a string with ellipses (...) based on a length
value passed in
* `formatNumber()`: Formats number with either the default locale or a local you pass in
* `padZeros()`: Pads zeros on the object you pass it
* `formatForCurrency()`: Formats a value for currency with the default locale or a locale you pass in
* `findCommonString()`: Finds the common String from a list of Strings
* `checkIfSame()`: Checks to see if all Strings in a given list are equal a String passed in

**Example Usage:**

```java
import com.mpfthprblmtq.commons.utils.StringUtils;
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.Locale;

public class MainTest {

    @Test
    public void testStringUtils() {
        assertTrue(StringUtils.isEmpty(""));
        assertTrue(StringUtils.isEmpty(null));
        assertTrue(StringUtils.isNotEmpty("test"));

        assertTrue(StringUtils.equals("test", "test"));
        assertTrue(StringUtils.equalsIgnoreCase("test", "TEST"));
        assertTrue(StringUtils.equals(null, null));
        assertFalse(StringUtils.equals(null, "test"));

        assertEquals("", StringUtils.validateString(null));
        assertEquals("test", StringUtils.validateString("test"));
        assertEquals("", StringUtils.validateString(new Object()));

        assertEquals("1.025,7", StringUtils.formatNumber(1025.7, Locale.forLanguageTag("de-DE")));
        assertEquals("$4.20", StringUtils.formatNumberForCurrency(4.2));

        assertEquals("0003", StringUtils.padZeros(3, 4));

        assertEquals("test", StringUtils.findCommonString(Arrays.asList("test1", "test2", "this is a test")));
        
        assertTrue(StringUtils.checkIfSame(Arrays.asList("test", "test", "test")));
        
        assertEquals("This is a very...", StringUtils.truncateWithEllipses("This is a very long String", 16));
    }
}
```