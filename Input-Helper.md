A command line-based helper that takes user input and validates it based on a regex parameter.

## Usage with custom regex verifier

You can use the `getInput()` function to get custom input with a regex verifier to make sure the user is inputting the correct values/options.  You will need to create an instance of the InputHelper so that you can use the InputStream and OutputStream to capture input.  Using the default `InputHelper` constructor will set the Input and Output streams to `System.in` and `System.out`, repectively.

[`InputHelper.getInput()`](https://github.com/mpfthprblmtq/commons/blob/main/java-commons/src/main/java/com/mpfthprblmtq/commons/helpers/InputHelper.java#L59-L83)

```java
public class Main {
    public static void main(String[] args) {

        // create the InputHelper
        InputHelper inputHelper = new InputHelper();
        
        // get the user's input
        String input = inputHelper.getInput(
            "Which option would you like to use?\n [1] Option 1\n [2] Option 2\n [3] Option 3",
            "[123]",
            "Invalid input, try again!"
        );
        
        // process with result
        switch(input) {
            case 1:
                option1();
                break;
            case 2:
                option2();
                break;
            case 3:
                option3();
                break;
        }
    }
}
```

The above code will execute the following in a terminal/command based program:

```
> Which option would you like to use?
>  [1] Option 1
>  [2] Option 2
>  [3] Option 3
>    : 
```

Then the user can enter either 1, 2, or 3, since that is what the regex verifier allows (`[123]`).  However, if they mistype or enter an option that doesn't meet the regex verifier, then they get the error message and are prompted for the same input:

```
> Which option would you like to use?
>  [1] Option 1
>  [2] Option 2
>  [3] Option 3
>    : 4
> Invalid input, try again!
>
> Which option would you like to use?
>  [1] Option 1
>  [2] Option 2
>  [3] Option 3
>    :
```

If, at any point, the user would like to break out of the input and exit the program, they can simply type "exit" to quit the program.

<br>

## Usage with Yes/No input

There is also a method called `getYesNoInput()` that only takes in a query parameter to ask the user, and validates the user's input on the regex `^[YyNn]$`, which only accepts lowercase or uppercase Y or N, for Yes and No.

Just like with the prior scenario, you will need to create an instance of `InputHelper` to use it.

[`InputHelper.getYesNoInput()`](https://github.com/mpfthprblmtq/commons/blob/main/java-commons/src/main/java/com/mpfthprblmtq/commons/helpers/InputHelper.java#L91-L117)

```java
public class Main {
    public static void main(String[] args) {

        // create the InputHelper
        InputHelper inputHelper = new InputHelper();
        
        // get the user's input
        boolean shouldContinue = inputHelper.getYesNoInput(
            "Would you like to continue?"
        );
        
        // process with result (true means yes, false means no)
        if (shouldContinue) {
            doSomethingWithYes();
        } else {
            doSomethingWithNo();
        }
    }
}
```

Running the code above will result in the following command line output:

```
> Would you like to continue?
>    : 
```

The user can then enter uppercase or lowercase Y or N as valid input.  If the user mistypes or gives invalid input, the program will show an error message and ask the user to try again:

```
> Would you like to continue?
>    : E
> Invalid input, need either Y or N (Yes/No).
>
> Would you like to continue?
>    :
```