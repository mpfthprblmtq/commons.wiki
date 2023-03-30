A utility class that handles searching and finding regex matches in given Strings.

**Example Usage:**

```java
import com.mpfthprblmtq.commons.utils.RegexUtils;

public class MainTest {

    @Test
    public void testRegexUtils() {

        String toCheck = "2022 asdf 7890 what 38";

        // get one match (gets first match)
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