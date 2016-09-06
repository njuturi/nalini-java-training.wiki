Levenshtein distance is a measure of the similarity between two strings, which we will refer to as the source string (s) and the target string (t). The distance is the number of deletions, insertions, or substitutions required to transform s into t.

### For example,

If s is "test" and t is "test", then Levenshtein Distance(s,t) = 0, because no transformations are needed. The strings are already identical. 

If s is "test" and t is "tent", then Levenshtein Distance(s,t) = 1, because one substitution (change "s" to "n") is sufficient to transform s into t.



[Reference](http://people.cs.pitt.edu/~kirk/cs1501/Pruhs/Fall2006/Assignments/editdistance/Levenshtein%20Distance.htm)

[Java_Implementation](https://github.com/njuturi/nalini-java-training/blob/master/chamber2/src/com/github/njuturi/stringmetrics/LavenshteinDistance.java)