##### Java is so great, Inheritance
Interface/superclass types will only call functions declared in those interfaces/superclasses \
Interface is inherited\
Call `super()` or `super.funct()` for superclass functions\
##### Syntax
`public class A extends B implements C, D, E {}`\
`String [] args`
##### Variables/Memory
All objects exist on the heap, stack either has primitive values or object references\
Every variable is pass by value, either as a primitive or reference to object (never by reference)\
== checks equality of references, .equals() checks equality of objects(check `instanceof` and if parameter is null)\
Instance variables default to 0, false, or null (local won't default)\
Static methods can't use nonstatic methods/variables\
##### Generics
<T extends Superclass> will allow ArrayList<Superclass> to accept Array lists with subclass (or ArrayList<? extends Superclass>\
##### Useful Java Features
Collections.sort(Collection<T>) will sort with compareTo() function implemented (T must implement Comparable)\
