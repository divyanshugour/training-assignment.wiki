## Working with Dates, TimeZone

<html>
<body>
<!--StartFragment--><p style="box-sizing: inherit; margin-top: 1.2em; margin-bottom: 1.2em; font-size: 15px; color: rgb(0, 0, 0); font-family: Verdana, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Java does not have a built-in Date class, but we can import the<span> </span><code class="w3-codespan" style="box-sizing: inherit; font-family: Consolas, Menlo, &quot;courier new&quot;, monospace; font-size: 15.75px; color: crimson; background-color: rgba(222, 222, 222, 0.3); padding-left: 4px; padding-right: 4px;">java.time</code><span> </span>package to work with the date and time API. The package includes many date and time classes. For example:</p><div class="w3-responsive" style="box-sizing: inherit; display: block; overflow-x: auto; color: rgb(0, 0, 0); font-family: Verdana, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; margin: -16px 0px;">

Class | Description
-- | --
LocalDate | Represents a date (year, month, day (yyyy-MM-dd))
LocalTime | Represents a time (hour, minute, second and nanoseconds (HH-mm-ss-ns))
LocalDateTime | Represents both a date and a time (yyyy-MM-dd-HH-mm-ss-ns)
DateTimeFormatter | Formatter for displaying and parsing date-time objects

</div><!--EndFragment-->
</body>
</html>

## Date Parsing, Conversion

To display the current date, import the java.time.LocalDate class, and use its now() method:

To display the current time (hour, minute, second, and nanoseconds), import the java.time.LocalTime class, and use its now() method:

To display the current date and time, import the java.time.LocalDateTime class, and use its now() method:

You can use the DateTimeFormatter class with the ofPattern() method in the same package to format or parse date-time objects.

    LocalDateTime myDateObj = LocalDateTime.now();
    System.out.println("Before formatting: " + myDateObj);
    DateTimeFormatter myFormatObj = DateTimeFormatter.ofPattern("dd-MM-yyyy HH:mm:ss");

    String formattedDate = myDateObj.format(myFormatObj);
    System.out.println("After formatting: " + formattedDate);
    

<html>
<body>
<!--StartFragment-->

yyyy-MM-dd | "1988-09-29" | Try it »
-- | -- | --
dd/MM/yyyy | "29/09/1988" | Try it »
dd-MMM-yyyy | "29-Sep-1988" | Try it »
E, MMM dd yyyy | "Thu, Sep 29 1988"

<!--EndFragment-->
</body>
</html>