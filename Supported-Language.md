## OWL Axioms

## OWL Class Expressions

In OWL 2, classes and property expressions are used to construct class expressions, sometimes also called descriptions, and, in the description logic literature, complex concepts. Class expressions represent sets of individuals by formally specifying conditions on the individuals' properties; individuals satisfying these conditions are said to be instances of the respective class expressions.

DL-Learner supports the generation of class expressions based by using the following language constructs: 

|   | DL Syntax  | OWL 2 |
|---|---|---|
| conjunction |&#8851;  | [owl:intersectionOf](http://www.w3.org/TR/owl2-syntax/#Intersection_of_Class_Expressions) |
| disjunction | &#8852;  | [owl:unionOf](http://www.w3.org/TR/owl2-syntax/#Union_of_Class_Expressions) |
| negation | &not;   |[owl:complementOf](http://www.w3.org/TR/owl2-syntax/#Complement_of_Class_Expressions) |
| existential restriction  | &exist;  | [owl:someValuesFrom](http://www.w3.org/TR/owl2-syntax/#Existential_Quantification)  |
| universal restriction | &forall;  | [owl:allValuesFrom](http://www.w3.org/TR/owl2-syntax/#Universal_Quantification)  |
| value restriction  | {a}  | [owl:hasValue](http://www.w3.org/TR/owl2-syntax/#Individual_Value_Restriction)  |
|cardinality restriction |&ge;n, &le;n, =n  | [owl:minCardinality](http://www.w3.org/TR/owl2-syntax/#Minimum_Cardinality), [owl:maxCardinality](http://www.w3.org/TR/owl2-syntax/#Maximum_Cardinality), [owl:cardinality](http://www.w3.org/TR/owl2-syntax/#Exact_Cardinality)|

## Supported datatypes: 
Based on the [OWL 2 datatype map](http://www.w3.org/TR/owl2-syntax/#Datatype_Maps) the following datatypes for the representation of real numbers, decimal numbers, and integers are supported:

* owl:real
* owl:rational
* xsd:decimal
* xsd:integer
* xsd:nonNegativeInteger
* xsd:nonPositiveInteger
* xsd:positiveInteger
* xsd:negativeInteger
* xsd:long
* xsd:int
* xsd:short
* xsd:byte
* xsd:unsignedLong
* xsd:unsignedInt
* xsd:unsignedShort
* xsd:unsignedByte

Additionally, a preliminary support for date literals is planned. 