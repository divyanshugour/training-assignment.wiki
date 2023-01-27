## String, StringBuilder and StringBuffer.

  class GFG {
 
    // Method 1
    // Concatenates to String
    public static void concat1(String s1)
    {
        s1 = s1 + "forgeeks";
    }
 
    // Method 2
    // Concatenates to StringBuilder
    public static void concat2(StringBuilder s2)
    {
        s2.append("forgeeks");
    }
 
    // Method 3
    // Concatenates to StringBuffer
    public static void concat3(StringBuffer s3)
    {
        s3.append("forgeeks");
    }
 
    // Method 4
    // Main driver method
    public static void main(String[] args)
    {
        // Custom input string
        // String 1
        String s1 = "Geeks";
 
        // Calling above defined method
        concat1(s1);
 
        // s1 is not changed
        System.out.println("String: " + s1);
 
        // String 1
        StringBuilder s2 = new StringBuilder("Geeks");
 
        // Calling above defined method
        concat2(s2);
 
        // s2 is changed
        System.out.println("StringBuilder: " + s2);
 
        // String 3
        StringBuffer s3 = new StringBuffer("Geeks");
 
        // Calling above defined method
        concat3(s3);
 
        // s3 is changed
        System.out.println("StringBuffer: " + s3);
    }
  }

**Concat1:** In this method, we pass a [string](https://www.geeksforgeeks.org/strings-in-java/) “Geeks” and perform “s1 = s1 + ”forgeeks”. The string passed from main() is not changed, this is due to the fact that String is immutable. Altering the value of string creates another object and s1 in concat1() stores reference of the new string. References s1 in main() and cocat1() refer to different strings.


**Concat2:** In this method, we pass a string “Geeks” and perform “s2.append(“forgeeks”)” which changes the actual value of the string (in main) to “Geeksforgeeks”. This is due to the simple fact that[ StringBuilder](https://www.geeksforgeeks.org/stringbuilder-class-in-java-with-examples/) is mutable and hence changes its value.


**Concat3:** StringBuilder is similar and can be compatible at all places to [StringBuffer](https://www.geeksforgeeks.org/stringbuffer-class-in-java/) except for the key difference of thread safety. StringBuffer is thread-safe while StringBuilder does not guarantee thread safety which means synchronized methods are present in StringBuffer making control of one thread access at a time while it is not seen in StringBuilder, hence thread-unsafe.


## String manipulation and various methods on String class.

<html>
<body>
<!--StartFragment-->

Method | Description | Return Type
-- | -- | --
charAt() | Returns the character at the specified index (position) | char
codePointAt() | Returns the Unicode of the character at the specified index | int
codePointBefore() | Returns the Unicode of the character before the specified index | int
codePointCount() | Returns the number of Unicode values found in a string. | int
compareTo() | Compares two strings lexicographically | int
compareToIgnoreCase() | Compares two strings lexicographically, ignoring case differences | int
concat() | Appends a string to the end of another string | String
contains() | Checks whether a string contains a sequence of characters | boolean
contentEquals() | Checks whether a string contains the exact same sequence of characters of the specified CharSequence or StringBuffer | boolean
copyValueOf() | Returns a String that represents the characters of the character array | String
endsWith() | Checks whether a string ends with the specified character(s) | boolean
equals() | Compares two strings. Returns true if the strings are equal, and false if not | boolean
equalsIgnoreCase() | Compares two strings, ignoring case considerations | boolean
format() | Returns a formatted string using the specified locale, format string, and arguments | String
getBytes() | Encodes this String into a sequence of bytes using the named charset, storing the result into a new byte array | byte[]
getChars() | Copies characters from a string to an array of chars | void
hashCode() | Returns the hash code of a string | int
indexOf() | Returns the position of the first found occurrence of specified characters in a string | int
intern() | Returns the canonical representation for the string object | String
isEmpty() | Checks whether a string is empty or not | boolean
lastIndexOf() | Returns the position of the last found occurrence of specified characters in a string | int
length() | Returns the length of a specified string | int
matches() | Searches a string for a match against a regular expression, and returns the matches | boolean
offsetByCodePoints() | Returns the index within this String that is offset from the given index by codePointOffset code points | int
regionMatches() | Tests if two string regions are equal | boolean
replace() | Searches a string for a specified value, and returns a new string where the specified values are replaced | String
replaceFirst() | Replaces the first occurrence of a substring that matches the given regular expression with the given replacement | String
replaceAll() | Replaces each substring of this string that matches the given regular expression with the given replacement | String
split() | Splits a string into an array of substrings | String[]
startsWith() | Checks whether a string starts with specified characters | boolean
subSequence() | Returns a new character sequence that is a subsequence of this sequence | CharSequence
substring() | Returns a new string which is the substring of a specified string | String
toCharArray() | Converts this string to a new character array | char[]
toLowerCase() | Converts a string to lower case letters | String
toString() | Returns the value of a String object | String
toUpperCase() | Converts a string to upper case letters | String
trim() | Removes whitespace from both ends of a string | String
valueOf() | Returns the string representation of the specified value | String

<!--EndFragment-->
</body>
</html>

## String and Memory

As we know both Stack and Heap space are part of [Java Virtual Machine (JVM)](https://www.geeksforgeeks.org/jvm-works-jvm-architecture/). But these memory spaces are used for different purposes. Stack space contains specific values that are short-lived whereas Heap space used by Java Runtime to allocate memory to objects and JRE classes. In Java, strings are stored in the heap area. 

Why Java strings stored in Heap, not in Stack? 

Well, String is a class and strings in java treated as an object, hence the object of String class will be stored in Heap, not in the stack area. Let’s go deep into the topic. As we all know we can create string object in two ways i.e 

1) By string literal 

2) By using ‘new’ keyword 

String Literal is created by using a double quote. For Example:

     String s=”Welcome”; 

Here the JVM checks the String Constant Pool. If the string does not exist then a new string instance is created and placed in the pool if the string exists then it will not create a new object rather it will return the reference to the same instance. The cache which stores these string instances is known as String Constant pool or String Pool. In earlier versions of Java up to JDK 6 String pool was located inside PermGen(Permanent Generation) space. But in JDK 7 it is moved to the main heap area.

Why did the String pool move from PermGen to normal heap area?

PermGen space is limited space, the default size is just 64 MB. And it was a problem of creating and storing too many string objects in PermGen space. That’s why the String pool is moved to a larger heap area. To make the java more memory efficient the concept of string literal is used.

By the use of ‘new’ keyword, the JVM will create a new string object in the normal heap area even if the same string object present in the string pool. 

For example:

     String a=new String(“Trident”);





