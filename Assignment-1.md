Write a simple program that takes as input a CSV file of some object and prints that object out to standard out in json. 

A simple example may be this CSV input of box dimensions

`12,37`

`21,43`

and outputs

`{x: 12, y: 37}`

`{x: 21, y: 43}`

You should be able to boot this program with a single argument like so:

`java -jar <myJarName>.jar <someFile>`


Some general guidelines: 
* you should have some POJO class that is the object you're formatting
* you should have some reader/writer class that can read a CSV and write in Json - or 2 classes.
* you can use json libraries, but that's a little bit more advanced than this assignment requires

Extra bonus points:
* you handle all possible exceptions appropriately
* you have javadocs about the contracts of your functions
* you have test cases