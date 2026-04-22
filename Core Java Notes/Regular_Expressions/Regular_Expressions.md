* If we want to represent a group od Strings according to a particular pattern, then we should go for Regular Expression.

Ex:
1. We can write a Regular Expression to all valid mobile numbers.
2. We can write a Regular Expression to represent all mail IDs.

* The main important application areas of Regular Expressions are
    * To develop validation frameworks.
    * To develop pattern matching applications(ctrl+f in windows and grep in UNIX)
    * To develop translators like assemblers, compilers, interpreters, etc.
    * To develop Digital Circuits.
    * To develop communication protocols like TCP/IP, UDP, etc.
```java
import java.util.regex.*;
class RegularExpressionDemo {
    public static void main(String[] args) {
        int count = 0;
        Pattern p = Pattern.compile("ab");
        Matcher m = p.matcher("abbbabba");
        while (m.find()) {
            count++;
            System.out.println(m.start() + "-" + m.end() + "->" + m.group());
        }
        System.out.println("The no of occurences: " + count);
    }
    /*
    0-2->ab
    4-6->ab
    The no of occurences: 2
    */
}
```
# Pattern
* A pattern is a compiled version of Regular Expression i.e., it is a java equivalent Object of Pattern.
* We can create a pattern Object by using compile() of pattern class.
```java
public static Pattern compile(String regex);
```
```java
Pattern p=Pattern.compile("ab");
```

# Matcher
* We can use Matcher Object to check the given pattern in the target String.
* We can create a Matcher Object by using matcher() of Pattern class.
```java
public Matcher matcher(String target);
```
```java
Matcher m=p.matcher("abbbabbaba");
```
## Methods
```java
boolean find()
```
* It attempts to find next match and returns true if it is available.
```java
int start()
```
* Returns the start index of the match.
```java
int end()
```
* Returns the "end+1" index of the match. 
```java
String group()
```
* It returns the matched Pattern.

Note: Pattern and Matcher classes present in java.util.regex package, and introduced in 1.4 version.

# Character classes
* [abc] - Either 'a' or 'b' or 'c'
* [^abc] - Except 'a' and 'b' and 'c'
* [a-z] - Any lower case alphabet symbol from a to z
* [A-Z] - Any upper case alphabet symbol from A to Z
* [a-zA-Z] Any alphabet symbol
* [0-9]  - Any digit from 0 to 9
* [a-zA-Z0-9] - Any alphanumeric character
* [^a-zA-Z0-9] - Except alphanumeric characters(Any special character)
```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;
class RegularExpressionDemo {
    public static void main(String[] args) {
        String[] x = { "[abc]", "[^abc]", "[a-z]", "[A-Z]", "[a-zA-Z]", "[0-9]", "[a-zA-Z0-9]", "[^a-zA-Z0-9]" };
        for (String x1 : x) {
            System.out.println(x1);
            Pattern p = Pattern.compile(x1);
            Matcher m = p.matcher("a1b7@Z#");
            while (m.find()) {
                System.out.println(m.start() + "---" + m.group());
            }
            System.out.println("-----------");
        }
    }
    /*
    [abc]
    0---a
    2---b
    -----------
    [^abc]
    1---1
    3---7
    4---@
    5---Z
    6---#
    -----------
    [a-z]
    0---a
    2---b
    -----------
    [A-Z]
    5---Z
    -----------
    [a-zA-Z]
    0---a
    2---b
    5---Z
    -----------
    [0-9]
    1---1
    3---7
    -----------
    [a-zA-Z0-9]
    0---a
    1---1
    2---b
    3---7
    5---Z
    -----------
    [^a-zA-Z0-9]
    4---@
    6---#
    -----------
    */
}
```

# Predefined Character classes
* \s - space character
* \d - Any digit from 0 to 9[o-9]
* \w - Any alphanumeric character[a-zA-Z0-9]
* . - Any character including special characters
* \S - any character except space character
* \D - any character except digit
* \W - any character except word character(special character)
```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;
class RegularExpressionDemo {
    public static void main(String[] args) {
        String[] x = {"\\s", "\\d", "\\w", ".", "\\S", "\\D", "\\W"};
        for (String x1 : x) {
            System.out.println(x1);
            Pattern p = Pattern.compile(x1);
            Matcher m = p.matcher("a1b7 @9z");
            while (m.find()) {
                System.out.println(m.start() + "---" + m.group());
            }
            System.out.println("-----------");
        }
    }
    /*
    \s
    4--- 
    -----------
    \d
    1---1
    3---7
    6---9
    -----------
    \w
    0---a
    1---1
    2---b
    3---7
    6---9
    7---z
    -----------
    .
    0---a
    1---1
    2---b
    3---7
    4--- 
    5---@
    6---9
    7---z
    -----------
    \S
    0---a
    1---1
    2---b
    3---7
    5---@
    6---9
    7---z
    -----------
    \D
    0---a
    2---b
    4--- 
    5---@
    7---z
    -----------
    \W
    4--- 
    5---@
    -----------
    */
}
```

# Quantifiers
* We can use Quantifiers to specify number of occurences to match.
* a - Exactly one 'a'
* a+ - At least one 'a'
* a* - Any no of a's including zero number
* a? - At most one 'a'
```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

class RegularExpressionDemo {
    public static void main(String[] args) {
        String[] x = {"a", "a+", "a*", "a?"};
        for (String x1 : x) {
            System.out.println(x1);
            Pattern p = Pattern.compile(x1);
            Matcher m = p.matcher("abaabaaab");
            while (m.find()) {
                System.out.println(m.start() + "---" + m.group());
            }
            System.out.println("-----------");
        }
    }
    /*
    a
    0---a
    2---a
    3---a
    5---a
    6---a
    7---a
    -----------
    a+
    0---a
    2---aa
    5---aaa
    -----------
    a*
    0---a
    1---
    2---aa
    4---
    5---aaa
    8---
    9---
    -----------
    a?
    0---a
    1---
    2---a
    3---a
    4---
    5---a
    6---a
    7---a
    8---
    9---
    -----------
    */
}
```
# Pattern class split()
* We can use pattern class split() to split the target String according to a particular pattern.
```java
import java.util.regex.Pattern;
class RegularExpressionDemo {
    public static void main(String[] args) {
        Pattern p = Pattern.compile("\\s");
        String[] s = p.split("Vasudev Yaswanth Rudra");
        for (String s1 : s) {
            System.out.println(s1);
        }
    }
    /*
    Vasudev
    Yaswanth
    Rudra
    */
}
```
```java
import java.util.regex.Pattern;
class RegularExpressionDemo {
    public static void main(String[] args) {
        Pattern p = Pattern.compile("\\."); // (or)[.]
        String[] s = p.split("www.VYR.com");
        for (String s1 : s) {
            System.out.println(s1);
        }
    }
    /*
    www
    VYR
    com
    */
}
```

# String class split() method
* String class also contains split() to split the target String according to a particular pattern.
```java
class RegularExpressionDemo {
    public static void main(String[] args) {
        String s = "www.VYR.com";
        String[] s1 = s.split("\\.");
        for (String s2 : s1) {
            System.out.println(s2);
        }
    }
    /*
    www
    VYR
    com
    */
}
```
Note: Pattern class split() can take target String as argument whereas String class split() can take pattern as argument.

# StringTokenizer
* It is a specially designed class for Tokenization activity
* StringTokenizer present in java.util package.
```java
import java.util.StringTokenizer;
class RegularExpressionDemo {
    public static void main(String[] args) {
        StringTokenizer st = new StringTokenizer("Vasudev Yaswanth Rudra");
        while (st.hasMoreTokens()) {
            System.out.println(st.nextToken());
        }
    }
    /*
    Vasudev
    Yaswanth
    Rudra
    */
}
```
Note: The default Regular Expression for StringTokenizer is space.

Q1. Write a regular expression to represent all valid 10 digit mobile numbers.

Rules For 10 digit number:
* Every number should contain exactly 10 digits.
* The first digit should be 6 or 7 or 8 or 9.
* [6789][0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9] (or)
* [6-9][0-9]{9}

Rules for 10 or 11 digit number:
* 0?[6-9][0-9]{9}

Rules for 10 or 11 or 12 digit number:
* (0|91)?[6-9][0-9]{9}

Q2. Write a regular expression to represent all valid mail IDs.

Rules for Mail Id:
* [a-zA-Z][a-zA-Z0-9_.]*@[a-zA-Z0-9]+([.][a-zA-Z]+)+
Rules for only gmail IDs:
* [a-zA-Z][a-zA-Z0-9_.]*@gmail[.]com

Q3. Write a Regular Expression to represent all Custom Language Identifiers.

Rules:
* The allowed characters are
    * a-z
    * A-Z
    * 0-9
    * \#
    * $
*  Length of each identifier should be atleast 2.
* The first character should be lowercase alphabet symbol from a to k.
* Second character should be a digit divisible by 3(0,3,6,9).

* [a-k][0369][a-zA-Z0-9#$]*

Q. Write a program to check the given mobile number is valid or not.
```java
import java.util.regex.*;
class RegularExpressionDemo {
    public static void main(String[] args) {
        // Pattern p = Pattern.compile("(0|91)?[6-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9]");
        Pattern p=Pattern.compile("(0|91)?[7-9][0-9]{9}");
        Matcher m = p.matcher(args[0]);
        if (m.find() && m.group().equals(args[0])) {
            System.out.println("valid number");
        } else {
            System.out.println("invalid number");
        }
    }
    /*
    java RegularExpressionDemo 9989123456
    valid number
    java RegularExpressionDemo 09989123456
    valid number
    java RegularExpressionDemo 919989123456
    valid number
    */
}
```

Q. Write a program to check whether the given Mail ID is valid or not.
```java
import java.util.regex.*;
class RegularExpressionDemo {
    public static void main(String[] args) {
        Pattern p = Pattern.compile("[a-zA-Z][a-zA-Z0-9_.]*@[a-zA-Z0-9]+([.][a-zA-Z]+)+");
        Matcher m = p.matcher(args[0]);
        if (m.find() && m.group().equals(args[0])) {
            System.out.println("valid mail id");
        } else {
            System.out.println("invalid mail id");
        }
    }
    /*
    java RegularExpressionDemo Rudra@gmail.com
    valid mail id
    java RegularExpressionDemo VYrudra@qiscet.co.edu
    valid mail id
    */
}
```

Q. Write a program to read all mobile numbers present in the given input File where mobile numbers are mixed with normal text data.
```java
import java.util.regex.*;
import java.io.*;
class RegularExpressionDemo {
    public static void main(String[] args) throws IOException {
        PrintWriter out = new PrintWriter("output.txt");
        BufferedReader br = new BufferedReader(new FileReader("input.txt"));
        Pattern p = Pattern.compile("(0|91)?[7-9][0-9]{9}");
        String line = br.readLine();
        while (line != null) {
            Matcher m = p.matcher(line);
            while (m.find()) {
                out.println(m.group());
            }
            line = br.readLine();
        }
        out.flush();
    }
    /*input.txt
    Yash: 09876543210
    VYR: 917896453120
    Rudra Number
    919177933436

    */
    /*output.txt
    09876543210
    917896453120
    919177933436

   */
}
```

Q. Write a program to extract all mail IDs present in the given input file where mail IDs are mixed with normal text data.
```java
import java.util.regex.*;
import java.io.*;
class RegularExpressionDemo {
    public static void main(String[] args) throws IOException {
        PrintWriter out = new PrintWriter("output.txt");
        BufferedReader br = new BufferedReader(new FileReader("input.txt"));
        Pattern p = Pattern.compile("[a-zA-Z][a-zA-Z0-9_.]*@[a-zA-Z0-9]+([.][a-zA-Z]+)+");
        String line = br.readLine();
        while (line != null) {
            Matcher m = p.matcher(line);
            while (m.find()) {
                out.println(m.group());
            }
            line = br.readLine();
        }
        out.flush();
    }
    /*input.txt
    Yash: 09876543210 Yash@google.com
    VYR: 917896453120 VYRudra@gmail.com
    Rudra Number    Rudra@yahoo.com
    919177933436    yarabati.sai@globallogic.com

    */
    /*output.txt
    Yash@google.com
    VYRudra@gmail.com
    Rudra@yahoo.com
    yarabati.sai@globallogic.com
    
   */
}
```

Q. Write a program to display all .txt file names present in "E:\\Java-FullStack-Notes\\Core Java Notes\\".
```java
import java.io.*;
import java.util.regex.*;
class RegularExpressionDemo {
    public static void main(String[] args) throws IOException {
        int count = 0;
        Pattern p = Pattern.compile("[a-zA-Z0-9-$.]+[.]txt");
        File f = new File("E:\\Java-FullStack-Notes\\Core Java Notes\\");
        String[] s = f.list();
        for (String s1 : s) {
            Matcher m = p.matcher(s1);
            if (m.find() && m.group().equals(s1)) {
                count++;
                System.out.println(s1);
            }
        }
        System.out.println(count);
    }
    /*   
    input.txt
    output.txt
    2
    */
}
```