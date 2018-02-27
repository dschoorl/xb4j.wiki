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

The `info.rsdev.xb4j.model.BindingModel` is at the heart of xb4j. You can register your bindings with an instance of this class and ask it for an `info.rsdev.xb4j.model.XmlStreamer` lateron, to marshall and/or unmarshall. There can be multiple binding models, in case you want to bound your models to specific parts of your business domain.

Given the simple Java domain class below:

```java
package com.pany.app

    private String subject;
    private String studentFullName;
    private List<Integer> examResults;

    protected Grades() {
    }

    public Grades(String subject, String studentFullName, List<Integer> examResults) {
        this.subject = subject;
        this.studentFullName = studentFullName;
        this.examResults = new ArrayList<>(examResults);
    }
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
                <xs:element name="Results">
                  <xs:element name="ExamResult" type="xs:positiveInteger" minOccurs="0" maxOccurs="unbounded" />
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
        Root rootElement = new Root(new QName("Subject"), Grades.class);                                         // line A
        Sequence content = rootElement.setChild(new Sequence(false));                                            // line B
        content.add(new SimpleType(new QName("Name"), false), "subject");                                        // line C
        content.add(new SimpleType(new QName("Student"), false), "studentFullname");                             // line D
        Repeater grades = content.add(new Repeater(new QName("Results"), ArrayList.class, true), "examResults"); // line E
        grades.setItem(new SimpleType(new QName("ExamResult"), IntegerConverter.POSITIVE, true));                // line F
        super.registerRoot(rootElement);                                                                         // line G
    }
}
```

Above, a GradesBindingModel is created with the bindings defined in the constructor, to keep the example concise. Some lines end
with a comment, so I can refer to it as I explain what is going on.

On `line A`, a Root binding is created, binding the xml element `<Subject>` to the java class `com.pany.app.Grades`. When the 
unmarshall process reads the Subject-element, an instance of the class Grades is created, i.c. using the no-arg constructor 
(which does not need to be public). When marshalling, an instance of the Grades class is written to xml as a Subject-element.

Both the xml as well as the java domain object are a complex structure starting from a single root. The binding model exposes 
that structure. A `Root` binding can contain a single child element binding, hence the method `setChild()` on line B. 
If you need to add more child elements at the same level (siblings), you can set a `Sequence` binding as it's child as is done on 
`line B`. As you can see, a binding does not need to have an xml nor java counterpart. The Sequence created has a single 
constructor parameter 'false', to indicate that the binding is not optional.

When building a binding structure, the child binding 'set' or 'added' is returned in the method call and can be collected in a 
variable for further processing. On line B, the Sequence created is stored in the variable named `content`. On `line C` a 
`SimpleType` is added as the  sequence's first child. A `SimpleType` represents a textual value, not a structural one. The xml 
element is `<Name>`, it is not an optional element. the string "subject" relates to the field in the java context to read / write 
the value from when marshalling / unmarshalling. It will be accessed using reflection, but other ways are possible.

`Line D` is equivalent to `line C`: it binds the field `studentFullname` of class `Grades` to the xml element `<Student>`.

Likewise, `Line E` binds the field `examResults` of class `Grades` to the xml element `<Results>`, which is a mandatory element. 
But there is more: line E creates a new java context for it's child bindings, the ArrayList. The binding type used on line E is a 
`Repeater`, which can be used for repeating child elements (the schema shows that the child element `<ExamResult>` can occur zero 
or more times in the xml).

TODO: continue explanation 