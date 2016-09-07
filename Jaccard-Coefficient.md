# Jaccard Coefficient

It Measures similarity between the two strings.

```java
Example : 
   String s1 = "apple";
   String s2 = "appl";
String s1Array[] ={"ap","pp","pl","le"};
String s2Array[] = {"ap","pp","pl"};

String intersection []  = {"ap","pp","pl"}
String union[] = {"ap","pp","pl","le","ap","pp","pl"}

double j_coefficient = intersection.size()/union.size();

O/P:0.42857142857142855

```

[Java-Implementation](https://github.com/njuturi/nalini-java-training/blob/master/chamber2/src/com/github/njuturi/stringmetrics/JaccardSimilarityCoefficient.java)
