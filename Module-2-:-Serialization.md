## ObjectOutputStream and ObjectInputStream.

This Java File IO tutorial helps you understand and use the object streams classes ObjectInputStream and ObjectOutputStream in the Java File I/O API.

You use object streams to read and write Java objects in binary format. ObjectInputStream and ObjectOutputStream are the main object stream classes provided by the Java File I/O API.

The ObjectOutputStream class implements the ObjectOutput interface that defines a method for writing an object to an output stream:
writeObject(Object): writes an object to the underlying storage or stream. This method throws IOException if an I/O error occurs.
The process of writing an object to an output stream is called [Serialization](https://www.codejava.net/java-se/file-io/why-do-we-need-serialization-in-java).

The ObjectOutput interface extends from the DataOutput interface, which means an ObjectOutputStream inherits all behaviors of writing primitive types and Strings like a DataOutputStream.

Likewise, the ObjectInputStream class implements the ObjectInput interface that defines a method for reading an object from an input stream:
readObject(): reads and returns an object. This method throws ClassNotFoundException if the class of the serialized object cannot be found, and throws IOException if an I/O error occurs.

The process of reconstructing an object from an input stream is called deserialization.

The ObjectInput interface extends from the DataInput interface, which means an ObjectInputStream also has behaviors of reading primitive types and Strings like a DataInputStream.

The following class diagram depicts the API hierarchy of object stream classes and interfaces:

![image](https://user-images.githubusercontent.com/78845422/216958085-abdeb250-4920-40d8-b858-29cd55146fbd.png)

Note that only objects of classes that implement the java.io.Serializable interface can be written to and read from an output/input stream. Serializable is a marker interface, which doesn’t define any methods. Only objects that are marked ‘serializable’ can be used with ObjectOutputStream and ObjectInputStream.

## Object Graphs.

An Object Graph is the set of objects which will be serialized automatically, if the object which contains reference to them is serialized.

In other words, we can say that when we serialize any object and if it contains any other object reference then JVM serializes the object and as well as its object references.

In the below example when we serialize the Student class Object, the Address class object will be automatically seriliazed.

    class Address implements Serializable{
    public String city;
    public String state;
    public String picode;
    public String country;

    public Address(String city, String state, String picode, String country) {
        this.city = city;
        this.state = state;
        this.picode = picode;
        this.country = country;
    }
    }


    //Student class is serializable we will be able to write it to a file
    public class Student implements Serializable{
    public String name;
    // public String dob;
    // public Date dob;
    public Object dob;
    public Address address; 
    // This is used to identify the version of the class. If the version of the class changes, 
    // then the serialVersionUID also changes. 
    // This is used to check if the class is compatible with the serialized object or not.
    public static final long serialVersionUID = 1L;

    public Student(String name, String dob, Address address) {
        this.name = name;
        this.dob = dob;
        // this.dob = new Date(dob);
        // this.dob = new Date(dob);
        this.address = address;
    }

    public static void main(String[] args){
        
    }
    }

## Using writeObject and readObject.

Serializing the object in a file

            // FileOutputStream provide the file output stream to write the object to the file.
            FileOutputStream fileOut = new FileOutputStream("Serialization/src/output1.ser");

            // ObjectOutputStream is used to write the object to the file.
            ObjectOutputStream out = new ObjectOutputStream(fileOut);

            // Write the object to the file.
            out.writeObject(students);
            out.close();
            fileOut.close();

Deserializig the object stored in the file

            // FileInputStream provides the functionality to read the data from a file.
            FileInputStream fileIn = new FileInputStream("Serialization/src/output1.ser");

            // ObjectInputStream is used to read the object from the file.
            ObjectInputStream in = new ObjectInputStream(fileIn);
            ArrayList<Student> students = (ArrayList<Student>) in.readObject();

            // ArrayList students = (ArrayList) object.readObject();
            in.close();
            fileIn.close();



