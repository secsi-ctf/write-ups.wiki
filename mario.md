# The chall :
```
$ file mario 
mario: ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 2.6.32, BuildID[sha1]=31b2a56f3cbc9221927855915042e9b1b6d97675, stripped
```

## Step 1 : 1st glance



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

## Step 2 : Finding hints
IDA shows a shitload of functions. Go through ASM blocks to get an idea. Or use hex-rays starting from "main" to know the pizzaria's workflow.<br>
Working so brings you to the pineapple ingredient and when it is checked, it took me some time. (you can get the idea by another way : step 2a explained later) 

Two functions seems important:<br>
* The __order__ function (memory offset `0x269A`)<br>
* The __cook__ function (memory offset `0x28fe`)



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
    if ( strstr(&buff, &forbidden_string) ) {
      *(user + 65) = 1 // user gets a BAN flag
      puts("You serious? PINEAPPLE? Tu sei un pazzo, get out. https://youtu.be/J6dFEtb06nw?t=27");
      ...
    }
    ...
    ++i;
  }
}
```

The __cook__ function looks like the following:
```C
int cook(char *user) {
   ...
   mario_upset = 0;

   for (i=0; i < pizza_count; ++i){
      ...
      criminal_pizza_count = 0;
      for (runner = get_first_ingredient(ingredients); ; shift_ingredients(&runner) {
        strcat(allingredients, runner)
        ...
      }
        if ( strstr(allingredients, &forbidden_string) ) {
          criminal_pizza_count += 1;
        }
        ...
      }
   }
```

Those two functions use strstr to check the same string, pineapple value is at 0x74A5 :
```
.rodata:0x74A5 0xf0 0x9f 0x8d 0x8d
```
This UTF-8 code stands for the emoji 🍍.

### 1st problem
But if you insert 🍍 in your pizza ingredient, you get kicked:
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
So you are not suppose to reach the cook function with a pineapple.<br>
The thing is that in the __cook__ function, the `strstr()` test is done with a string concatenating ALL the ingredients.<br>
So you may want to cook a pizza with ingredients such as `\xf0\x9f` and `\x8d\x8d`. This way you will bypass the first test and trigger the second one.<br>

### 2n problem
TODO : Put a ref to the PoC with pwntools.

```
$ python mario.py
[+] Starting local process '/home/user/Downloads/mario': pid 1535
Wellcom my friende!! It's-a me, Mario! Ready for pizza italiana vera?
[...]
Ordering pizza #1
>> how many ingredients? 
2
[debug] ingredients :['\xf0\x9f', '\x8d\x8d']
Tell me ingridient #1: 
��
what is this? not capisco. I only speak utf8
Tell me ingridient #1: 
```
So mario dislikes your `\xf0\x9f` since it is not an UTF-8 string. You can magically make it look like an UTF-8 string if you add `\xe0` before. Let's be honest, I didn't see that coming.

```
[d] pizza :['\xe0\xf0\x9f', '\x8d\x8d']
Ordering pizza #1
>> how many ingredients? 
[...]
-------- COOKING PIZZA #1 --------
Adding ingredient: ���
Adding ingredient: \x8d\x8d
Cooked new pizza:
BadPizza: ���\x8d\x8d
HOW IS IT POSSIBLE??? 🍍 here?? How could this order get here? this pizza is criminal.
```
From here, mario will :
* print your declaration
```
And this is the only thing you could say about your order: my_declarationnnnn
are you serious?
```
* ask you for an new explanation
```
(P)lease, Mario, hear me out. Let me explain
P
last chance, explain yourself: $ My_new_declarationnnnn
too bad, no explanation is reasonable. BAM BAM BAM!
OUT!
```
* print this explanation to other users
```
------------------- MAIN MENU -------------------
(N)ew customer
(L)ogin as customer
(W)hy are you upset, Mario?
(E)xit
Choice: $ W
your friend n4me0 ordered a pizza with 🍍 and I should stay calm?
'That must be a mistake', you may say. But I asked, and this is what he had to say: My_new_declarationnnnn
niente scuse
```
It is not clear at first, but when you spent few hours on the binary, you guess that it is bit suspicious that Mario asks for new user inputs and print them out so easily. Let's keep this in mind and fall back to the __cook__ function.


## Well, where are we going anyway ?
If you keep digging in the binary, something else will bring your attention.<br>
When you cook pizzas, Mario asks for a declaration:<br>
![](https://github.com/secsi-ctf/write-ups/raw/master/2018/DEFCON-quals/mario/ask-declaration.png)<br>
And stores your string like this :<br>
![](https://github.com/secsi-ctf/write-ups/raw/master/2018/DEFCON-quals/mario/read-declaration.png)<br>
Which can be translated as :
```
read_str(s_declaration, 300)
size = strlen(s_declaration)
*(user_object + 32) = malloc(size+1)
strcpy(*(user_object + 32), s_declaration)
```
You can know that `s_declaration` in a global var since it is in .bss section (`0x20c480`). Its size is `0x130` (304), so it might not be overflowed.<br>

If you look at the end of the binary you'll see a call to `free()`<br>
![](https://github.com/secsi-ctf/write-ups/raw/master/2018/DEFCON-quals/mario/free.png)<br>
Which can be translated as follow:<br>
```
if (*(rbp + 0x9f) >> 4) & 0xF0) // if pizza count is equal to good recipe count
  if (*(rbp + 0x9f) & 0x0F)   // if there is no criminal pizza
    free(*(user_object + 32)) // free the declaration
```

If you got a bit familiar with the rest of the binary, you can bet that there is something to do with this `free`, since there is almost no other call to `free` in mario.



### The big picture so far
At this moment we can smell the bug chain that will lead to a UAF :
* order pizza with splited ingredients
* cook criminal pizzas
* free the declaration
* get the declaration printed

### Next problem
You are not supposed to get your declaration freed if you have criminal pizzas. To know how to get there, let's see how criminal pizza are counted:<br>
![](https://github.com/secsi-ctf/write-ups/raw/master/2018/DEFCON-quals/mario/overflow.png)<br>
So the program adds 1 to the counter and apply AND 0xf to it. Two times, because, who knows...<br>
So it should be clear to you that cooking 16 pizzas will bring the counter to 0xf. Thus 0xf & 0xf will reset the counter. This way you overflow the counter, it gets back to 0 and you will land to the all mighty `free`:
```
  if (*(rbp + 0x9f) & 0x0F)   // if there is no criminal pizza
    free(*(user_object + 32)) // free the declaration
```
but you have to add a good pizza to meet this additional test :
```
if (*(rbp + 0x9f) >> 4) & 0xF0) // if pizza count is equal to good recipe count
```

And guess what ... the program reads your new explanation and where does it store the content ?
```
*(user_object + 32)
```

The string is going to be copied to a dangling pointer that has just been freed.<br>

# Step 2a : Get other hints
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

2 strings appear interesting :
```
$ string mario
...
You serious? PINEAPPLE? Tu sei un pazzo, get out. https://youtu.be/J6dFEtb06nw?t=27
...
HOW IS IT POSSIBLE??? %s here?? How could this order get here? this pizza is criminal.
...
```
So you guess that if you will get in trouble putting pineapple in your pizza.