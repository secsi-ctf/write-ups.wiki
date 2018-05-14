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
IDA shows a shitload of functions. Go through ASM blocks to get an idea. Or Start from "main" using hexrays to know the pizzaria's workflow.<br>
Working so brings you to the pineapple ingredient and when it is checked, it took me some time. (you can get the idea by another way : step 2a explained later) 

Two functions seems important:
The __order__ function (memory offset `0x269A`)<br>
The __cook__ function (memory offset `0x28fe`)

The __cook__ function looks like the following:
```C
int cook(char *user) {
   ...
   mario_upset = 0;

   for (i=0; i < pizza_count; ++i){
      ...
      criminal_pizza_count = 0;
      for (runner = get_first_ingredient(ingredients); ; shift_ingredients(&runner) {
        ...
        if ( strstr(ingredient, &pineapple) ) {
          criminal_pizza_count += 1;
        }
        ...
      }
   }
```

The __order__ function looks like the following
```C
int order(char *user) {
  char buff;
  ...
  printf(">> how many pizzas? ");
  ...
  printf(">> how many ingredients ?");
  count_ingredients = getuserinput();
  ...
  i=1;
  while (i <= count_ingredients){
    printf("Tell me the ingridient #%d: ", i);
    read_stdin(&buff, 20);
    ...
    if ( strstr(&buff, &pineapple) ) {
      *(user + 65) = 1 // user gets a BAN flag
      puts("You serious? PINEAPPLE? Tu sei un pazzo, get out. https://youtu.be/J6dFEtb06nw?t=27");
      ...
    }
    ...
    ++i;
  }
}
```
In the strstr call, pineapple value is at 0x74A5 :
```
.rodata:0x74A5 0xf0 0x9f 0x8d 0x8d
```
This value stands for 🍍. But if you set your pizza with 🍍, you get kicked:
```
>> how many ingredients? 1
Tell me ingridient #1: 🍍
You serious? PINEAPPLE? Tu sei un pazzo, get out. https://youtu.be/J6dFEtb06nw?t=27
OUT!
------------------- MAIN MENU -------------------
(N)ew customer
(L)ogin as customer
(E)xit
```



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