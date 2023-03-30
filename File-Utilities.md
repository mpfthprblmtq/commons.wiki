A utility class that has some file based methods like listing all files in a directory, cleaning filenames, 
deleting folders, opening files, a "Show in Folder" function, a utility function to find the starting point in a group 
of files, and a fully customizable Swing JFileChooser.

**Example Usage:**

```java
import com.mpfthprblmtq.commons.utils.FileUtils;

import javax.swing.*;

public class Main {
    public static void main(String[] args) {
        // gets all the files in a directory
        List<File> filesInDirectory = FileUtils.listFiles(new File("path/to/directory"));

        // will open file with whatever default application is configured for your system
        FileUtils.openFile(file);

        // will open Finder/File Explorer in the directory the file is in
        FileUtils.showInFolder(file);

        // will rename/move the oldFile parameter to the newFile parameter
        boolean renameResult = FileUtils.rename(oldFile, newFile);

        // will delete the directory and all of its contents
        boolean deleteResult = FileUtils.deleteFolder(directory);

        // will return the base file that is the shared parent across all files in the list
        File startingPoint = FileUtils.getStartingPoint(filesInDirectory);

        // launches a fully customizable JFileChooser
        File[] chosenFiles = FileUtils.launchJFileChooser(
                "Title", "Select", JFileChooser.FILES_ONLY, true, startingPoint, null);
    }
}
```