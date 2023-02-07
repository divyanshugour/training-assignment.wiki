## Understanding of various File related classes



## Read/Write Files

**FileWriter:** FileWriter is useful to create a file writing characters into it. 

* This class inherits from the OutputStream class.
* The constructors of this class assume that the default character encoding and the default byte-buffer size are acceptable. To specify these 
  values yourself, construct an OutputStreamWriter on a FileOutputStream. 
* FileWriter is meant for writing streams of characters. For writing streams of raw bytes, consider using a FileOutputStream.
* FileWriter creates the output file if it is not present already.

        // attach a file to FileWriter
        FileWriter fw=new FileWriter("output.txt");
 
        // read character wise from string and write
        // into FileWriter
        for (int i = 0; i < str.length(); i++)
            fw.write(str.charAt(i));
 
        System.out.println("Writing successful");
        //close the file
        fw.close();

**FileReader** is useful to read data in the form of characters from a ‘text’ file. 

* This class inherited from the InputStreamReader Class.
* The constructors of this class assume that the default character encoding and the default byte-buffer size are appropriate. To specify these values yourself, construct an InputStreamReader on a FileInputStream. 
* FileReader is meant for reading streams of characters. For reading streams of raw bytes, consider using a FileInputStream.

        FileReader fr=null;
        try
        {
            fr = new FileReader("text");
        }
        catch (FileNotFoundException fe)
        {
            System.out.println("File not found");
        }
 
        // read from FileReader till the end of file
        while ((ch=fr.read())!=-1)
            System.out.print((char)ch);
 
        // close the file
        fr.close();


## Various IO Stream Classes and their usages.

![image](https://user-images.githubusercontent.com/78845422/217169384-6d676ddd-9d4d-4799-97ab-b6c050181138.png)

**Methods of Java IO OutputStreams**

**flush()** – The flush() method is used for flushing the outputStream This method forces the buffered output bytes to be written out.
 
**close()** – The close() method is used to close the outputStream and to release the system resources affiliated with the stream.
 
**write(int b)** – The write(int b) method is used to write the specified byte to the outputStream.
 
**write(byte [] b)** – The write(byte [] b) method is used to write bytes of length b.length from the specified byte array to the outputStream.

![image](https://user-images.githubusercontent.com/78845422/217169241-ce589136-fdb9-417f-b69c-a84834d29717.png)

**Methods of Java IO InputStreams**

**read()** – The read() method is used to read the next byte of data from the Input Stream. The value byte is passed on a scale of 0 to 255. If no byte is free because the end of the stream has arrived, the value -1 is passed.
 
**mark(int arg)** – The mark(int arg) method is used to mark the current position of the input stream. It sets read to limit, i.e., the maximum number of bytes that can be read before the mark position becomes invalid.
 
**reset()** – The reset() method  is invoked by mark() method. It changes the position of the input stream back to the marked position.
 
**close()** – The close() method is used to close the input stream and releases system resources associated with this stream to Garbage Collector.
 
**read(byte [] arg)** – The read(byte [] arg) method is used to read the number of bytes of arg.length from the input stream to the buffer array arg. The bytes read by read() method are returned as an int. If the length is zero, then no bytes are read, and 0 is returned unless there is an effort to read at least one byte.
 
**skip(long arg)** – The skip(long arg) method is used to skip and discard arg bytes in the input stream.
 
**markSupported()** – The markSupported() method tests if the inputStream supports the mark and reset methods. The markSupported method of Java IO InputStream yields false by default.

## Class Hierarchy of various File IO classes.

![image](https://user-images.githubusercontent.com/78845422/217170805-b141a9f5-373f-4792-86e7-46f06da6df47.png)



