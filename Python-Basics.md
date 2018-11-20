##### Data Structures
The collections can be constructed as collection(cc) to transform one collection into another\
###### List
`l = []` empty list\
`l = l[a:b:c]` a is start index (inclusive), b is end (exclusive), c is indices to skip for each iteration\
\
`l.sort()` to sort list\
`append()` adds element\
`extends()` add list\
`insert(index, element)` insert element at index\
`count(element)` return count of element\
`pop(index)` removes element at that index\
`remove(element)` remove element\
`index(element)` returns smallest index of element\
`reverse()` reverse list\
`copy()` return copy\
`clear()` reset\
###### Dictionary
Dictionary is unordered key, value (O(1) query, O(n) store worst case)\
`l = {}` empty dictionary (use `{'blah':'foo'}, 1: 2`) \
`for key, value in dict.items()` iterate through dict, can just use 'keys' without items if no 'value' is needed\
###### Set
Sets are unique, unordered values only (O(1) query)\
`l = set()` empty set (use`{'blah', 'foo'}`)\
###### Blocks
`def function():` blocks end with colon \
`for i in xrange(0, len)`\
