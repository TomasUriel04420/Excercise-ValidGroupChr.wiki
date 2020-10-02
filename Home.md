## Welcome to the Excercise-ValidGroupChr wiki!

A variable length string is provided, which contains among other possible characters the signs **'[', ']', '{', '}', '(', ')'**, the objective is to evaluate if all the signs open and they close properly.

**For example:**

* **"() ()"**: This string is correct since the characters are correctly opened and closed
* **"{]"**: This string is incorrect since the '{' sign is not closed.
* **"[()]"**: This string is correct since the '[' sign and the '(' sign are closed correctly.

The code provided has a FormatValidator Class with a method called validateFormat, this method should return true if the string has the correct format and false otherwise. 