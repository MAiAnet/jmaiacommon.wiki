namespace: com.maianet.convert;

In this section there are utility classes used to convert or to cast variable values from a type to another one. In many cases, some different software languages offer a set of functions/methods that can help the developer to work fast and well. In Java, there are a lot of methods that permit, for example, to convert a value type in a string, and vice versa, but all these methods are referenced in different places. To convert an int value into a string, it is possible to write: 

`
int value = 5;
String str = Integer.toString(value);

// vice-versa
value = Integer.parseInt(str);
`    
but if you work with a double value, you must write: 

'
double value = 5;
String str = Double.toString(value);

// vice-versa
value = Double.parseDouble(value);
'

With Convert utility methods it is possible to work directly with a single class that wants to help the developer to sempify his life when write code. 