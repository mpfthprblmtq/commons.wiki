A utility class that handles the parsing of dates from strings and vice versa.  Currently, the only date formats I have 
in there are a simple date (MM-dd-yyyy) and a more complicated datetime (MM/dd/yyyy HH:mm:ss) mainly for logging.  
But you can pass it your own SimpleDateFormat object and let the utility parse things for you.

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
        
        // will return true since new Date() returns the current day
        boolean isSame = DateUtils.isDateSameAsToday(new Date());
        
        // will return false since the date being handed to the method is 03/23/1994
        boolean isSame = DateUtils.isDateSameAsToday(simpleDateFromString);
    }
}
```