# Arrays
Arrays are implemented as actual arrays, not linked lists for a variety of reasons, including speed and simplicity. That means that primitive FastCode arrays have a fixed size. Also, keep in mind that array operations usually take longer because they often deal with multitudes of values.

## Declaring an Array Statically
To declare an array statically, one must encapsulate their values in ```[``` and ```]``` while separating them with a ```,```. Statically declared arrays are exactly the same as arrays declared using the built-in ```array``` method - apart from the fact that their values are already set.

For example,
```
my_array = [1,2,3,4,5]
```

## Declaring an Array using the ```array``` method.
The ```array``` method takes in a single argument, ```n```, and returns an array with a size of ```n``` with each item set to the value ```null```.

## Polling Array Length using the ```len``` method.
The ```len``` method takes in an argument, which ought to be an array, and returns it's length.

## Strings and Printing
There are no primitive string types. Instead, when you use the ```"``` character to encapsulate a string, it declares an array of characters instead. When ```print``` is called, there is an internal check type function that checks whether the all items in the array are characters. If so it prints it as a string, with each character followed after another. Otherwise, it would print the collection encapsulated with ```[``` and ```]``` seperated with ```,```.