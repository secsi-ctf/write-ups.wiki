## Mario

The chall :
```
$ file mario 
mario: ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 2.6.32, BuildID[sha1]=31b2a56f3cbc9221927855915042e9b1b6d97675, stripped
```

# Step 1 : 1st glance



When you launch the binary :

```
$ ./mario 
Wellcom my friende!! It's-a me, Mario! Ready for pizza italiana vera?
------------------- MAIN MENU -------------------
(N)ew customer
(L)ogin as customer
(E)xit
Choice: 
```

You can quickly play with the options to find a crash, but nothing happens.

# Step 2 : load the binary in IDA
IDA shows a shitload of functions. Start from "main", use hexrays to know the pizzaria's workflow. Or get through ASM blocks to get an idea.
(maybe explain this work later)




# Step 2a : Get the hints
Dump the strings to get an idea of what is printed:
```
$ strings mario
...
ApprovedPizza: %s
BadPizza: %s
CriminalPizza: %s
>> how many pizzas? 
Too many pizzas, can't work that much
Ordering pizza #%d
>> how many ingredients? 
Too many ingredients, pizza is full!
Tell me ingridient #%d: 
what is this? not capisco. I only speak utf8
You serious? PINEAPPLE? Tu sei un pazzo, get out. https://youtu.be/J6dFEtb06nw?t=27
Order is complete, thanks!
Before I start cooking your pizzas, do you have anything to declare? Please explain: 
-------- COOKING PIZZA #%d --------
Adding ingredient: %s
This pizza has no ingredients. Not valid
customer.h
false
Cooked new pizza:
HOW IS IT POSSIBLE??? %s here?? How could this order get here? this pizza is criminal.
And this is the only thing you could say about your order: %s
are you serious?
found no valid pizzas. You losing my time fratello.
found non-approved pizzas. come on.
Molto bene, all cooked!
You have nothing to admire, %s
Admire these beauties... (%lu)
Wellcom my friende!! It's-a me, Mario! Ready for pizza italiana vera?
```

And 2 strings appear interesting :
```
$ string mario
...
You serious? PINEAPPLE? Tu sei un pazzo, get out. https://youtu.be/J6dFEtb06nw?t=27
...
HOW IS IT POSSIBLE??? %s here?? How could this order get here? this pizza is criminal.
...
```
So you guess that if you will get in trouble if you put pineapple in the pizza.