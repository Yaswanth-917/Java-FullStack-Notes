# Introduction
* The process of designing web applications in such a way that which provides support for various languages and various countries and various currencies automatically without performing any change in the application, is called internationalization(I18N).
* If the request is coming from India then the response should be in India people understandable forms.
* If the request is coming from US then the response should be in US people understandable form.
* We can implement internationalization by using 3 classes.
    1. Locale
    2. NumberFormat
    3. DateFormat

# Locale
* A Locale Object represents a geographic location(Country) or language or both.
* For example, we can create a Locale Object to represent India.
* We can create a Locale Object to represent English language.
* Locale class present in java.util package.
* It is a final class and direct child class of Object.
* It implements Serializable and Cloneable interfaces.
## Constructors
```java
Locale l=new Locale(String language);
```
```java
Locale l=new Locale(String language,String country);
```
```java
Locale l = new Locale("Pa","IN");
```
* Locale class already define some constants to represent some standard Locales.
* We can use these constants directly.
```java
Locale.US
Locale.UK
Locale.ITALY
Locale.ENGLISH
```
## Important Methods Of Locale class
* public static Locale getDefault()
* public static void setDefault(Locale l)
* public String getLanguage()
* public String getDisplayLanguage(Locale l)
* public String getCountry()
* public String getDisplayCountry(Locale l)
* public static String[] getISOLanguages()
* public static String[] getISOCountries()
* public static Locale[] getAvailableLocales()

```java
import java.util.Locale;
class Main {
    public static void main(String args[]) {
        Locale l1 = Locale.getDefault();
        System.out.println(l1.getCountry()+"....."+l1.getLanguage());
        System.out.println(l1.getDisplayCountry()+"....."+l1.getDisplayLanguage());
        Locale l2 = new Locale("pa", "IN");
        Locale.setDefault(l2);
        System.out.println(Locale.getDefault().getDisplayLanguage(Locale.ENGLISH));
        String[] s3 = Locale.getISOLanguages();
        for (String s4 : s3) {
            System.out.print("ISO language is :");
            System.out.println(s4);
        }
        String[] s4 = Locale.getISOCountries();
        for (String s5 : s4) {
            System.out.print("ISO Country is:");
            System.out.println(s5);
        }
        Locale[] s = Locale.getAvailableLocales();
        for (Locale s1 : s) {
            System.out.print("Available locales is:");
            System.out.println(s1.getDisplayCountry(Locale.ENGLISH)+"......"+s1.getDisplayLanguage(Locale.ENGLISH));
        }
    }
    /*
    IN.....en
    India.....English
    Punjabi
    ISO language is :aa
    ISO language is :ab
    ISO language is :ae
    ISO language is :af
    ISO language is :ak
    ...
    ISO language is :yo
    ISO language is :za
    ISO language is :zh
    ISO language is :zu
    ISO Country is:AD
    ISO Country is:AE
    ISO Country is:AF
    ISO Country is:AG
    ISO Country is:AI
    ...
    ISO Country is:YT
    ISO Country is:ZA
    ISO Country is:ZM
    ISO Country is:ZW
    Available locales is:Belarus......Belarusian
    Available locales is:Switzerland......Portuguese
    Available locales is:Brazil......Portuguese
    Available locales is:Iceland......Icelandic
    ...
    Available locales is:Uruguay......Spanish
    Available locales is:India......Gujarati
    Available locales is:......Bafia
    */
}
```

# NumberFormat
* Various locations follow various styles to represent a java number.
```java
double d = 123456.789;
double d = 1,23,456.789;    //India
double d = 123,456.789; //US
double d = 123.456,789;  //Italy
```
* We can use NumberFormat class to represent a java number according to a particular Locale.
* NumberFormat class present in java.text package and it is an abstract class.
```java
NumberFormat nf = new NumberFormat();   //error: cannot find symbol
```
## Getting NumberFormat Object For The Default Locale
* NumberFormat defines the following methods for this purpose.
```java
public static NumberFormat getInstance();
```
```java
public static NumberFormat getCurrencyInstance();
```
```java
public static NumberFormat getPercentInstance();
```
```java
public static NumberFormat getNumberInstance();
```
## Getting NumberFormat Object For Specific Locale
* The above methods are same but we have to pass the corresponding Locale Object as argument.
```java
public static NumberFormat getInstance(Locale l);
```
```java
public static NumberFormat getCurrencyInstance(Locale l);
```
```java
public static NumberFormat getPercentInstance(Locale l);
```
```java
public static NumberFormat getNumberInstance(Locale l);
```
* Once we got NumberFormat Object we can call format() and parse() on that Object.
```java
public String format(long l);
public String format(double d);
```
* To convert java number form to locale specific String.
```java
public Number parse(String source)throws ParseException
```
* To convert from Locale specific String form to java number form.
![alt text](image.png)

Q. Write a program to display a java number form into Italy specific form.
```java
import java.text.NumberFormat;
import java.util.Locale;
class NumberFormatDemo {
    public static void main(String args[]) {
        double d = 123456.789;
        NumberFormat nf = NumberFormat.getInstance(Locale.ITALY);
        System.out.println("ITALY form is :" + nf.format(d));
    }
    //ITALY form is :123.456,789
}
```

Q. Write a program to display a java number in INDIA, UK, US and ITALY currency formats.
```java
import java.util.*;
import java.text.*;

class NumberFormatDemo {
    public static void main(String args[]) {
        double d = 123456.789;
        Locale INDIA = Locale.of("pa", "IN");
        //The constructor Locale(String, String) is deprecated since version 19
        NumberFormat nf = NumberFormat.getCurrencyInstance(INDIA);
        System.out.println("INDIA notation is :" + nf.format(d));
        NumberFormat nf1 = NumberFormat.getCurrencyInstance(Locale.UK);
        System.out.println("UK notation is :" + nf1.format(d));
        NumberFormat nf2 = NumberFormat.getCurrencyInstance(Locale.US);
        System.out.println("US notation is :" + nf2.format(d));
        NumberFormat nf3 = NumberFormat.getCurrencyInstance(Locale.ITALY);
        System.out.println("ITALY notation is :" + nf3.format(d));
    }
    /*
    INDIA notation is :₹123,456.79
    UK notation is :£123,456.79
    US notation is :$123,456.79
    ITALY notation is :123.456,79 €
    */
}
```
## Setting Maximum & Minimum Fraction and Integer Digits
* NumberFormat class defines the following methods for this purpose
```java
public void setMaximumFractionDigits(int n);
```
```java
public void setMinimumFractionDigits(int n);
```
```java
public void setMaximumIntegerDigits(int n);
```
```java
public void setMinimumIntegerDigits(int n);
```

```java
import java.text.NumberFormat;
public class NumberFormatExample {
    public static void main(String[] args) {
        NumberFormat nf = NumberFormat.getInstance();
        nf.setMaximumFractionDigits(3);
        System.out.println(nf.format(123.4));       //123.4
        System.out.println(nf.format(123.4567));    //123.457
        nf.setMinimumFractionDigits(3);
        System.out.println(nf.format(123.4));       //123.400
        System.out.println(nf.format(123.4567));    //123.457
        nf.setMaximumIntegerDigits(3);
        System.out.println(nf.format(1.234));       //1.234
        System.out.println(nf.format(123456.789));  //456.789
        nf.setMinimumIntegerDigits(3);
        System.out.println(nf.format(1.234));       //001.234
        System.out.println(nf.format(123456.789));  //456.789
    }
}
```

# DateFormat
* Various locations follow various styles to represent Date.
    * INDIA: DD-MM-YYYY
    * US: MM-DD-YYYY
* We can use DateFormat to format java Date according to a particular Locale.
* DateFormat present in java.text package and it is an abstract class.
```java
DateFormat df = new DateFormat();   //invalid
```
## Getting DateFormat Object for Default Locale
```java
public static DateFormat getInstance();
```
```java
public static DateFormat getDateInstance();
```
```java
public static DateFormat getDateInstance(int style);
```
### int style
* DateFormat.FULL --> [0] --> Saturday, 18 April 2026
* DateFormat.LONG --> [1] --> 18 April 2026
* Date Format.MEDIMUM --> [2] --> 18 Apr 2026
* DateFormat.SHORT --> [3] --> 18/04/26

* The default style is MEDIMUM.

## Getting DateFormat Object For Specific Locale
```java
public static DateFormat getDateInstance(int style, Locale l);
```
* Once we got DateFormat Object, we can call the following methods on that Object.
```java
public String format(Date date);
```
* To convert the java date form to locale specific String form.
```java
public Date parse(String source)throws ParseException
```
* To convert Locale specific String form to java Date form.
![alt text](image-1.png)

Q. Write a program to display current system date in all possible styles of US form.
```java
import java.text.DateFormat;
import java.util.*;
class Main {
    public static void main(String[] args) {
        System.out.println("Full Form is: "+DateFormat.getDateInstance(0, Locale.US).format(new Date()));
        System.out.println("Long Form is: "+DateFormat.getDateInstance(1, Locale.US).format(new Date()));
        System.out.println("Medium Form is: "+DateFormat.getDateInstance(2, Locale.US).format(new Date()));
        System.out.println("Short Form is: "+DateFormat.getDateInstance(3, Locale.US).format(new Date()));
    }
    /*
    Full Form is: Saturday, April 18, 2026
    Long Form is: April 18, 2026
    Medium Form is: Apr 18, 2026
    Short Form is: 4/18/26
    */
}
```
Q. Write a program to display current system date in UK, US and Italy styles.
```java
import java.text.DateFormat;
import java.util.*;

class Main {
    public static void main(String[] args) {
        DateFormat UK = DateFormat.getDateInstance(0, Locale.UK);
        DateFormat US = DateFormat.getDateInstance(0, Locale.US);
        DateFormat ITALY = DateFormat.getDateInstance(0, Locale.ITALY);
        System.out.println("UK style is: " + UK.format(new Date()));
        System.out.println("US style is: " + US.format(new Date()));
        System.out.println("ITALY style is: " + ITALY.format(new Date()));
    }
    /*
    UK style is: Saturday, 18 April 2026
    US style is: Saturday, April 18, 2026
    ITALY style is: sabato 18 aprile 2026
    */
}
```

## Getting DateFormat Object To Get Both Date And Time
* DateFormat class defines the following methods for this purpose.
```java
public static DateFormat getDate TimeInstance();
```
```java
public static DateFormat getDate TimeInstance(int dateStyle, int timeStyle);
```
```java
public static DateFormat getDateTimeInstance(int dateStyle, int timeStyle,Locale l);
```
* The allowed styles for the time are 0 to 3 only.
```java
import java.text.DateFormat;
import java.util.*;

class Main {
    public static void main(String[] args) {
        DateFormat US = DateFormat.getDateTimeInstance(0, 0, Locale.US);
        System.out.println("US style is: " + US.format(new Date()));
    }
    /*
    US style is: Saturday, April 18, 2026, 7:29:24 PM India Standard Time
    */
}
```