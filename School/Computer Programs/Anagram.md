```java
import java.util.Arrays;

public class AnagramChecker {

// Method to check if two strings are anagrams
public static boolean areAnagrams(String str1, String str2) {
	// Remove whitespace and convert to lower case
	str1 = str1.replaceAll("\\s+", "").toLowerCase();
	str2 = str2.replaceAll("\\s+", "").toLowerCase();

    //If lengths are not the same, they cannot be anagrams
	if (str1.length() != str2.length()) {
		return false;
	}

	// Convert strings to character arrays
	char[] charArray1 = str1.toCharArray();
	char[] charArray2 = str2.toCharArray();

	// Sort the character arrays
	Arrays.sort(charArray1);
	Arrays.sort(charArray2);

	// Compare sorted arrays
	return Arrays.equals(charArray1, charArray2);
}

public static void main(String[] args) {
	String string1 = "Listen";
	String string2 = "Silent";

	if (areAnagrams(string1, string2)) {
		System.out.println(string1 + " and " + string2 + " are anagrams.");
	} else {
		System.out.println(string1 + " and " + string2 + " are not anagrams.");
	}
  }
}
```