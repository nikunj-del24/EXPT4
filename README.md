NIKUNJ DEEP UPADHYAY
25070123081
ENTC B1
# EXPT4

THEORY-
Dictionaries often use in python when we had to set a value to a key and in a same variable of a key we can have values.
Using key in a dictionary we can declare a value.
Dictionaries always takes the latest value it does not allow the duplicate.
Using len function we can get the value of length of dictionary.
We can add key value in a dictionary.
we can use the pop function to remove the field key from a dictionary.
we can get the maximum value of a key in a dictionary using max and get function.

ALGORITHM-
Dictionary can be created by passing value to a key in a dictionary.
a={"d":32,"b":42,"c":56}
We can retrieve the value of key in a dictionary.
z=a[d] which gives 32
Dictionary takes the latest value it does not allow the duplicate.
a={"d":32,"b":42,"c":56,"c":42}
q=a[c] which gives 42 not 56
Length of a dictionary we can find by using len function.
len(a) which gives 4
We can change and add value in a key in a dictionary.
a={"d":32,"b":42,"c":56,"c":42}
a["e"]=41
f=a.values()
print(f)
which gives a={"d":32,"b":42,"c":56,"c":42,"e":41} and ([32,42,56,42,41])
Using pop function we can remove the field.
a={"d":32,"b":42,"c":56,"c":42}
a.pop("d")
print(a) which gives a={"b":42,"c":56,"c":42}
By using the key we can get the value by using get function.
a={"d":32,"b":42,"c":56,"c":42}
n=input("enter the variable")
print(a.get(n,variable not found))
On giving input d we 32

CONCLUSION-
Implementation of various functions in a dictionary.
