Interfaces!

Now that you can read a CSV and write Json, let's kick it up a notch with Interfaces. 

Refactor your code a little bit to accommodate
* reading CSVs
* writing CSVs files
* writing json files

Implement this interface, replacing the Foo class with your own from the previous assignment.
```
public interface FooReaderWriter {
     public void writeCSV(List<Foo> foos);
     public void appendCSV(Foo foo);
     public List<Foo> readCSV(String filename);
     public void writeJSONFile(String filename);
}
```

The CLI boot args should now looks something like

```
java -jar <myJarName>.jar 2 <input format json/csv> <intput file> <output format json/csv/stdout> <output file>
```
where if you give 
```
java -jar <myJarName>.jar 1 <intput file>
```
you execute the first assigment ("1 foo.csv" is equvalent to "2 csv foo.csv json stdout")

Guidelines
* This assignment builds on the first, so you should still have the functionality of the first
* Make sure whatever is doing the work (maybe the Main class) has some sort of helper function to get like this function below so that you **only** use the interface methods.


```
// return type is the interface
FooReaderWriter getReaderWriter(){    
      return new FooReaderWriterImpl();  //what your actually returning is a real class
}
```

Extra bonus points
* test cases - always there is bonus points for test cases.
* cli options like -if for input format and -of for output format instead of relying on the index
* This will be tough, but if you can actually implement the interface WorkshopReaderWriter<T> you get a billion bonus points.