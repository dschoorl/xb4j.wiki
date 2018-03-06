# Getting started

## Add xb4j to your project
Xb4j is a small, single jar library that you must add to your project to start creating your xb4j binding model. Use the latest
version as your compile time dependency:

info.rsdev.xb4j:xb4j:0.1.0

Snippet of Maven dependencies:
```xml
<dependency>
  <groupId>info.rsdev.xb4j</groupId>
  <artifactId>xb4j</artifactId>
  <version>0.1.0</version>
  <scope>compile</scope>
</dependency>
```

## Create a binding model

The `info.rsdev.xb4j.model.BindingModel` is at the heart of xb4j. You can register your bindings with an instance of this class and ask it for an `info.rsdev.xb4j.model.XmlStreamer` lateron, to marshall and/or unmarshall. There can be multiple binding models, in case you want to restrict your models to specific parts of your business domain. 

Given the simple Java domain class below:

```java
package com.pany.app

public class Grades {

    private String subject;
    private String studentFullname;
    private Collection<Integer> examResults;

    protected Grades() {
    }

    public Grades(String subject, String studentFullname, Collection<Integer> examResults) {
        this.subject = subject;
        this.studentFullname = studentFullname;
        this.examResults = new ArrayList<>(examResults);
    }

    //imagine getters and business logic below
}
```

And given the xml schema below:

```xsd
<xs:schema version="1.0" xmlns:xs="http://www.w3.org/2001/XMLSchema" elementFormDefault="unqualified">
  <xs:element name="Subject">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Name" type="xs:string" />
        <xs:element name="Student" type="xs:string" />
        <xs:element name="Results" minOccurs="0">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="ExamResult" type="xs:positiveInteger" minOccurs="0" maxOccurs="unbounded" />
            </xs:sequence>
          </xs:complexType>
        </xs:element>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

A BindingModel that maps the xml from this schema definition to a Grades instance could be done as follows:

```java
import com.pany.app.Grades;
import ...;

class GradesBindingModel extends BindingModel {
    public GradesBindingModel() {
        Root rootElement = new Root(new QName("Subject"), Grades.class);
        Sequence content = rootElement.setChild(new Sequence(false));
        content.add(new SimpleType(new QName("Name"), false), "subject");
        content.add(new SimpleType(new QName("Student"), false), "studentFullname");
        Repeater grades = content.add(new Repeater(new QName("Results"), ArrayList.class, true), "examResults");
        grades.setItem(new SimpleType(new QName("ExamResult"), IntegerConverter.POSITIVE, true));
        registerRoot(rootElement);
    }
}
```

Above, a `GradesBindingModel` is created with the bindings defined in the constructor, to keep the example concise. I will disect this binding model line-by-line and explain what is going on.

The first line
```java 
Root rootElement = new Root(new QName("Subject"), Grades.class);
```
creates a Root binding, binding the xml element `<Subject>` to the java class `com.pany.app.Grades`. This binding instructs the 
unmarshall process to create an instance of the class `Grades` when the Subject-element is read. I.c. the no-arg constructor is
used (which does not need to be public). The class Grades will be used as java context on child bindings, until such a child binding creates a new java context object.

When marshalling, an instance of the Grades class is written to xml as a Subject-element.

References to xml elements are made with a `javax.xml.namespace.QName`. They can be qualified (with a namespace) or unqualified (without a namespace). It is possible for some binding types that they have no xml element associated with them. An example can be found on the next line:
```java
Sequence content = rootElement.setChild(new Sequence(false));
```

This line creates a Sequence binding as a child of the Root binding. A Sequence is a container that is capable of holding 
multiple child bindings itself. Some binding types can contain only a single child (such as Root), others can contain multiple 
(like Sequence). The Sequence created has a single boolean constructor parameter with the value 'false', to indicate that the 
binding is not optional.

Because we need to add multiple child bindings to the Sequence, the created instance is assigned to the variable named `content`
so we can reference it in the binding model. On the next line we add the first child binding to it:
```java
content.add(new SimpleType(new QName("Name"), false), "subject");
```
The child binding is of type `SimpleType`. This type is capable of writing and reading text to and from the xml. In this case, 
the text value is read from / written to the `<Name>`-element in the xml. The boolean value 'false' in the constructor indicates 
that the Name-element is not optional. The SimpleType is bound to the field `subject` in the class `Grades` (the current java 
context object).

The next line is similar to the previous one:
```java
content.add(new SimpleType(new QName("Student"), false), "studentFullname");
```
Can you see that it binds the field `studentFullname` of class `Grades` to the text value in the mandatory xml element 
`<Student>`?

The line below combines some concepts that I have explained earlier:
```java
Repeater grades = content.add(new Repeater(new QName("Results"), ArrayList.class, true), "examResults");
```
The real new thing on this line is the `Repeater` type. For the rest it is just binding the field `examResults` of class `Grades`
to the optional xml element `Results`. Yes, optional, because of the boolean value 'true' in the Repeater-constructor. 

A Repeater can bind any single xml element in the schema to a java field of type `java.util.Collection`. It is most common 
when the element has it's attribute `maxOccurs` set to a value higher than 1 in the xml schema, but that is not mandatory. During unmarshalling, an `java.util.ArrayList` is created and this becomes the java context object for the child binding.

The `Repeater` instance created, is assigned to the variable `grades`, so we can refer to it on the next line.
```java
grades.setItem(new SimpleType(new QName("ExamResult"), IntegerConverter.POSITIVE, true));
```
This line binds the items in the collection `examResults` of class `Grades` to the text value of the optional xml element 
`<ExamResult>`. Because the java value is of type `java.lang.Integer`, we must instruct the binding to convert the string value 
from the xml to an java Integer. I.c. to a positive integer, because that is how it is defined in the xml schema. There are a 
number of predefined converters for the `SimpleType` binding, covering numbers, dates, booleans etc. New ones are easily created 
by implementing the interface `info.rsdev.xb4j.model.converter.IValueConverter`.

Finally, we must register the Root binding to the binding model itself. Simply creating bindings in the constructor of a binding 
model is not enough. We do this on the next line:
```java
registerRoot(rootElement);
```

We can now use the binding model to unmarshall xml that contains the `Subject` xml tree or to marshall a Grades instance. This will be done in the next paragraphs.

# Unmarshall xml to java

Given the `GradesBindingModel` above, the following code snippet uses it to unmarshall the character stream from an `java.io.Reader`, assuming it contains a valid 'Subject' xml document.
```java
public static Grades unmarshallGrades(Reader reader) {
    GradesBindingModel gradesModel = new GradesBindingModel();
    XmlStreamer streamer = gradesModel.getXmlStreamer(Grades.class, null);
    XMLStreamReader staxReader = XmlStreamFactory.makeReader(reader);
    return (Grades) streamer.toJava(staxReader);
}
``` 
TODO: discuss code line by line below:

# Marshall java to xml

```java
public static void marshallGrades(Writer writer, Grades gradesInstance) {
    GradesBindingModel gradesModel = new GradesBindingModel();
    XmlStreamer streamer = gradesModel.getXmlStreamer(Grades.class, null);
    XMLStreamWriter staxWriter = XmlStreamFactory.makeWriter(writer);
    streamer.toXml(staxWriter, gradesInstance);
}
```

TODO: discuss code line by line below:
