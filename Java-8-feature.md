# Lamda
Lamda expression is short form of implementation of functional interface.

# intermediate Operation
If any method is returning Stream then it is Intermediate Operation.

# filter()
filter() is intermediate method that take Predicate functional interface as input in lambda form and Returns a stream that contains element which stisfy the predicate condition.
eg:  
  
list. Stream().filter(item-> item%2==0).forEach(s->System.out.print(s));

# map()
Map is intermediate function it takes "Function" (The function is a functional interface and has a method apply(). This method takes a value and returns another value.) as input and returns a another steam modified data.


# distinct() 
distinct() is intermediate method that returns a stream consisting of the distinct elements.

# sorted()
sorted is intermediate method that returns the sorted stream(natural sorting order) . if element is not comparable then java.lang.ClassCastException will be thrown.

Stream vegStream = Stream. Of("tomoto", "Green Chilli", "Pototo", "Beet root");  

Stream sortedStream = vegStream.Sorted();  

sortedStream.forEach(name -> System.out.println(name));  

# peek()
peek is intermediate method that returns a stream and perform addition operation on returned stream.

# limit() 
Returns a stream with the limited size given.

# Skip()
This method skips the given n elements and returns a Stream. 
