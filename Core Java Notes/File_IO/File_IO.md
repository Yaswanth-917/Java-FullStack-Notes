# File I/O
1. File
2. FileWriter
3. FileReader
4. BufferedWriter
5. BufferedReader
6. PrintWriter
# File
```java
File f=new File("abc.txt"); 
```
* This line won't create any physical file.
* First it will check, is there any physical file named with "abc.txt" is available or not.
* If it is available, then f simply refers that file.
* If it is not available then we are just creating java File Object to represent name "abc.txt".
```java
import java.io.File;
import java.io.IOException;
class Main{
    public static void main(String[] args) throws IOException{
        File f = new File("abc.txt");
        System.out.println(f.exists());
        f.createNewFile();
        System.out.println(f.exists());
    }
    /*First Run
    false
    true
    */
    /*Second Run
    true
    true
    */
}
```
* We can use java File Object to represent Directory also.
```java
import java.io.File;
import java.io.IOException;
class Main{
    public static void main(String[] args) throws IOException{
        File f = new File("VYR");
        System.out.println(f.exists());
        f.mkdir();
        System.out.println(f.exists());
    }
    /*
    false
    true
    */
}
```
* In UNIX, every thing is treated as a File.
* Java File I/O concept is implemented based on UNIX operating system.
* Hence, java File Object can be used to represent both files and directories.
## File Class Constructors
```java
File f = new File(String name);
```
* Creates a java File Object to represent name of the File or Directory in Current Working Directory.
```java
File f = new File(String subdirname,String name);
```
* Creates a java File Object to represent name of the File or Directory present in specified sub-directory.
```java
File f = new File(File subdir,String name);
```

Q. Write code to create a File named with demo.txt in current working directory.
```java
import java.io.File;
import java.io.IOException;
class FileDemo {
    public static void main(String[] args) throws IOException {
        File f = new File("demo.txt");
        f.createNewFile();
    }
    /*
    cwd
     |-demo.txt
    */
}
```
Q. Write code to create a Directory named with "Rudra" in current working directory and create a File named with demo.txt in that directory.
```java
import java.io.File;
import java.io.IOException;
class FileDemo {
    public static void main(String[] args) throws IOException {
        File f = new File("Rudra");
        f.mkdir();
        File f1 = new File(f, "demo.txt");
        f1.createNewFile();
    }
    /*
    cwd
     |-Rudra
         |-demo.txt
    */
}
```
Q. Write code to create a File named with demo.txt present in E:\Rudra Folder.
```java
import java.io.*;
class FileDemo {
    public static void main(String[] args) throws IOException {
        File f = new File("E:\\Rudra");
        f.mkdir();
        File f1 = new File(f, "demo.txt");
        f1.createNewFile();
    }
    /*
    E:
     |-Rudra
         |-demo.txt
    */
}
```
* Assume that E:\Rudra is already available in our system.
## Methods
```java
boolean exists();
```
* Returns true if the physical File or Directory available.
```java
boolean createNewFile();
```
* This method 1st checks whether the physical File is already available or not.
* If it is already available, then this method simply returns false without creating any physical File.
* If this File is not already available, then it will create a new File and returns true.
```java
boolean mkdir();
```
* This method 1st checks whether the Directory is already available or not.
* If it is already available, then this method simply returns false without creating any directory.
* If this Directory is not already available, then it will create a new directory and returns true.
```java
boolean isFile();
```
* Returns true if the File Object represents a physical File.
```java
boolean isDirectory();
```
* Returns true if the File Object represents a Directory.
```java
String[] list();
```
* It returns the names of all Files and subdirectories present in the specified Directory.
```java
long length();
```
* Returns the number of characters present in the File.
```java
boolean delete()
```
* To delete a File or Directory

Q. Write a program to display the names of all Files and Directories present in "E:\Java-FullStack-Notes\Core Java Notes".
```java
import java.io.File;
import java.io.IOException;
class FileDemo {
    public static void main(String[] args) throws IOException {
        int count = 0;
        File f = new File("E:\\Java-FullStack-Notes\\Core Java Notes");
        String[] s = f.list();
        for (String s1 : s) {
            count++;
            System.out.println(s1);
        }
        System.out.println("total number : " + count);
    }
    /*
    abc.properties
    abc.txt
    Collections
    Concurrent_Collections
    Declarations_And_Access_Modifiers
    Exception Handling
    File_IO
    Flow_Control
    Inner_class
    Interface_And_Abstract_Class_Loopholes
    java.lang_package
    Language_Fundamentals
    Main.java
    MultiThreading
    MultiThreading_Enhancements
    OOPS
    Operators_And_Assignments
    Progress.md
    total number : 18
    */
}
```
Q. Write a program to display only File names
```java
import java.io.File;
import java.io.IOException;
class FileDemo {
    public static void main(String[] args) throws IOException {
        int count = 0;
        File f = new File("E:\\Java-FullStack-Notes\\Core Java Notes");
        String[] s = f.list();
        for (String s1 : s) {
            File f1 = new File(f, s1);
            if (f1.isFile()) {
                count++;
                System.out.println(s1);
            }
        }
        System.out.println("total number : " + count);
    }
    /* If s1 is used instead of f1 in if block
    error: cannot find symbol
            if (s1.isFile()) {
                  ^
  symbol:   method isFile()
  location: variable s1 of type String
    */
    /* If the code has no issues
    abc.properties
    abc.txt
    Main.java
    Progress.md
    total number : 4
    */
}
```
Q. Write a program to display only Directory names.
```java
import java.io.File;
import java.io.IOException;
class FileDemo {
    public static void main(String[] args) throws IOException {
        int count = 0;
        File f = new File("E:\\Java-FullStack-Notes\\Core Java Notes");
        String[] s = f.list();
        for (String s1 : s) {
            File f1 = new File(f, s1);
            if (f1.isDirectory()) {
                count++;
                System.out.println(s1);
            }
        }
        System.out.println("total number : " + count);
    }
    /*
    Exception Handling
    File_IO
    Flow_Control
    Inner_class
    Interface_And_Abstract_Class_Loopholes
    java.lang_package
    Language_Fundamentals
    MultiThreading
    MultiThreading_Enhancements
    OOPS
    Operators_And_Assignments
    total number : 14
    */
}
```
# FileWriter
* We can use FileWriter to write character data to the File.
## Constructors
```java
FileWriter fw = new FileWriter(String filename);
FileWriter fw = new FileWriter(File f);
```
* The above 2 FileWriter meant for Overriding of existing data.
* Instead of Overriding, if we want append operation, then we have to create FileWriter by using the following Constructors.
```java
FileWriter fw = new FileWriter(String name,boolean append);
FileWriter fw = new FileWriter(File f,boolean append);
```
* If the specified File is not already available then all the above constructors will create that File.
## Methods
```java
write(int ch);
```
* To write a single character to the File.
```java
write(char[] ch);
```
* To write an array of characters to the File.
```java
write(String s);
```
* To write a String to the File.
```java
flush();
```
* To give the guarantee the total data include last character also written to the File.
```java
close();
```
* To close the stream

```java
import java.io.FileWriter;
import java.io.IOException;
class FileWriterDemo {
    public static void main(String[] args) throws IOException {
        FileWriter fw = new FileWriter("demo.txt");
        fw.write(89);// adding a single character
        fw.write("aswanth\nVYR");
        fw.write("\n");
        char[] ch = { 'a', 'b', 'c' };
        fw.write(ch);
        fw.write("\n");
        fw.flush();
        fw.close();
    }
    /*demo.txt
    Yaswanth
    VYR
    abc
    
    */
}
```
* In the above program, FileWriter can perform Overriding of existing data.
* Instead of Overriding, if we want append operation then we have to create FileWriter Object as follows.
```java
FileWriter fw = new FileWriter("demo.txt", true);
```
Note: The main problem with FileWriter is we have to insert line separator "\n" manually which is varied from system to system. it is difficulty to the programmer. We can solve this problem by using BufferedWriter and PrintWriter Classes.
# FileReader
* We can use FileReader to read character data from the File.
## Constructors
```java
FileReader fr = new FileReader(String name);
FileReader fr = new FileReader (File f); 
```
## Methods
```java
int read()
```
* It attempts to read next character from the File and returns it's unicode value.
* If the next character not available then this method returns -1.
* As this method returns unicode value(int value), at the time of printing we have to perform typecasting.
```java
import java.io.FileReader;
class Main{
    public static void main(String[] args) throws Exception {
        FileReader f = new FileReader("demo.txt");
        int i = f.read();
        while (i!=-1) {
            System.out.print((char)i);
            i = f.read();
        }
    }
    //Hi i am yaswanth Rudra Vasudev
}
```

```java
int read(char[] ch); 
```
* It attempts to read enough characters from the File into char[] array and returns number of characters copied from the File.
```java
import java.io.File;
import java.io.FileReader;
class Main{
    public static void main(String[] args) throws Exception {
        File f = new File("demo.txt");
        char[] ch = new char[(int)f.length()];
        FileReader fr = new FileReader(f);
        fr.read(ch);
        for (char c : ch) {
            System.out.print(c);
        }
    }
    //Hi i am yaswanth Rudra Vasudev
}
```

```java
void close()
```
Note: By using FileReader we can read data character by character which is not convenient to the programmer.
## Usage of FileWriter and FileReader is Not Recommended Because
* While writing data by FileWriter, we have to insert line separator(\n) manually which is varied from system to system which is difficult to programmer.
* By using FileReader we can read data character by character, which is not convenient to the programmer.
* To overcome these problems, we should go for BufferedWriter and BufferedReader.

# BufferedWriter
* We can use BufferedWriter to write character data to the File.
## Constructors
```java
BufferedWriter bw=new BufferedWriter(writer w);
BufferedWriter bw=new BufferedWriter(writer w,int buffersize);
```
* BufferedWriter can not communicate directly with the File.
* It can communicate via some Writer Object.

Q.Which of the following declarations are valid?
```java
BufferedWriter bw=new BufferedWriter("demo.txt"); //invalid
BufferedWriter bw=new BufferedWriter (new File("demo.txt")); //invalid
BufferedWriter bw=new BufferedWriter (new FileWriter("demo.txt")); //valid
BufferedWriter bw=new BufferedWriter(new BufferedWriter(new FileWriter("demo.txt")));   //valid- It is two-level buffering which has chance of performace improvement
```
## Methods
```java
write(int ch);
```
```java
write(char[] ch);
```
```java
write(String s);
```
```java
flush();
```
```java
close();
```
```java
newLine(); 
```
* To insert a Line Separator.

Q. When compared with FileWriter which of the following capability(facility) is available as method in BufferedWriter?
1. Writing data to the File.
2. Closing the writer.
3. Flush the writer.
4. Inserting new line character.    //valid
```java
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;
class BufferedWriterDemo {
    public static void main(String[] args) throws IOException {
        FileWriter fw = new FileWriter("demo.txt");
        BufferedWriter bw = new BufferedWriter(fw);
        bw.write(100);
        bw.newLine();
        char[] ch = { 'a', 'b', 'c', 'd' };
        bw.write(ch);
        bw.newLine();
        bw.write("Rudra");
        bw.newLine();
        bw.write("VYR");
        bw.flush();
        bw.close();
    }
    /*demo.txt
    d
    abcd
    Rudra
    VYR
    */
}
```
Note: Whenever we are closing BufferedWriter automatically internal FileWriter will be closed and we are not required to close explicitly.
# BufferedReader
* We can use BufferedReader to read character data from the File.
* The main advantage of BufferedReader when compared with FileReader is we can read data line by line in addition character by character.
## Constructors
```java
BufferedReader br=new BufferedReader(Reader r);
BufferedReader br=new BufferedReader(Reader r,int buffersize);
```
Note: BufferedReader can not communicate with the File and it can communicate via some Reader Object.
## Methods
```java
int read();
```
```java
int read(char[] ch);
```
```java
String readLine(); 
```
* It attempts to read nextLine from the File and returns it.
* If the next line not available then this method returns null.
```java
void close();
```
```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
class BufferedReaderDemo {
    public static void main(String[] args) throws IOException {
        FileReader fr = new FileReader("demo.txt");
        BufferedReader br = new BufferedReader(fr);
        String line = br.readLine();
        while (line != null) {
            System.out.println(line);
            line = br.readLine();
        }
        br.close();
    }
    /*
    d
    abcd
    Rudra
    VYR
    */
}
```
Note: Whenever we are closing BufferedReader automatically underlying FileReader will be closed and we are not required to close explicitly.
* The most enhanced reader to read character data from the File is BufferedReader.
# PrintWriter
* It is the most enhanced writer to write character data to the File.
* The main advantage of PrintWriter over FileWriter and BufferedWriter is we can write any type of primitive data directly to the File.
## Constructors
```java
PrintWriter pw=new PrintWriter(String filename);
PrintWriter pw=new PrintWriter(File f);
PrintWriter pw=new PrintWriter(Writer w);
```
Note: PrintWriter can communicate directly with the File and can communicate via some writer Object also.
## Methods
```java
write(int ch);
```
```java
write (char[] ch);
```
```java
write(String s);
```
```java
flush();
```
```java
close();
```
```java
print(char ch);
```
```java
print (int i);
```
```java
print (double d);
```
```java
print (boolean b);
```
```java
print (String s);
```
```java
println(char ch);
```
```java
println (int i);
```
```java
println(double d);
```
```java
println(boolean b);
```
```java
println(String s);
```
```java
import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;
class PrintWriterDemo {
    public static void main(String[] args) throws IOException {
        FileWriter fw = new FileWriter("demo.txt");
        PrintWriter out = new PrintWriter(fw);
        out.write(100);
        out.println(100);
        out.println(true);
        out.println('c');
        out.println("Rudra");
        out.flush();
        out.close();
    }
    /*demo.txt
    d100
    true
    c
    Rudra
    
    */
}
```
Q. What is the difference between write(100) and print(100)?
* In the case of write(100) the corresponding character "d" will be added to the File but in the case of print(100) int "100" value will be added directly to the File.

Note:
* The most enhanced Reader to read character data from the File is BufferedReader.
* The most enhanced Writer to write character data to the File is PrintWriter.
* In general we can use Readers & Writers to handle character data(text data), whereas we can use Streams to handle Binary data(images, pdf, videos, audios, etc).
* We can use OutputStream to write Binary data to the file, InputStream to read Binary data from the file.
![alt text](image.png)

Q. Write a program to merge data from 2 files into third File.
![alt text](image-1.png)
```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
import java.io.PrintWriter;
class FileWriterDemo1 {
    public static void main(String[] args) throws IOException {
        PrintWriter pw = new PrintWriter("File3.txt");
        BufferedReader br = new BufferedReader(new FileReader("file1.txt"));
        String line = br.readLine();
        while (line != null) {
            pw.println(line);
            line = br.readLine();
        }
        br = new BufferedReader(new FileReader("file2.txt")); // reuse
        line = br.readLine();
        while (line != null) {
            pw.println(line);
            line = br.readLine();
        }
        pw.flush();
        br.close();
        pw.close();
    }
    /*File3.txt
    aaa
    bbb
    ccc
    222
    333
    444
    555
    */
}
```

Q. Write a program to perform file merge operation where merging should be performed line by line alternatively.
![alt text](image-2.png)
```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
import java.io.PrintWriter;
class FileWriterDemo1 {
    public static void main(String[] args) throws IOException {
        PrintWriter pw = new PrintWriter("File3.txt");
        BufferedReader br1 = new BufferedReader(new FileReader("File1.txt"));
        BufferedReader br2 = new BufferedReader(new FileReader("File2.txt"));
        String line1 = br1.readLine();
        String line2 = br2.readLine();
        while (line1 != null || line2 != null) {
            if (line1 != null) {
                pw.println(line1);
                line1 = br1.readLine();
            }
            if (line2 != null) {
                pw.println(line2);
                line2 = br2.readLine();
            }
        }
        pw.flush();
        br1.close();
        br2.close();
        pw.close();
    }
    /*File3.txt
    aaa
    666
    bbb
    777
    ccc
    888

    */
}
```
Q. Write a Program to perform File extraction operation.
![alt text](image-3.png)
```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
import java.io.PrintWriter;
class FileWriterDemo1 {
    public static void main(String[] args) throws IOException {
        BufferedReader br1 = new BufferedReader(new FileReader("input.txt"));
        PrintWriter pw = new PrintWriter("output.txt");
        String line = br1.readLine();
        while (line != null) {
            boolean available = false;
            BufferedReader br2 = new BufferedReader(new FileReader("delete.txt"));
            String target = br2.readLine();
            while (target != null) {
                if (line.equals(target)) {
                    available = true;
                    break;
                }
                target = br2.readLine();
            }
            if (available == false) {
                pw.println(line);
            }
            line = br1.readLine();
        }
        pw.flush();
        pw.close();
        br1.close();
    }
    /*
    111
    222
    555
    
    */
}
```
Q. Write a program to delete duplicate numbers from the File.
![alt text](image-4.png)
```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
import java.io.PrintWriter;
class FileWriterDemo1 {
    public static void main(String[] args) throws IOException {
        BufferedReader br1 = new BufferedReader(new FileReader("input.txt"));
        PrintWriter out = new PrintWriter("output.txt");
        String target = br1.readLine();
        while (target != null) {
            boolean available = false;
            BufferedReader br2 = new BufferedReader(new FileReader("output.txt"));
            String line = br2.readLine();
            while (line != null) {
                if (target.equals(line)) {
                    available = true;
                    break;
                }
                line = br2.readLine();
            }
            if (available == false) {
                out.println(target);
                out.flush();
            }
            target = br1.readLine();
        }
        out.close();
        br1.close();
    }
    /*
    555
    666
    777
    444
    333
    999
    
    */
}
```