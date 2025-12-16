# Initialization Forms (copy / direct / list)

- There are three ways to initialize a variable:
	- Copy: "Assigns" value to variable.
	- Direct: directly calls constructor and feeds it the value.
	- Must be used when the constructor has to be setup.
	- List: Used to prevent [[#Narrowing]]. Also needed for initializer_list type
- `{}` is safer and more predictable.
- stick to it unless there are specific cases you need other inits. (paren, copy form)
```cpp
#include   <iostream>
int   main(){  
 int a = 1;   // copy-init  
 int b(2);   // direct-init  
 int c{3};   // list-init  
 std::cout << a << "   " <<   b << "   " <<   c << "\n";  
}
```

**Console output:**  
```
1 2 3
```

# Narrowing

- Using `{}` will block the compiler from "Narrowing"
	- Double -> Int without using casting
	- The compiler cannot narrow list-initialized code, and will throw an error ff data is lost.
- This prevents you from accidentally losing data.
- If you intentionally want to lose the data, you must cast it yourself beforehand.
```cpp
//   int x{2.5}; // uncomment   to see compile-time  error: narrowing
#include   <iostream>
int   main(){  
 double   d = 2.5;  
 int y(   (int)d   );   // explicit cast if  truly desired  
 std::cout << y << "\n";  
}
// If uncommented: error: narrowing conversion from 'double' to 'int'
```

**Console output:**  
```
2
```

# Vectors: Parentheses vs Braces

- An example of use cases for [initialization][#Initialization Forms (copy / direct / list)] is the `std::vector<int>` object. 
	- Parenthesis refers to (count, value)
	- `{}` instead creates an `initializer_list`
	- The result is that `list(5,1)` and `list{5,1}` are completely different.
- Use comments if there are cases where you use both types of initialization.
```cpp
#include   <iostream>
#include   <vector>
int   main(){  
 std::vector<int> a(5,1);   // five 1s  
 std::vector<int> b{5,1};   // two elements:   5  and   1  
 std::cout << a.size() << " " <<   b.size() <<   "\n";  
}
```

**Console output:**  
```
5 2
```

# Vectors: Initialization Parsing Errors

- The expectation behind `std::vector<int> v()` is that you want to create an empty `std::vector<int>` object named v. 
- However, the interpreter actually sees a function!
	- function v that takes **no arguments** and returns a `std::vector<int>` object when called.
- So if you tried to use `v.size()`, you would get an error.
- **When making a `std::vector`, use `{}` to define an empty vector.**
- `std::vector<int> v;` is also a valid declaration.
```cpp
//   std::vector<int> v(); //   declares a   function  named v()
#include   <vector>
#include   <iostream>
int   main(){  
 std::vector<int> w{}; // object  
 std::cout << w.size() << "\n";  
}
// If the commented line is used: error: 'v' is a function, not an object
```

**Console output:**  
```
0
```

# Default Values of Initialization

- When list-initializing a variable without a value, the value will be set to 0.
- If you don't use list-initialization, the compiler won't set anything.
	- Calling on them could return anything leftover in the memory address assigned to the variable.
	- This is a prime example of *undefined behaviour* (UB). Since we don't know what the value is, we cannot determine what will happen if we use it.
- **You should use list-initialization to create a predictable default value.**
	- This is best for large scopes; when a variable lives a very long time. This prevents you from accidentally doing something stupid with it if you forget.
- Also be aware of what is zero-initialized and what isn't.
```cpp
#include   <iostream>
int   main(){  
 int a{}; // guaranteed 0  
 std::cout << a << "\n";
 int b;
 std::cout << b; // could be *anything*!
   
}
```

**Console output:**  
```
0
67 // unknown value, could be anything
```

# Auto Data Type

- the `auto` type can automatically assign a type based on the **initializer** (value used to initialize) given.
	- this is great for iterators, as `auto` can deduce that it's an iterator so you don't have to write out the whole thing.
	- it's also needed for lambdas, which are simple inline functions defined in a single line.
- use `auto` for long types or obvious types.
- do not use it for API boundaries, as if someone sees a function with auto, they have no idea what to expect when they call it.
```cpp
#include   <iostream>
#include   <type_traits>
int   main(){  
 auto i   = 3;   //   int  
 auto d   = 3.5;   //   double  
 std::cout << std::is_same_v<decltype(i), int>  
 << std::is_same_v<decltype(d), double>  
 <<   "\n";  
}
```

**Console output:**  
```
11
```

# auto with List-Initialization (initializer_list trap)

- One important side effect of `auto` is that declaring it on singular list-initialized integers may actually return `list_initializer<int>` objects.
	- This is primarily the case in C++ 17 and C++ 20.
- **When using auto, copy-initialize values intended to be integers. Use auto carefully with list-initialization.**
```cpp
#include   <iostream>
#include   <initializer_list>
#include   <type_traits>
int   main(){  
 auto a   = 1;   // int  
 auto b{1};   // may be  std::initializer_list<int>  
 std::cout << std::is_same_v<decltype(a), int>  
 << std::is_same_v<decltype(b),  std::initializer_list<int>>   << "\n";  
}
```

**Console output:**  
```
11
```

# decltype — preserve exact type

- `decltype(x)` finds and preserves the exact type of x.
	- when `auto` guesses a value, it does not retain the constant or reference/pointer specification. `decltype(x)` will retain ALL details.
- `decltype` is useful for *trailing return types*. Where the type in a function is unknown until compile time, it can force the function to make the return type consistent.
- It is also useful for forwarding helpers, in order to retain value references and other important qualities.
- `decltype((x))` returns the value reference of the expression. This will be useful to know later.
```cpp
#include   <iostream>
#include   <type_traits>
int   main(){  
 int x = 0; const int cx =   0; int& rx   = x;  
 std::cout << std::is_same_v<decltype(x), int>  
 << std::is_same_v<decltype(cx), const int>  
 << std::is_same_v<decltype(rx), int&>  <<   "\n";  
}
```

**Console output:**  
```
111
```

# const Correctness — habits

- `const` works exactly how it would in other languages. It refers to a read-only value that cannot be changed after it is set.
	- It's best *not* to mark a value as `const` only when you know it will need to be changed.
- `const` variables help show the intention behind their values, stop accidental writes and enable optimizations.
```cpp
#include   <iostream>  
int   main(){  
 const int c =   42;  
 std::cout << c << "\n";  
 // c =   7; // uncomment → compile error  (assignment to const)  
}
// If uncommented: error: assignment of read-only variable 'c'
```

**Console output:**  
```
42
```

# Pointer constness (top vs low level)

- `const` can behave differently in the case of pointers, depending on where it is located.
	- the key is to remember **`const` binds to whatever is on the left, and right otherwise.**
	- setting `int* const` -> the pointer is on the left, so it binds to the pointer.
		- hence the pointer is constant. it cannot be pointed to a different variable.
		- but the value of the variable can be changed!
	- setting `const int*` -> nothing is on the left, but the *value* is on the right (int)
		- hence the value is constant. the value in the pointer cannot be changed.
		- but the pointer itself can be moved somewhere else.
		- ***If the pointer's value is set to `const`, you cannot use THAT specific pointer to change a value. EVEN if you set the pointer to a different variable, or ensure the variable it points to is mutable. `const` on a pointer's value guarantees that pointer is always read-only!***
- this can be used to create deterministic pointers or read-only pointers, which can be useful in certain situations.
```cpp
#include   <iostream>
int   main(){  
 int x=1, y=2;  
 int* const p = &x;   // can't reseat   p  
 const int* q = &x;   // *q is read-only  
 *p = 7;   // ok  
 q   = &y;   // ok  
 std::cout << x << "   " <<   *q <<   "\n";  
}
```

**Console output:**  
```
7 2
```

# References (lvalue) — aliasing rules

- References use the `&` symbol (`int& r = x`).
- References are essentially a permanent pointer to an existing object.
	- Once a reference is made, it must be immediately initialized to an object. It will always remain bound to that object, and cannot be changed.
	- Additionally, modifying references modifies the original value too.
- References come in handy when you need multiple ways to access an object.
	- References give you access to an up-to-date copy of the original variable WITHOUT taking additional space in memory.
	- It's like a nickname. If B is a reference (nickname) to Ben, saying B gained 10,000 is the same thing as saying Ben gained 10,000, because Ben is the person, and B is just a nickname for that person.
```cpp
#include   <iostream>
int   main(){  
 int a=1, b=2;  
 int& r   = a;  
 r   = b;   // assigns b's value to   a  
 std::cout << a << "   " <<   b << "\n";  
}
```

**Console output:**  
```
2 2
```

# rvalue references & std::move (basics)

- rvalues refer to *temporary* objects - they do not have addresses.
	- in the bottom example, s is an lvalue and r is an rvalue.
	- the string itself is temporary. a copy of it is bound to s, but the original string is still temporary, and an rvalue.
	- `(x + 1)`, `5`, `std::string("diddy")` all represent rvalues. Even if `x = 5`, you can find the address of `x`, but you can't find the address of the literal value `5`.
- additionally, there are prvalues and xvalues
	- prvalues -> purely rvalues, as defined above
	- xvalues -> an lvalue that is about to expire
- `&&` enables references to bind to temporary values.
	- references must point to something in memory with an address. references cannot point to temporaries because they immediately disappear after the line is done, and the reference points to nothing.
	- && enables extending the temporary value's lifespan into that of the reference's lifespan. 
- `std::move()` lets you move something in memory to a new variable.
	- It beats regular copying, and saves space.
	- The previous variable is still valid, but treated as unspecified (xvalue)
```cpp
#include   <iostream>
#include   <string>
int   main(){  
 std::string s   = "hi";  
 std::string t   = std::move(s);  
 std::cout << t << "   " <<   s.size() <<   "\n";  
}
```

**Console output:**  
```
hi 0
```

# auto with references

- `auto` does not keep track of references.
- by default, it will always create a copy of the variable it points to.
	- even if auto a was a reference to n, it will remove the reference, and only copy the value it points to.
- to keep an auto reference, use `auto&`
```cpp
#include   <iostream>
int   main(){  
 int n = 5;  
 auto   a = n;   // copy  
 auto& r = n;   // reference  
 r   = 7;  
 std::cout << a << "   " <<   n << "\n";  
}
```

**Console output:**  
```
5 7
```


# Reference collapsing (glimpse)

- T&& changes when used in templates.
	- If a template T&& is fed an lvalue, it collapses it into a reference instead, because T&& can only accept temporaries.
	- If a template T&& is fed a prvalue instead, it does not need to collapse anything.
- Both sides must be rvalues in order for the for the template to stay an rvalue.
- This is perfect forwarding - it allows the template to forward the correct reference type no matter what it receives.
```cpp
#include   <iostream>
template<class T>  
void capture(T&& t){  
 T   val = t; //   materialize   copy   for demo  
 std::cout << val <<   "\n";  
}  
int   main(){  
 int x = 42;  
 capture(x);   //   T = int& → param   type int&  
 capture(13);   //   T = int → param   type   int&&  
}
```

**Console output:**  
```
42  
13
```

# Pointers vs References — when to use

- References are aliases to an existing variable, not a copy of that variable. Changing the reference changes the original.
	- Best for when you cannot accept a null pointer as a value. 
	- Best for when you do not want to change it
	- Best for when you just need another name for the variable
- Pointers are a second, seperate variable that store the *location* of the value. Changing the deference of a pointer changes the original.
	- Best for when you don't necessarily care what value you get.
	- Best for when you want to be able to change it and move it around.
	- Best for when you need to add or remove ownership and control.
- It's best to only use a pointer if you know exactly what you need it for. If you can't think of a good reason a pointer would be better than a reference, just use a reference.
```cpp
#include   <iostream>
int   main(){  
 int v=10; int& ref=v; int* ptr=&v;  
 *ptr =   11;   // ok  
 std::cout << ref <<   " " << *ptr   << "\n";  
}
```

**Console output:**  
```
11 11
```

# Value Categories — Why They Matter

- value categories affect overloading (&/&&), lifetime and moves.
```cpp
#include   <iostream>
int   main(){ std::cout   << "Value  categories!\n";   }
```

**Console output:**  
```
Value categories!
```

# The Three Primary Categories

- `glvalue`: generalized lvalue. any object with an identifiable address.
	- `lvalue`: has a name or address
	- `xvalue`: expiring, resources can be reused
		- remember that xvalues can return `&&`, which indicates that they are suitable to be stolen from using std::move.
- `prvalue`: computation of a value, temporary result (will not remain)
```cpp
#include   <iostream>
#include   <string>
int   make(){ return 42; }  
std::string make_s(){   return "hi"; }  
int   main(){  
 int x = 1;   // x is   an lvalue expression  here  
 std::cout << x + 1 << "\n"; //   x+1 is a prvalue  
 std::string s   = make_s();   //   prvalue initializes s  
}
```

**Console output:**  
```
2
```

# Detecting Categories via Overloads

- You can figure out what category a value is *overloading.*
	- Overloading simply refers to having a function with multiple parameters/signatures.
	- the which function can accept two different sets of parameters; references (which are lvalues) and temporary references (which must be prvalues)
	- The which function forces an overload resolution, where the compiler picks the `which()` that best matches the situation.
		- lvalue and prvalue must bind to their own types (defined vs temporary). 
	- hence, the `which()` function can be used to deduce the category of a value.
```cpp
#include   <iostream>
void which(int&){ std::cout   << "lvalue\n"; }  
void which(int&&){ std::cout << "r/xvalue\n";   }  
int   main(){  
 int a = 5;  
 which(a);   // lvalue  
 which(5);   // prvalue → r/xvalue  overload  
 which(std::move(a)); // xvalue  
}
```

**Console output:**  
```
lvalue  
r/xvalue  
r/xvalue
```

# std::move Produces an xvalue

- `std::move` operates uniquely.
	- It starts by converting the source to an `xvalue` so move operations can be applied.
	- the move then takes the buffer from the source to the target.
	- the source is still valid, but is now a `&&` object (`xvalue`). It will have nothing in it, but you can still do things to it.
- `std::move` by itself merely casts the value into an `xvalue`. When you set a new variable equal to the move of the value, THEN the contents are transferred.
- As a result, you can still check what std::move(x)'s type is (xvalue)
- You should still only use it if you are finished using the source and don't care about it anymore.
```cpp
#include   <iostream>
#include   <string>
void which(const std::string&){ std::cout << "lvalue\n"; }  
void which(std::string&&){ std::cout << "r/xvalue\n";  }  
int   main(){  
 std::string s   = "hi";  
 which(s);  
 which(std::move(s)); // xvalue  
 std::cout << s.size() << "\n";  
}
```

**Console output:**  
```
lvalue  
r/xvalue  
0
```

# prvalue Basics & Lifetime Extension

- literals and arithmetic (5, 10 + 20) are not defined in memory until they are defined and used by the programmer, and vanish afterwards.
- they can be saved from vanishing and preserved by using const int&.
	- const int& is a **constant lvalue reference**. this means that it can be bound to more than just temporary elements, but it cannot be modified.
	- int&& is a **rvalue reference**. it can only be bound to temporary objects, but it can be moved.
	- note that const T& extends the lifetime of the temporary to the lifetime of the reference.
	- also note that neither extends past the scope of its block (function calls)
	- If you use them in a function, they will both expire once the function ends and it moves on to the next line.
```cpp
#include   <iostream>
int   main(){  
 const int& r = 40 +   2; //   binds to a temporary;  lifetime extended  
 std::cout << r << "\n";  
}
```

**Console output:**  
```
42
```

# glvalue, lvalue, xvalue — Relationships

- glvalue is an umbrella for anything with identity (xvalue, lvalue)
- rvalues are prvalues and xvalues in C++ - they can be moved.
- glvalue = &, rvalue = &&
```cpp
#include   <iostream>
void f(int&){ std::cout << "glvalue-lvalue\n"; }  
void f(int&&){ std::cout << "rvalue (x/pr)\n"; }  
int   main(){  
 int x=1;  
 f(x);   // lvalue  
 f(1);   // prvalue → rvalue overload  
}
```

**Console output:**  
```
glvalue-lvalue  
rvalue (x/pr)
```

# decltype Mirrors Value Category

- as mentioned in the beginning, you can use decltype((x)) to find the value category of a variable.
	- T -> prvalue
	- T& -> lvalue
	- T&& -> xvalue 
```cpp
#include   <iostream>
#include   <type_traits>
int main(){  
 int x=0;  
 std::cout  << std::is_lvalue_reference_v<decltype((x))>  // 1 (lvalue)  
 <<  std::is_rvalue_reference_v<decltype((std::move(x)))>  // 1 (xvalue)  
 << std::is_same_v<decltype(1), int>  // 1 (prvalue -> int)  
 << "\n";  
}
```

**Console output:**  
```
111
```

# Return Types & Categories

- Returning a literal will always return a prvalue.
- Returning a temporary reference returns an xvalue instead.
- You typically want to return by value, or return a const reference. 
- If returning a const reference, do it in niche cases.
	- Don't return references to variables (T&) that are local to a function. because the variable expires.
	- save T&& for internal objects that are cached or static.
```cpp
#include   <iostream>
int   pr(){   return 7; }   // prvalue  
int&& xr(){ static int v=9; return std::move(v);} //  xvalue  
void which(int&){ std::cout<<"lvalue\n"; }  
void which(int&&){ std::cout<<"r/xvalue\n"; }  
int   main(){  
 which(pr());   // prvalue → r/xvalue  
 which(xr());   // xvalue  
}
```

**Console output:**  
```
r/xvalue  
r/xvalue
```

# Member Access & Subscript

- Consider a list or object that has members.
	- the member / element always has the valtype of their base.
- you should use std::move on object members in order to prevent COPYING and duplicating the data.
- the key is that the compiler will always move xvalues only if possible, but will only move lvalues if you explicitly cast them to xvalue using move.
- we must create a move constructor for our class.
```cpp
#include   <iostream>
#include   <string>
void which(std::string&){ std::cout<<"lvalue\n"; }  
void which(std::string&&){ std::cout<<"r/xvalue\n";   }  
int   main(){  
 std::string s   = "hi";  
 which(s);   // lvalue  
 which(std::move(s));   // xvalue  
}
```

**Console output:**  
```
lvalue  
r/xvalue
```

# Binding Rules (references)

- Remember:
	- T& (regular reference) only binds to glvalues.
	- const T& (constant reference) can bind to anything, as it forces rvalues to become constant.
		- it cannot be changed.
	- T&& (temporary reference) can only bind to xvalues or prvalues.
		- it can be modified and moved.
```cpp
#include   <iostream>
int   main(){  
 int x=5;  
 // int& r1 = 5;   // error: cannot bind non-const lvalue ref to rvalue  
 const int& r2   = 5;   // ok: binds prvalue  
 int&& r3 = 5;   // ok: binds prvalue  
 std::cout << r2 << " " <<   r3 <<   "\n";  
}
```

**Console output:**  
```
5 5
```

# Temporary Materialization (C++17)

- Temporaries may not physically exist, unless they are materialized
	- Binding to a reference, member access, initializing an object
```cpp
#include   <iostream>
struct X{ X(){std::cout<<"X\n";}   };  
X make();  
int   main(){  
 // conceptual: prvalues like 'make()'  materialize when needed  
 std::cout << "ready\n";  
}
```

**Console output:**  
```
ready
```

# Overload Resolution Demo
```cpp
#include   <iostream>
#include   <string>
void f(const std::string&){   std::cout<<"by const&\n";   }  
void f(std::string&&){ std::cout<<"by &&\n";   }  
int   main(){  
 std::string s="data";  
 f(s);   // lvalue → const&  
 f(std::move(s));   // xvalue → &&  
 f("tmp");   // prvalue → &&  
}
```

**Console output:**  
```
by const&  
by &&  
by &&
```


# Pitfall: Moving from const

- since const cannot be modified, attempting to move a constant value will often have it bind to the lvalue overload instead, and copy it.
```cpp
#include   <iostream>
#include   <string>
void which(const std::string&){ std::cout<<"const&\n"; }  
void which(std::string&&){ std::cout<<"&&\n";   }  
int   main(){  
 const std::string cs = "hi";  
 which(std::move(cs)); // const&& binds, may degrade to copy  
}
```

**Console output:**  
```
const&
```


# Forwarding (preview)
- wrapper(x)
	- x is an lvalue, hence it binds to int&.
	- T&& becomes int& &&.
	- by perfect forwarding, it collapses to int& making it an lvalue, retaining x's value type.
- wrapper(2)
	- 2 is an rvalue, and it binds to int&&
	- T&& becomes int&& && ->rvalue.
- The interesting part is the forwarding in the wrapper class.
	- std::forward is essentially std::move for templates.
```cpp
#include   <iostream>
#include   <utility>
void g(int&){ std::cout<<"L\n"; }  
void g(int&&){ std::cout<<"R\n";   }  
template<class T>  
void wrapper(T&& t){  
 g(std::forward<T>(t));  
}  
int   main(){  
 int x=1;  
 wrapper(x);   //   L  
 wrapper(2);   //   R  
}
```

**Console output:**  
```
L  
R
```


# Quiz Yourself

- `f(s)` is an `lvalue`, as it is tied to the variable in memory `s`.
- `f(std::move(s))` is an `xvalue`. `move` casts lvalues to rvalues, in order to enable move semantics on them, even though the value is not actually moved.
- `f(string{"x"})` is a `prvalue`. `string{"x"}` is a literal.
- `f(string + string)` is also a `prvalue`, as it is a mathematical operation, even if the two values used were `lvalues`.
```cpp
#include   <iostream>
#include   <string>
void f(const std::string&){   std::cout<<"&\n";   }  
void f(std::string&&){ std::cout<<"&&\n"; }  
int   main(){  
 std::string s="hi";  
 f(s);   //   ?  
 f(std::move(s));   //   ?  
 f(std::string{"x"});   //   ?  
 f(std::string{}+std::string{});   // ?  
}
```

**Console output:**  
```
&  // lvalue -> std::string&
&& // xvalue -> std::string&&
&& // prvalue -> std::string&&
&& // prvalue -> std::string&&
```


# Linking, ABI & ODR Essentials

- **ABI**: Application Binary Interface
	- Respect calling conventions, Name conventions, Exception handling and functions
- **ODR**: One Definition Rule
	- There should be at most a single definition for a function in the entire program.
		- If you define a function in the header, and use that header in multiple .cpp files, each .cpp file will generate its own definition, causing conflicts.
		- Never define non-inline functions in a header.
		- Never define global variables in a header.
		- Never declare a function in a header without providing a definition in a .cpp
		- INLINE allows a function to be defined inside of a header, but its definition and body behaviour must be identical across all .cpp files using it.
			- This is because the linker and compiler will see two different definitions for the same function. It can pick either one, and will do so under the assumption that both are identical, meaning the result is unpredictable.
	- In headers, only use *inline* definitions for code, or templates for code. all .cpp files should be using the exact same body of the inline definition. For variables, declare the extern variable in the header, and define it in only one .cpp definition.
	- Templates must be completely defined inside of the header, so that the compiler always has the declaration in order to instantiate the template. If you want to define a template in multiple c++ files, use extern in any c++ files copying the original template.
*(Conceptual description; no runnable code.)*

# 101 - 223

# Value VS Reference Semantics

- To recap:
	- References are permanent *aliases* for an object. Changing the reference will change the object. References must be bound on creation, and cannot be changed afterwards.
	- Pointers are *addresses* for functions. If you return a pointer for variable x, you will get the address of x in memory. In order to get the value of x, you must dereference p. (`*p`)
- If a function has a reference and pointer, both will technically provide the same functionality. Both function as nicknames for the vector, so if you push a change through a reference or a pointer, you will be changing the original vector. And changing a variable through a reference means you will still be able to see that change using a pointer, and vice versa.

### value vs reference vs const& parameters
- copying by-value makes an independent version of the variable.
	- `void func(int x)` -> creates a *new* copy, applies `func` to the new copy, and returns the new copy. `x` is not modified.
- copying by-reference allows you to change the value provided as a parameter.
	- `void func(int& x)` -> the parameter is a reference to the actual `x`, so `func` operates on the reference, modifying the original value.
	- it's something like `ref = func(ref)` in python, where python functions also always return a new variable. so it needs to be specified that the original variable is being changed using the LHS.
- when copying by-reference, you may also want to specify `const`.
	- copying by-reference enables you to take the value directly and save resources instead of having to make a new copy of it and use that.
	- setting the parameter as a `const` reference means the function also cannot modify it.
	- This is useful to allow fast access to a large and expensive variable (no copying), while *also* preventing it from being unexpectedly modified.

### Named Return Value Optimizations
```cpp
struct S {
    std::string s;       // Member variable: a string
    S()=default;         // Default constructor
    S(const S&) { std::cout << "copy\n"; } // Copy constructor (prints "copy")
    S(S&&) noexcept { std::cout << "move\n"; } // Move constructor (prints "move")
};
```
- In the above example, we have an object S with a single string member.
	- We can create an S object with no arguments -> default
	- We can create an S object by using a constant reference to another S object.
		- This specifies to use a different S object to create this S object, but DO NOT MODIFY IT. The constructor is forced to *copy* the value.
	- We can create an S object by using a rvalue reference to another S object.
		- the rvalue specifies that this S value may have its memory taken, and thus the constructor *moves* the value.
	- Using S(S) is not valid, as it causes an infinite recursion loop.
		- Either create the object blank and add the values yourself.
		- use a constant reference to copy an different object over.
		- use a rvalue reference to move an object over.

```cpp
S make(){
    S t;           // 1. Calls S() default constructor for 't'
    t.s = "data";  // 2. Assigns string literal "data" to t.s
    return t;      // 3. Return by value: NRVO or move
}
```
- Without NRVO, when the `make()` function creates and populates the `S`, object, it transfers a copy of the object for the return operation.
- If you called `S x = make();`, make() creates a new S object, and then copies that object to `x`.
- Now, if the compiler detects that it's returning a named local variable (Named Return Value) that will initialize a new object for the caller, it will construct the S object *directly inside of x*.
	- Note that the copy and move prints will not be made because you won't even need to run `S(S&)` or `S(S&&)` to begin with.
	- The S object is created inside of its destination, and nothing else needs to be done.
- If NRVO can't be used, it will attempt to move the object instead, invoking `S(S&&)` for rvalues.

### Dangling references
- Never return a reference to a local variable.
	- If you create a variable inside of a function, and return that variable, once the function's scope ends, that variable is destroyed.
	- This causes a dangling reference. 
```cpp
#include <string>
const std::string& bad(){
	std::string s = "hi"; // local
	return s; // BAD: dangling after return
}
int main(){
	const std::string& r = bad();
	// UB: r refers to destroyed object
}
```

### std::unique_ptr
- initializing a smart pointer structure with unique_ptr(struct) returns a unique_ptr that belongs solely to what holds it.
	- Transferring ownership requires move().
	- printing out the bool of a unique_ptr will return the ownership of it (true or false)
	- If you have a pointer to an object and want to access that object's members, you need to use `->`. This will dereference the pointer and return the associated member of the pointer's value.
	- Alternatively, you can make a new object reference, that is equal to the value of the object. This merely adds an alias, and does not affect ownership.
	- `object_ptr -> member`
	  `&objectType ref = *object_ptr; ref.member` 
	  are functionally the same thing. They are returning the member of the object.
```cpp
#include <iostream>
#include <memory>
struct X{ int v = 0; };
int main(){
	auto p = std::make_unique<X>();
	auto q = std::move(p); // transfer ownership
	std::cout << bool(p) << " " << bool(q) << "\n"; // 0 1
	q->v = 7;
	X& ref = *q; ref.v = 9; // aliasing view; owner unchanged
	std::cout << q->v << "\n"; // 9
}
```

### std::shared_ptr
- another smart pointer structure that enables sharing the ownership of an object, propagating changes to all co-owners.
	- `std::make_shared<T>()` creates a `T` object, and gives it when made shared. It has a reference count, and increases/decreases for each object that takes/returns it.
	- copying an std::shared_ptr will create a new shared pointer to the object and assign it to the new variable. the counter will also be incremented.
	- both objects point to the same thing, and they are both owners of the object.
	- any change made through any owner is visible to all owners.
	- `owner.use_count()` returns the reference value.
```cpp
#include <iostream>
#include <memory>
#include <vector>
int main(){
	auto sp = std::make_shared<std::vector<int>>(1, 5);
	// {5}
	auto sp2 = sp; // share ownership
	sp2->push_back(9); // visible through both
	std::cout << sp->size() << "\n"; // "2"
}
```

### Containers: Store values or pointers?
- `std::vector<T>` will always hold independent values, from copies and moves.
- `std::vector<T*>` holds pointers, meaning you instead have aliases to external objects instead.
	- `auto&` is used in range-based for as it will reference each element in `vs` instead of copying `vs` over. use `&` to directly change values!
```cpp
#include <iostream>
#include <string>
#include <vector>
int main(){
	std::vector<std::string> vs = {"a","b"};
	std::vector<std::string*> vp = { &vs[0], &vs[1] };
	vs[0] = "A"; // changes only vs[0]
	*vp[1] = "B"; // aliases into vs[1]
	for(auto& s: vs) std::cout << s << ' ';
	std::cout << '\n';
}
```

### View vs Copy: string_view
- `std::string_view` can be used in place of `std::string` to make a non-owning reference to a string.
	- it refers to the string's *data*, storing a pointer to the first character of the string and the length of the string.
	- it can see changes to the original as well.
- it has the same benefits as any pointer / reference. it's cheaper, doesn't require copies and is more flexible.
- **be careful having a string_view function return a string.**
	- it's technically allowed, but because the string is a local variable, and will be destroyed after the function ends, the `string_view` has nothing to point to and becomes dangling.
	- always make sure the function returns a string, or ensure that the string_view function is given a read-only reference to a string as a parameter. It'll just return a string view for the regular string.
```cpp
#include <iostream>
#include <string>
#include <string_view>
int main(){
	std::string text = "hello";
	std::string_view sv = text; // alias view
	std::string copy = text; // independent copy
	text[0] = 'H'; // mutate original
	std::cout << sv << " " << copy << "\n"; // "Hello hello"
}
```

### Guidelines
- value semantics duplicate data and manipulate it
	- value semantics are clearer and safer
	- they are also fine for small and cheap data
- reference semantics manipulates the original data by making variables pointers to the original data instead of new copies
	- use for larger and more expensive data types
		- `const&` references for when modifications are not required
		- `string_view` is an example of read-only, light and efficient access to sequences of data
		- `shared_ptr` should only be used when it's absolutely necessary to have co-ownership status and behaviour in the program
	- return-by-value automatically creates objects where their space is defined in in the main code, instead of creating them in the constructor and copying them over.

- ***Value semantics is the default. You must add references (&) and pointers (*) on your own.****
- ***Return named objects by value; NRVO makes it easy and safe.***
- ***pass values for cheap types or intentional seperation / copies***
- ***pass `const&` references for large data, ensuring efficiency (const ensures integrity)***
- ***NEVER return references or views to local variables in functions or temporary values. They are destroyed immediately after completion of function / use and leave dangling pointers.***

# Tracer() Example

- This struct uses `:`, which signifies a member initializer list. It initializes variables *before* the body of the constructor executes. 
	- This prevents creating the object and potentially copying the body into it.
	- This also needs to be done for `const` members. When the object is created, `const` is initialized and can no longer be assigned to.
	- When a class is derived from bases, the base classes need to be constructed before the body of the derived class can use them. so we use `:` after a derived class to specify bases.
	- Note that `id(i)` calls the `id` initializer with the value `i`. This is because it's in a constructor, so the member hasn't been initialized yet. You can't use `id = i` because it assigns the variable, and `id` would need to be instantiated.
- `noexcept` is essentially a promise that the constructor will not throw an exception.
	- The compiler will abandon safety checks and perform optimizations after seeing this.

```cpp
#include <iostream>
struct Tracer {
	int id;
	Tracer(int i): id(i){ std::cout << "ctor("<<id<<")\n"; }
	Tracer(const Tracer& o): id(o.id){ std::cout <<
	"copy("<<id<<")\n"; }
	Tracer(Tracer&& o) noexcept: id(o.id){ std::cout <<
	"move("<<id<<")\n"; o.id=-1; }
	~Tracer(){ std::cout << "dtor("<<id<<")\n"; }
};
```
- The above struct represents a Tracer object with a single member - an integer representing its id.
	- `Tracer(int i)` is the default instantiator for it. 
		- It instantiates a new `Tracer` and instantiates a new `id` using the `i` provided.
		- It returns `ctor(id)` as the tracer itself was *created*.
	- `Tracer(const Tracer& o)` is an instantiator for a constant reference to a different tracer value.
		- The new `Tracer` copies the old's contents, leaving the old intact.
		- It returns `copy(id)`.
	- `Tracer(Tracer&& o)` creates a tracer object using an rvalue, meaning `Tracer o` loses its value and `this` tracer receives it.
		- the new `id` is instantiated using `o`'s id, and it returns `move(id)`.
		- `o` is no longer useful, so it is marked as `-1` for destruction.
	- `~Tracer()` represents a *destructor*.
		- `~` is automatically called when an object needs to be destroyed, but it still must be defined for the object.
			- out of scope, allocated with `new` is released with `delete`, owners losing scope of their object, container destruction
		- In this case, we just want the compiler to tell us when the object is destroyed (`dtor(id)`), we don't need it to do anything else.

### NRVO
```cpp
Tracer make_tracer() {
	Tracer t{1};
	return t; // NRVO -> object made directly in caller
	// no copy/move required
}
int main(){
	Tracer a = make_tracer(); // "ctor(1)"
	// assuming NRVO skipped copy/move operation
}
// "dtor(1)"
```
- The above shows an independent function that creates `Tracer`s, `make_tracer()`
	- calls `Tracer(int i)`, list-initializes a `Tracer t` with an `id` of 1 and returns `ctor(1)`
	- *returns a named local variable by-value!*
- When `Tracer a = make_tracer();` is called, the compiler sees that it needs to create a `Tracer t`, and that the variable `a` is going to be assigned to it.
	- NRVO applies, and the compiler creates the object directly in `a`.
	- `Tracer(const& Tracer o)` is never called to copy from `make_tracer()`'s stack to `a`, because it is already in `a`.
- `make_tracer()` is complete, and `a` now has a tracer `1`.
	- The code ends, and `a` goes out of scope.
	- The destructor is called here, and returns `dtor(1)`.

### value vs const&
```cpp
void take_by_value(Tracer t) { /* work */ }
void take_by_const_ref(const Tracer& t) { /* work */ }
int main(){
	Tracer x{42}; // "ctor(42)"
	take_by_value(x); // "copy(42)"
	// take_by_value is a prvalue here, no assigned location
	// "dtor(42)" destroys take_by_value(x)
	take_by_const_ref(x); 
	// take_by_const_ref uses the reference, no copy/move
}
// "dtor(42)" destroys original Tracer x
```
- The above has two functions:
	- `take_by_value` that takes a `Tracer` object
	- `take_by_const_ref` that takes a constant reference to a `Tracer`
	- both functions require a `Tracer` as a parameter; we don't care about what they actually do with it, let's just assume they do some random unimportant thing.
- A new tracer is created, indicated by `ctor(42)`.
- When taken by value, the `Tracer` is copied into a new `Tracer` for the `take_by_value` function and used.
	- `ctor(42)` is returned as a Tracer is copied, using `x`'s `id`.
	- `take_by_value(x)` is not given a location in memory, making it a prvalue.
	- exiting the line leaves the scope of the `take_by_value()` function, destroying everything inside, including the tracer.
	- so we get `dtor(42)` immediately afterwards.
- When taken by reference, the function is instead given a reference to the parameter.
	- the function reads the `Tracer` directly from its location and uses its value to do work.
	- In this case however, the function cannot modify the original `Tracer`.
	- we don't get any return here, as nothing is actually created or changed.
- Then `main()` finishes, and the original `Tracer` is destroyed.

### by-value parameter
- `std::move` is actually `static_cast`, as `static_cast` is what transforms `Tracer&` to `Tracer&&`.
```cpp
void consume(Tracer t){ /* t owns */ }
int main(){
	Tracer x{7}; // "ctor(7)"
	consume(std::move(x)); // Tracer t(std::move(x));
	// Tracer t(static_cast<Tracer&&>(x))
	// "move(7)"
}
// "dtor(7)"
// "dtor(-1)"
```
- The `Tracer` is first created: `"ctor(7)"`
- `std::move(x)` casts `x` into a `Tracer&&` (`rvalue` reference).
	- `std::move(x)` alone does nothing, unless it is assigned to a new variable.
- when `consume` is called, the compiler is given an `rvalue` for a parameter instead of an `lvalue`, because it is passed `std::move(x)` instead of `x`. 
	- Therefore, when the compiler looks for an appropriate `Tracer()` function to construct with, it settles on `Tracer(Tracer&& o)`. 
	- Therefore, `x`'s tracer value is taken away (and its `id` is set to -1), and it is moved to `consume()`'s `Tracer t` parameter, where it remains for the duration of the `consume()` function.
	- `x` still remains, as `std::move()` does not force the destruction of objects.
- After `consume()` ends, it goes out of scope and all of its local values and parameters (including `Tracer t`) are destroyed, calling `dtor(7)`.
- Then, `main()` ends, and anything in the scope of `main()` (including `x`) must be destroyed, returning `"dtor(-1)"`
	- (move puts -1 as the id of an obsolete `Tracer`)

### Forwarding

```cpp
#include <utility>
template<class T, class... Args>
T make_and_call(Args&&... args){
	T t(std::forward<Args>(args)...);
	return t;
}
```
- **Templates** are made to facilitate generic expressions; functions that can accept different types of parameters and return consistent results.
- `template<class T, class... Args>`
	- `class T`: defines the object you want to create
		- `make_and_call` will make a `T` object.
	- `class... Args`: handles 0 or more data types.
		- `make_and_call` can accept any number of arguments.
	- `make_and_call<std::string>("hello", 5)` means the `T` object is a string, and `Args` contains a const char* and int. Those two values are the necessary parameters for the `T` object.
- `Args&&... args` represents a pack of universal parameters.
	- perfect forwarding; preserves the valuetype of the parameters.
- `T t (std: :forward<Args>(args)...)`
	- calls the constructor of `T` to make an object `t`
	- `std::forward` returns the same value type, ensuring what is originally an rvalue is not converted to an lvalue
	- `...` applies the property of `std::forward` to all arguments
- returns the `t` object by value, using NRVO.
- This essentially allows generic templates to accept any parameter.
- This implementation specifically allows them to handle the parameters in the most efficient way by default.
### Type Deduction

T& & -> T& 
T& && -> T&
T&& & -> T&
T&& T&& -> T&&

*If an lvalue is involved, the result is an lvalue reference.*
`typenameT` means that the compiler will determine the type of the template object at runtime.

### Reference Qualifiers
```cpp
struct Buffer {
	void data() & { std::cout << "lvalue view\n"; }
	void data() && { std::cout << "rvalue view\n"; }
	void data() const & { std::cout << "const lvalue view\n";}
};
```
- Reference qualifiers are entered after the parameters and before the body of a function.
	- Reference qualifiers lock the execution of an object's function behind the condition that the object matches its desired value category.
	- `void data() &` implies that only a non-const reference object can call this version of data (references are always lvalues, they must have addresses)
		- only a non-const reference value can print an `lvalue view` string.
		- Might need to modify the buffer
	- `void data() &&` -> only an xvalue or prvalue can access this function
		- can safely destroy data
	- `void data() const &` -> only a const lvalue can access this function.
		- can use value as read-only
- prevents incorrect use

remember that when a temporary value is bound to a constant lvalue reference (`const &`), the temporary will be bound to that reference and its lifetime.

this rule is not applied to string_view.

# RAII

- Resources: things that need to be explicitly obtained
	- Files
	- Memory
	- Sockets / Handles
	- Locks
- When making an object, the constructor should be responsible for acquiring the resource.
- When the object is destroyed (`~` is called automatically), the destructor should be responsible for releasing the resource.
- The key is its determinism.
	- If the destructor is called, the object will be released.
	- In C++, the destructor is *always* called and *automatically* called. 
	- If you have implemented cleanup in your code, you no longer need to worry about it.
- If a cleanup function is not used in the destructor, the release of resources needs to be managed manually.
	- If you took a resource, for example, but you ran into an exception somehow?
		- If you did not use RAII, the resource will remain open and held.
		- Even if you *did* manually implement safeguards to release the resource, there could still be points of exit that are not covered.
- With RAII implementation:
	- You won't forget to release a resource, because it is automatically done at the end of the object's lifetime.
	- Code becomes simpler when you have less failsafes to implement
		- duplicated safety logic will create more overhead and bugs
	- RAII guarantees that even when there are exceptions, resources are not held.
- Focus on the object holding the resource and when it needs to be destroyed.
	- Destructors of local objects are called in the reverse order of their construction
	- last to be constructed.... second last.... all the way to first.
	- as long as the order of local objects is defined correctly, RAII will always manage resources efficiently.
	- the C++ runtime unwinds the stack when an exception is thrown, travelling backwards up the call stack for a try-catch block. All local object destructors are still run.

```cpp
#include <iostream>
#include <cstdio>
#include <stdexcept>
struct File {
	std::FILE* f{};
	
	File (const char* path, const char* mode) : f(std::fopen(path, mode)) {
		if(!f) throw std::runtime_error("open failed");
		std::cout << "opened\n";
	}
	~File() { 
		if(f) { 
			std::fclose(f); 
			std::cout << "closed\n"; 
		} 
	}
};
int main(){ 
	File tmp{"demo.txt","w"}; 
	std::cout << "writing...\n"; 
}
```

- In the above example of a minimal RAII wrapper:
	- We acquire the resource in the constructor (`fopen into f before the body executes`)
		- If `f` is unsuccessful (no file), throw an error.
		- It's fine in this case because the file was not fully acquired, it won't cause a leak.
	- We release the resource in the destructor (`fclose`)
	- You should never be calling the destructor yourself.

- On try catch exceptions, C++ leaves the scope it is in looking for catch blocks to go to, and leaving the scope automatically calls the destructor for all objects in that scope.
	- Even if there is an unhandled exception, the scope will still be left and the resources released.

### Throw Guarantees
- `noexcept` -> No Throw Guarantee
	- move constructors that promise there will not be exceptions.
	- if there is an exception, the program is terminated.
- Strong Exception Guarantee -> the state of the program is unchanged from before the function
	- The code must finish in order for the operation to succeed, or the operation will not change anything at all.
- Basic Exception Guarantee -> the program will be in a valid state even if there is an exception
	- But there could be changes.
- No Guarantee -> anything (including failures or undefined behaviour) could happen.
- The below code is an example of a **STRONG GUARANTEE.**
	- this code wants to push back a value into the variable.
	- instead of just attempting to push back, it creates a brand new variable, propagates that change to the variable, and swaps the variable with the desired parameter.
	- If the copy operation (`tmp = v`) throws, `v` is fine. If push_back doesn't work, `v` is also fine.
	- since `swap` is typically `noexcept`, if it reaches that point, either v will have the desired result, or it will not change *at all*.
	- and of course, once the compiler exits the scope of the function, `tmp` and `x` will release the old contents

```cpp
void push_back_safe(std::vector<int>& v, int x){
	auto tmp = v; // copy may throw
	tmp.push_back(x); // may throw; v unchanged if so
	v.swap(tmp); // commit
}
```

- std::unique_ptr owns exactly ONE object. its destructor destroys that object as well as itself. 
	- Transferring ownership between unique_ptrs is safe.
	- use `make_unique` to construct it.
		- it forces the compiler to always allocate memory and construct the unique pointer immediately afterwards, ensuring RAII.
	- when you move a `unique_ptr` between values, the source itself is transferred, leaving the original value empty.
		- hence, only one source is actually destroyed. You don't accidentally delete something unnecessarily.
	- we can also cram a *custom deleter* inside of the class, for managing resources outside of its abilities
		- in the below code, we define a `close_file` function to handle a `std::FILE*` object.
		- `using` creates an *alias* for the unique_ptr called `file_ptr`.
			- If you call on file_ptr, it will be given the type of object (`std FILE`) and what it needs for the destructor
			- and the address of the deleter
		- it will automatically call that additional deleter when destroying the unique ptr.

```cpp
#include <iostream>
#include <cstdio>
#include <memory>
void close_file(std::FILE* f) { 
	if(f) { 
		std::fclose(f); 
		std::cout << "fclosed\n"; 
	} 
}
int main() {
	using file_ptr = std::unique_ptr<std::FILE, decltype(&close_file)>;
	file_ptr fp(std::fopen("demo.txt","w"), &close_file);
	std::cout << bool(fp.get()) << "\n";
}
```

- shared_ptr has a different problem:
	- if two shared pointers point to eachother, when they're destroyed, they get stuck.
		- the node no longer needs itself, but its partner is pointing to it, so it cannot be destroyed.
	- set a weak_ptr and strong_ptr instead.
		- weak_ptr observes shared_ptrs but does not contribute to the count
		- when all strong owners disappear, weak disappears too.
			- so the partner looking at it won't keep holding it if it dies

- you can use std::mutex and std::lock_guard to implement mutex functionality
	- std::lock_guard lg is instantiated and attempts to obtain the mutex m.
	- if it does, it is held until the critical code finishes, and the mutex is released once the scope is left.
	- you can use unique_lock for more features (deferring locks, calling unlock/relock, transferring ownership of a lock)
		- good for conditionals that require unlocking before waiting

- fstream closes themselves in their destructors. using close is a choice.
- try and keep them within tight scopes, so they're released as soon as possible.

- containers also destroy their own elements when they are released.
	- for each element inside the container, they call its destructor.

- the destructor should **NEVER** throw
	- it cannot throw during the process of releasing variables.
	- use a seperate close() or finalize() to return a status

### The rule of Zero
- *If a class is composed of RAII members (objects that acquire/release resources with creation/destruction), you do not need to create a custom destructor.*
	- They have ways to destroy themselves.
- When you directly own a resource (allocated memory / file / handle), you are responsible for managing it.
	- strings and vectors are given as instances, that can manage themselves.
	- the compiler can automatically generate constructors and destructors for the class if there are only RAII aware types.
- The rule of 3:
	- if a class needs copy construction (create a new copy), copy assignment (replace something with a copy of something else), or destruction manually defined, define all three.
- The rule of 5:
	- also includes move creation (creating a new value by moving an old value into it) and move assigment (replace an old value with something moved from a different one)
		- mark them noexcept to ensure that containers prefer to move

- you can use scope guards to ensure object destruction
	- make a scope exit that calls a blank function on its destructor
	- use a template to make the scope exit object generic
	- you can now define a cleanup function immediately after creating the object, using lambda and auto to immediately infer the type 
		- the lambda captures nothing, requires no arguments, and the body can run the custom destructor.

- wrappers should be move only to avoid double deletions and hazards. std::move is explicit enough to ensure readability.

- std::unique_ptr over declaring pointers yourself with new and delete. unique_ptr is better for exclusive and unique ownership of a single dynamic object.
- avoid manual delete mismatches (using the wrong delete for the wrong raw value) by using std::vector and std::string, which will manage it correctly themselves
- to prevent forgetting close/unlock, initiate the resource acquisition in the creator, and the resource release in the destructor, so you never have to think about it to begin with
- return unique_pointers by value instead of raw pointers so smart pointers can manage themselves.
- look for RAII types, that automatically create/destroy themselves
- Never throw exceptions in destructors.
- only write custom RAII code when you must integrate something that does not follow RAII.

- when constructing and assigning objects, look for logical restrictions and conditions the object must follow
	- a month object can only be between 1 and 12
- use those restrictions on constructors and retain them assignment
- use default in the constructor to request that the compiler make one up.
- use delete in the constructor to forbid that type of operation
	- X(const &X) = delete means that you cannot construct a new x from an existing one -> cannot copy create
	- X& operator=(const x&)=delete means that you cannot set one x equal to another -> cannot copy assign
- The order of declaration determines when an object is initialized, not it's position in the initializer list.
	- in the constructor's body, use initializer lists to directly instantiate the value, instead of default constructing THEN copying.

```cpp
int n;
S(): S(0) {}
S(int v): n(v) { std::cout << n << "\n"; }
```

- if you call S(), it will delegate to S(int v) with a value of 0, instantiating n for you and returning it.
- You can define one function, then take edge cases and defaults and delegate them to the properly defined function with appropriate parameters.


- T const T& o makes a T object using a reference to an old one -> copy construction
- T& operator = (const T& o)

- move creation makes a new object using an xvalue
- move assignment moves resources from one object into another existing one.

- similar to nrvo, emplace_back constructs an addition to a container directly at the end of the container, instead of push_back creating a temporary and copying it over.
- using std::move on a local variable that you return `return move(x)` instead of just `return x` can stop NRVO and force a move.
- you can make an object move only by deleting its copy operations and only having move operations.
- you can use std::swap to swap two objects contents. If you define noexcept move operators, the compiler will default to those, making swap even more efficient.


# Error Handling — Exceptions vs Status Codes

- There are two strategies to handle failures in code
	- Exceptions and Status Codes, depends on the situation
# Exceptions — What & When
- using `throw` transfers to the nearest catch block
	- best for when the failure cannot be handled locally or would cause too much clutter in the code
	- the overhead for `try-catch` failure paths is expensive
```cpp
#include   <stdexcept>
#include   <iostream>
int   main(){  
 try{ throw std::runtime_error("disk full");   }  
 catch(const std::exception& e){  
 std::cout <<  e.what()   << "\n"; }  
}
```

**Console output:**  
```
disk full
```

# Status Codes — What & When
- Use an `enum` class to define your failure states
	- an `enum` class can represent those states, meaning you can return them as codes
	- use when exception handling cannot be used, for synergy with C, sensitive code, or expected conditions
- Use helpers to enforce status codes
```cpp
#include   <iostream>
enum class Err{   ok, not_found };  
Err   find(){ return Err::not_found; }  
int   main(){ if (find()!=Err::ok)   std::cout <<   "not found\n"; }
```

**Console output:**  
```
not found
```


# Cost Model — Zero Cost Success Path
- Exception code is never included in overhead unless an exception actually occurs
	- Throwing is very expensive, as the compiler must use a lookup table to find the error and then unwind.
	- Exceptions should only be used in situations where they are absolutely warranted.
```cpp
#include   <iostream>
int   f(){   return   42; }  
int   main(){ std::cout<<f()<<"\n";   }
```

**Console output:**  
```
42
```


# Hot Loops Prefer Status Codes

- loops and frequently executed sections of code should prefer status codes
	- they avoid the bloat of exception handling and keep functions readable
	- It's also cheaper to repeatedly drop status codes instead of throwing exceptions
- use helpers to mitigate the constant checking for codes
```cpp
#include   <iostream>
int   f(int x){ return x>0?0:-1; }  
int   main(){ int   ok=0,bad=0;  
for(int i=0;i<5;i++)  
{ if(f(i)==0) ok++; else bad++; }  
std::cout<<ok<<","<<bad<<"\n"; }
```

**Console output:**  
```
4,1
```


# Handle Exceptions at API Boundaries
- Throw exceptions *inside* of the respective modules so you can tell what is causing it more easily
- catch them at the boundaries of your code
- then convert them into something more readable or appropriate to track the failure
	- if the api fails, give the caller a status code and information.
```cpp
#include   <iostream>
#include   <stdexcept>
int   lib(){ throw std::runtime_error("parse error"); }  
int   api(){  
 try{   lib(); return 0;   }  
 catch(const  std::exception& e){ std::cerr<<e.what()<<"\n";  return  -1;   }  
}  
int   main(){ std::cout<<api()<<"\n"; }
```

**Console output:**  
```
parse error  
-1
```


# Exception Safety — Basic/Strong/No throw
- *Basic*: the properties of an object hold, and there will be no leaks
	- the state is valid, but it could be different from what you initially returned.
- *Strong*: the change is atomic - either fully complete or not complete at all
	- similar to basic but protects the object
- *no-throw*: nothing should ever be thrown.
	- a promise by the programmer to the compiler
	- document which one is being used
- `push_back` is a basic guarantee for generic types, but strong for integers.

```cpp
#include   <iostream>
#include   <vector>
int   main(){  
 std::vector<int> v{1,2,3};  
 try{ v.push_back(4); std::cout<<v.size()<<"\n";   }  
 catch(...){ std::cout<<"caught\n";   }  
}
```

**Console output:**  
```
4
```


# Exception Safety — BASIC guarantee
- use a basic guarantee when rolling back changes would be too expensive.
	- it's okay to have partial results.
- used in container and incremental algorithms.
- the container here does get the value appended, but the program doesn't fully complete before it catches the error.
```cpp
#include   <iostream>
#include   <vector>
#include   <stdexcept>
void maybe_throw(bool   t){ if(t) throw  std::runtime_error("fail");   }  
int   main(){  
 std::vector<int> v{1,2,3};  
 try{  
 v.push_back(4);  
 maybe_throw(true);  
 }catch(const std::exception& e){  
 std::cout << "caught: "   << e.what()   << "\n";  
 }  
 std::cout << "size=" << v.size() << "\n";  
}
```

**Console output:**  
```
caught: fail  
size=4
```


# Exception Safety — STRONG guarantee
- ensures that the change is only propagated when there are NO failures
	- use a temporary to create the changes
	- then commit the changes with a `noexcept swap` with the original
	- and ensure that the temp is released once the function leaves scope (with RAII)
- it is more expensive to use as it requires reallocation and copies more frequently.
	- the reasoning is easier to understand for callers.
```cpp
#include <iostream>  
#include <string>  
#include <stdexcept>  

std::string make_name(bool bad){  
 if(bad) throw std::runtime_error("parse error");  
 return "Alice";  
}  

struct Person{  
 std::string name{"(unset)"};  
 void set_name_strong(bool bad){  
  try{ std::string tmp = make_name(bad); name.swap(tmp); }  
  catch(...){}  
 }  
};  

int main(){  
 Person p;  
 p.set_name_strong(true); std::cout << p.name << "\n";  
 p.set_name_strong(false); std::cout << p.name << "\n";  
}
```

**Console output:**  
```
(unset)  
Alice
```


# Exception Safety — NO-THROW guarantee (`noexcept`)
- if a `noexcept` function throws, the program will immediately be terminated.
	- this is because the compiler throws all safety checks out the window and won't be able to handle a failure if it does happen.
- destructors and move operations should be noexcept when possible
	- so containers can move their elements instead of copying
- performance-critical / cleanup uses
```cpp
#include   <iostream>
#include   <vector>
struct M{  
 int id{};  
 M(int i): id(i) {}  
 M(M&& other) noexcept : id(other.id) { std::cout  <<   "move " << id << "\n"; }  
 M& operator=(M&&) noexcept = default;  
};  
int   main(){  
 std::vector<M> v;  
 v.emplace_back(1); v.emplace_back(2); v.emplace_back(3);  
 std::cout << "size=" << v.size() << "\n";  
}
```

**Console output:**  
```
move 1  
move 2  
move 3  
size=3
```


# RAII + Exceptions = Cleanup
- follow the principles of RAII
- but NEVER throw during a destructor, throwing during an exception handling unwind will terminate the program.
```cpp
#include   <iostream>
#include   <stdexcept>
struct G{ ~G(){ std::cout<<"cleanup\n"; } };  
int   main(){  
 try{ G g; throw  std::runtime_error("x"); }  
 catch(...){ std::cout<<"handled\n"; }  
}
```

**Console output:**  
```
cleanup  
handled
```


# noexcept — Promise & Optimization
- containers will opt to move elements if they are promised the program will never fail.
	- they will usually allocate new memory, copy it and deallocate the old otherwise.
- but only mark safe and trivial utilities (destructors and other stuff) noexcept
```cpp
#include   <iostream>
#include   <vector>
struct M{ M(){}   M(M&&) noexcept{}   };  
int   main(){ std::vector<M> v(3);   v.push_back(M{});  std::cout<<v.size()<<"\n"; }
```

**Console output:**  
```
4
```


# Custom Exceptions — Minimal & Actionable
- You can make a custom exception struct, that inherits std::runtime_error or std::logic_error
- Then define the cases and information where the error would throw.
- `FileError(what)` -> you can call exception&.what to see what it is.
	- We must call a reference, as object slicing would reduce std::exception e to an std::exception instead of a FileError with a custom std::runtime error.
- make messages that are actionable and keep the class minimal
- always derive from std::exception, don't give raw data types.
```cpp
#include   <stdexcept>
#include   <iostream>
struct FileError: std::runtime_error{ using  std::runtime_error::runtime_error; };  
int   main(){  
 try{ throw FileError("cannot open  data.csv"); }  
 catch(const std::exception& e){ std::cout<<e.what()<<"\n"; }  
}
```

**Console output:**  
```
cannot open data.csv
```


# Translate Exceptions → Status
- If the API absolutely cannot return a throw, you can catch exceptions at the boundaries
	- If something inside the API throws a boundary, catch it inside and return an error code and information instead of a throw.
- keep everything centralized. don't use the try catch blocks everywhere.
```cpp
#include   <iostream>
#include   <stdexcept>
int   impl(){ throw std::runtime_error("network  down"); }  
int   api(){ try{ impl(); return 0; }catch(...){ return 42; } }  
int   main(){ std::cout<<api()<<"\n"; }
```

**Console output:**  
```
42
```


# Translate Status → Exceptions
- C uses status codes to indicate errors
- In C++, you should wrap the C code and check the status code, then throw a typed out exception for the caller.
	- note that initializing an integer value will evaluate to true if 0, and false otherwise.
```cpp
#include   <iostream>
int   c_open(){ return -2; }  
int   main(){  
 try{ if(int rc=c_open()){ throw  std::runtime_error("c_open  rc="+std::to_string(rc)); } }  
 catch(const std::exception& e){ std::cout<<e.what()<<"\n"; }  
}
```

**Console output:**  
```
c_open rc=-2
```


# `std::error_code` — Portable Status
- `std::error_code` enables integer value + pointer to an error category and its readable message.
- use std::make_error_code to generate error codes.
	- non-zero error code values evaluate to true.
```cpp
#include   <iostream>
#include   <system_error>
int   main(){  
 std::error_code   ec =  std::make_error_code(std::errc::io_error);  
 if(ec)  std::cout<<ec.message()<<"\n";  
}
```

**Console output:**  
```
Input/output error
```


# Preconditions vs Recoverable Errors
- preconditions `assert` will not allow the evaluation of code unless they are met.
	- if a precondition is not met, the compiler treats it as a bug and unrecoverable. it terminates the program.
- recoverable errors are similar to preconditions, where the code cannot evaluate because a condition is not met
	- recoverable errors are typically expected, and should be handled with exceptions and status types, and not stop the flow of execution

```cpp
#include   <cassert>
#include   <iostream>
int   divide(int a,int b){ assert(b!=0);   return   a/b;  }  
int   main(){ std::cout<<divide(6,3)<<"\n"; }
```

**Console output:**  
```
2
```


# Catching ; By (const) Ref; Minimal Scope
- always catch by const references
	- avoids copies
	- retains error properties
- catching by value may result in object slicing
	- properties of a derived class may be lost when catching a base class
- you should use a broad catch statement only at the top level of code
- catch at boundaries like main and handle specific errors where they occur
- always properly handle an exception when it occurs
	- return relevant information and handle it or log it
```cpp
#include   <iostream>
#include   <stdexcept>
int   main(){ try{ throw std::runtime_error("oops");  }catch(const std::runtime_error&   e){ std::cout<<e.what()<<"\n"; } }
```

**Console output:**  
```
oops
```


# Avoid Exceptions for Normal Flow
- exceptions are for rare conditions, and their overhead when called represents as such
	- they are expensive to performance and are difficult to read if used too frequently
- if the failure is recoverable and not critical, use status codes, branches or optionals to handle it.
```cpp
#include   <iostream>
int   parse_digit(char c)  { if(c>='0' && c<='9') return c-'0'; return -1; }  
int   main(){ std::cout<<parse_digit('7')<<"\n"; }
```

**Console output:**  
```
7
```


# Org Policies — When Exceptions Are Banned
- Organization tooling is an example where exceptions are banned
	- tooling (protobuf) wants smaller binary sizes and control over latency that exceptions harm
- decide the format early
	- adopt status codes or exceptions
	- use whatever inside of your codebase
	- but when interfacing with other code, decide on a standard and follow it with the other, or translate your own standard
```cpp
#include   <iostream>
int   main(){ std::cout   << "Policy:   no exceptions →  use   status codes\n"; }
```

**Console output:**  
```
Policy: no exceptions → use status codes
```


# Logging & Context — Actionable Failures
- In your message, include parameters and lines, information that the user can go back to and use
- production code should have structured logs
```cpp
#include   <iostream>
#include   <stdexcept>
void load(){ throw std::runtime_error("load  cfg.ini:   line 17: key   missing"); }  
int   main(){ try{ load(); }catch(const  std::exception&   e){ std::cout<<e.what()<<"\n"; } }
```

**Console output:**  
```
load cfg.ini: line 17: key missing
```


# Test the Failing Paths
- unit tests are made to inject failures and test exceptions and assertions
	- verify the cleanup process, guarantees and failure diagnosis
	- setup points to alter behaviour without changing the source code
		- inject your own dependencies / constructors / functions
		- control them with switches that change with different values
		- you should always know exactly which failure you are going to trigger


```cpp
#include   <iostream>
int   main(){ std::cout   << "Test: inject   failure and  assert behavior\n"; }
```

**Console output:**  
```
Test: inject failure and assert behavior
```

# Pass dependency via interface or function pointer
- Inject dependencies yourself
	- Define an abstract base class with `virtual`
	- Pass it by reference 
	- For singular functions, use a lambda to change it.
- decouples implementations (less dependency on eachother)
- you can easily swap implementations and test them
- maintenance is easier
```cpp
#include   <iostream>
#include   <string>
struct ILogger { virtual ~ILogger()=default;  virtual void log(const std::string&)=0; };  
struct ConsoleLogger : ILogger { void log(const  std::string& m)   override { std::cout<<"[log]  "<<m<<"\n"; } };  
struct Service { ILogger& lg; Service(ILogger& l):  lg(l) {}   void run(){ lg.log("work   started");   } };  
void run_with(void(*cb)(const std::string&))  { cb("callback invoked"); }  
void print_log(const std::string&   s)  { std::cout<<"[cb] "<<s<<"\n"; }  
int   main(){ ConsoleLogger cl; Service svc{cl};  svc.run(); run_with(&print_log); }
```

**Console output:**  
```
[log] work started  
[cb] callback invoked
```


# ifdef vs runtime flag
- ifdef is a compile-time switch
	- pick one implementation at build time, and exclude the other from compilation
- using a runtime flag will compile both
	- pick one based on environment and other conditions
- keep ifdef in one place.
```cpp
#include   <iostream>
struct Slow { void run(){ std::cout<<"slow\n";   } };  
struct Fast { void run(){ std::cout<<"fast\n";   } };  
int   main(){  
#ifdef USE_FAST  
 Fast impl;  
#else  
 Slow impl;  
#endif  
 impl.run(); // compile-time choice  
 bool fast_mode = true; // runtime flag  
 if(fast_mode)   Fast{}.run(); else Slow{}.run();  
}
```

**Console output:**  
```
fast  
fast
```


# Virtual method — override in a test double
- setup an abstract virtual method and destructor
	- each concrete implementation can override the virtual method
	- if a function call is virtual, the compiler will check if the object calling it is a specific type, and check the concrete implementation of that version of the function
		- virtual -> "hey, there might be multiple implementations, what type are you?"
		- override -> "since you're this type, I'll use your type's version of the function, as it is set to override."
	- You can setup different implementations of a core class, and create objects efficiently between the two
		- the behaviour for each different implementation is retained as long as the type of the derived object is correct.
```cpp
#include   <iostream>
struct Clock { virtual ~Clock()=default; virtual  int   now() const   =0; };  
struct SystemClock : Clock   { int   now()   const  override   { return 123; } };  
struct TestClock   : Clock   { int   fixed;   explicit  TestClock(int t): fixed(t){} int   now()   const  override   { return fixed; }   };  
struct Greeter{   Clock& clk;   Greeter(Clock& c):  clk(c) {} void greet()  { std::cout<<"time="<<clk.now()<<"\n";   } };  
int   main(){ SystemClock sc;   Greeter g1{sc};  g1.greet(); TestClock   tc{42}; Greeter g2{tc};  g2.greet(); }
```

**Console output:**  
```
time=123  
time=42
```

## std::optional — presence/absence API
- Sentinel values
	- used when a function does not produce a value ("no value")
	- returns -1 or some specified value
	- must be checked for
- null pointers
	- only pointers
	- still must be checked for
	- no context given
- status codes
	- the caller has to add code to check for it
	- can be ignored
	- there is no type safety
- exceptions
	- high overhead
	- cluttered code
	- extremely rare cases
- `std::optional<T>` represents a value that may not be present.
	- it may contain nothing.
	- the caller must check if the optional value is actually there first
		- type-safe and explicit
		- forces accounting for "no value" situations
- `std::expected<T, E>` -> `T` on success, `E` on failure
	- string on success, std::runtime_error on fail
	- explicitly models pass/fail scenarios
		- provides failure cause unlike optional and null pointers / sentinels
- the two clearly tell the caller and designer to write code to handle failures.
	- additionally, they manage the success and failure paths, so you don't need `try-catch` blocks
	- they are best to handle routine or expected failures without the overhead of exceptions.
- has_value() -> does it have the value, true or false
- operator bool -> converts to bool
- value() -> returns the value
- value_or(default) -> returns a default if empty
- reset() -> make the value empty
- deference (* and -> for pointer to value and pointer to value's members)
```cpp
#include <optional>
#include <iostream>

std::optional<int> maybe_find(bool hit) {
    return hit ? 42 : std::nullopt;
}

int main() {
    auto r1 = maybe_find(true);
    auto r2 = maybe_find(false);

    std::cout << (r1 ? *r1 : -1) << "\n";
    std::cout << r2.value_or(-1) << "\n";
}
```
**Console output:**
```
42
-1
```

---

## Constructing & reusing std::optional
- default construct to an empty value
	- you can emplace / add values afterwards (emplace avoids copies/moves via NRVO)
	- remove with reset()
```cpp
#include <optional>
#include <string>
#include <iostream>

int main() {
    std::optional<std::string> name; // empty
    name.emplace(3, 'x'); // "xxx"
    std::cout << *name << "\n";

    name.reset();
    std::cout << name.value_or("(none)") << "\n";
}
```
**Console output:**
```
xxx
(none)
```

---

## Example: parse a digit using optional
- the parse digit function returns an *optional* int
	- If it is a digit (isdigit works), returns the actual digit - "0" to convert it
	- if it is not a digit, conditional fails and the optional returns nothing
		- "there is nothing to parse."
	- for each character in the vector, it runs parse digit on it
		- then, it evaluates if parse digit actually has a value
			- d ? -> checks if d is true (bool operator for optional applies here, evaluates to true or false for value existence)
			- d* -> checks d's address and points to the integer value if true
			- -1 -> returns -1 if false (no value -> nothing to parse)
```cpp
#include <optional>
#include <cctype>
#include <iostream>

std::optional<int> parse_digit(char c) {
    if (std::isdigit(static_cast<unsigned char>(c)))
        return c - '0';
    return std::nullopt;
}

int main() {
    for (char c : {'7', 'x'}) {
        auto d = parse_digit(c);
        std::cout << (d ? *d : -1) << "\n";
    }
}
```
**Console output:**
```
7
-1
```

---

## Optional vs pointer/null
- Pointers imply indirection/ownership of a variable, not existence of it.
- better to use optional when it is possible that there will be no value over using a nullptr, it's better defined
	- value or compares nullopt to 999, evaluates that the optional value from find_value does not exist.
```cpp
#include <optional>
#include <iostream>

std::optional<int> find_value(bool have) {
    return have ? 5 : std::nullopt;
}
int main() {
    auto v = find_value(false);
    std::cout << v.value_or(999) << "\n";
}
```
**Console output:**
```
999
```

---

## std::expected — value or typed error
- access successful value with return value (v) and use .value() in caller
- access error with return error std::unexpected() and r.error() in caller
- still check if (value) with boolean operator to ensure it exists.
	- except if it does not exist, it is certain to have been caused by an error.
```cpp
#include <expected>
#include <string>
#include <iostream>

std::expected<int, std::string> to_int(const std::string& s) {
    try {
        size_t pos{};
        int v = std::stoi(s, &pos);
        if (pos != s.size()) return std::unexpected("trailing chars");
        return v;
    } catch (...) {
        return std::unexpected("parse failure");
    }
}

int main() {
    for (auto s : {"123", "12x"}) {
        auto r = to_int(s);
        if (r)
            std::cout << r.value() << "\n";
        else
            std::cout << "error: " << r.error() << "\n";
    }
}
```
**Console output:**
```
123
error: trailing chars
```

---

## Choosing E (the error type)
- pick a lightweight error type (enum, error_code, small string)
	- keeps copy/move cheap
```cpp
#include <expected>
#include <string>
#include <iostream>
#include <cctype>

enum class ParseErr { empty, invalid };

std::expected<int, ParseErr> parse_nonempty_digit(const std::string& s) {
    if (s.empty()) return std::unexpected(ParseErr::empty);
    if (s.size()!=1 || !std::isdigit((unsigned char)s[0]))
        return std::unexpected(ParseErr::invalid);
    return s[0]-'0';
}

int main() {
    for (auto s: {"", "a", "7"}) {
        auto r = parse_nonempty_digit(s);
        if (r)
            std::cout << "ok: " << r.value() << "\n";
        else
            std::cout << "err\n";
    }
}
```
**Console output:**
```
err
err
ok: 7
```

---

## Composing operations
- General pattern should be to make step one
	- step two checks if step 1 was successful
		- continues if so
		- or assumes error and handles it
- for std::optional, use if(opt) to check and access with `*opt`
- for required, use if(exp) to check and exp.value() / exp.error() success failure
```cpp
#include <optional>
#include <expected>
#include <iostream>

std::optional<int> step1(bool ok) { return ok ? 2 : std::nullopt; }
std::expected<int, const char*> step2(int x) {
    return x>1 ? x*10 : std::unexpected("small");
}

int main() {
    if (auto a = step1(true)) {
        if (auto b = step2(*a))
            std::cout << b.value() << "\n";
        else
            std::cout << "E:" << b.error() << "\n";
    }
}
```
**Console output:**
```
20
```

---

## When to use optional/expected vs exceptions
- 
- 
```cpp
#include <iostream>
int main() {
    std::cout << "Choose per context; be consistent\n";
}
```
**Console output:**
```
Choose per context; be consistent
```

---

## Recap & checklist — optional/expected
- exceptions
	- for non-local and rare failures
	- as they use raii + noexcept to emphasize safety
- optional
	- use when a value is not guaranteed, but you don't want the code to stop
	- more performant
- translate the output at boundaries
```cpp
#include <iostream>
int main() {
    std::cout << "optional/expected: clear contracts\n";
}
```
**Console output:**
```
optional/expected: clear contracts
```

---

## Recap & Checklist — Choose Per Context
- 
- 
```cpp
#include <iostream>
int main() {
    std::cout << "Choose per context; be consistent\n";
}
```
**Console output:**
```
Choose per context; be consistent
```

---

# Std Containers & Iterators — Part 1 Overview
- **pick the simplest one that matches the access pattern and needs**


---

## Iterator basics — what & why
- iterators generalize pointers, give generalized access to elements inside containers
	- algorithms use inclusive first and exclusive last to operate on ranges
	- the iterator provides a first and a last, and the algorithm bases its operations on that range using the first and last.
	- deference, increment, and comparison determine start, iteration and ennd.
- the example below is of a common iterator.
	- it starts at v.begin()
	- it iterates through element of the vector v one by one.
	- and it ends at v.end()
```cpp
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v{10,20,30};
    for (auto it=v.begin(); it!=v.end(); ++it)
        std::cout<<*it<<" ";
    std::cout<<"\n";
}
```
**Console output:**
```
10 20 30
```

---

## Iterator categories
- **Input/Output (single-pass):** Can read/write sequentially, only once.
- **Forward (multi-pass):** Can read sequentially multiple times.
- **Bidirectional (±1):** Can move forward and backward one step at a time.
- **Random Access (±n/index):** Can move arbitrarily many steps forward/backward, like pointers.
- **Contiguous (C++20):** A refinement of Random Access, guaranteeing elements are stored contiguously in memory (like arrays).
- 
```cpp
#include <vector>
#include <list>
#include <iostream>

int main() {
    std::vector<int> v{1,2,3};
    auto it=v.begin(); it+=2;
    std::list<int> L{4,5,6};
    auto it2=L.begin(); ++it2;
    std::cout<<*it<<","<<*it2<<"\n";
}
```
**Console output:**
```
3,5
```

---

## Iterator adaptors: (back_inserter/inserter/front_inserter)
- You can use adaptors to replace manual push_back when iterating through things
	- back_inserter -> sequence containers like vector and list, appends to the end using push_back()
	- inserter -> associative containers (elements are tied between key and value `map`), appends to respective value using insert()
	- 
```cpp
#include <algorithm>
#include <vector>
#include <set>
#include <iterator>
#include <iostream>

int main() {
    std::vector<int> src{1,2,3};
    std::vector<int> dst;
    std::copy(src.begin(), src.end(), std::back_inserter(dst));
    std::set<int> S;
    std::copy(src.begin(), src.end(), std::inserter(S,S.begin()));
    std::cout<<dst.size()<<" "<<S.size()<<"\n";
}
```
**Console output:**
```
3 3
```

---

## vector — the default dynamic array
- contiguous
- push_back is usually O(1)
- access is also O(1)
- close storage >>> for performance
- but it will reallocate itself to new memory if it can't store any more.
	- this will invalidate pointers and references and iterators.
	- size() (number of elements) vs capacity (how much space)
```cpp
#include <vector>
#include <iostream>

int main(){
    std::vector<int> v{1,2};
    v.push_back(3);
    std::cout<<v[0]<<","<<v.back()<<"\n";
}
```
**Console output:**
```
1,3
```

---

## array & string
- both are technically containers!
	- Array is a fixed size version of vector.
	- it's efficient
	- and has the same indexing and iteration as vector.
	- String is a contiguous buffer of char objects combined. with dynamic size.
	- has utilities and is cheap to move
- 
```cpp
#include <array>
#include <string>
#include <iostream>

int main(){
    std::array<int,3> a{1,2,3};
    std::string s="hi"; s+="!";
    std::cout<<a[2]<<" "<<s<<"\n";
}
```
**Console output:**
```
3 hi!
```

---

## deque vs list/forward_list
- dequeue is double ended queue
	- you can quickly push at the front/back to add
	- and pop at the front/back to remove
	- still random access
	- iterators fall apart when reallocated
- list is a set of linked nodes
	- stable iterators / references on insert and erase but poor locality so not as efficient
	- niche
```cpp
#include <deque>
#include <list>
#include <iostream>

int main(){
    std::deque<int>d{1};
    d.push_front(0); d.push_back(2);
    std::list<int> L{3,4};
    std::cout<<d[0]<<","<<d[2]<<","<<L.front()<<"\n";
}
```
**Console output:**
```
0,2,3
```

---

## Ordered associative — set/map
- associative -> not sequential, but tied between a key and a value
	- ordered -> balanced trees, meaning keys are ordered.
	- set keeps elements in order
	- map assigns each element to a given key
	- duplicates not allowed.
	- references are always stable except for during erase operations.
	- iterators are bidirectional.
```cpp
#include <set>
#include <map>
#include <iostream>

int main(){
    std::set<int> s{3,1,2};
    std::map<std::string,int> m{{"a",1},{"c",3}};
    s.insert(0); m["b"]=2;
    for(int x: s) std::cout<<x;
    std::cout<<"\n"<<m["b"]<<"\n";
}
```
**Console output:**
```
0123
2
```

---

## Unordered associative — hash-based
- order is not guaranteed.
- uses hashes
	- takes index and uses hash function to compute into a hash code
	- then, the hash code is matched with an index inside the hash table.
	- buckets are mapped to each index, and they hold a second data structure to find specific pairs inside of them.
		- faster than ordered
		- but if there are more tables than buckets, there will be collisions
			- multiple values mapped to the same bucket means it takes longer to access the right value inside of a bucket
		- if the load factor exceeds a threshold, a rehash is performed
			- new larger array
			- reinsert all key value pairs into the new array with hash function
			- amortizes from O(n) to O(1) over insertions
	- not ordered, so use map if you need that
```cpp
#include <unordered_set>
#include <unordered_map>
#include <iostream>

int main(){
    std::unordered_set<int> s{1,2}; s.insert(3);
    std::unordered_map<std::string,int> m; m["k"]=7;
    std::cout<<(s.count(2)?"yes":"no")<<"\n"<<m["k"]<<"\n";
}
```
**Console output:**
```
yes
7
```

---

## Adapters — stack/queue/priority_queue
- adapters can force an underlying container to follow DSA principles
	- priority queue picks max heap (largest -> most important)
	- otherwise a queue, but the largest value is accessed first and smaller values accessed afterwards
	- push pop logn, accessing top is random access
```cpp
#include <queue>
#include <iostream>

int main(){
    std::priority_queue<int> pq;
    for(int x:{3,1,4}) pq.push(x);
    std::cout<<pq.top()<<"\n";
    pq.pop();
    std::cout<<pq.top()<<"\n";
}
```
**Console output:**
```
4
3
```

---

## Algorithms — requirements & iterator categories
- algorithms have ranges, and thus need certain capabilities from their iterators
	- std::sort requires random access as it needs to jump around to move stuff
	- lower bound requires forward access
	- input iterators are good enough for some as they only need to read the elements once
```cpp
#include <algorithm>
#include <vector>
#include <iostream>

int main(){
    std::vector<int> v{3,1,2};
    std::sort(v.begin(), v.end());
    for(int x: v) std::cout<<x<<" ";
    std::cout<<"\n";
}
```
**Console output:**
```
1 2 3
```

---

## Erase–remove idiom on sequence containers
- std::remove iterates through a container and removes the specified value.
- call v.erase with std::remove to actually remove the values
```cpp
#include <algorithm>
#include <vector>
#include <iostream>

int main(){
    std::vector<int> v{1,2,3,2,4};
    v.erase(std::remove(v.begin(), v.end(), 2), v.end());
    for(int x: v) std::cout<<x;
    std::cout<<"\n";
}
```
**Console output:**
```
134
```

---

## C++20 std::erase_if for all containers
- erase_if lets you immediately define a function to determine erasure and iterate/apply it to all values in the container.
- eliminates all the boilerplate and works generically.
```cpp
#include <vector>
#include <string>
#include <iostream>

int main(){
    std::vector<int> v{1,2,3,4};
    std::erase_if(v, [](int x){return x%2==0;});
    std::string s="abcde"; std::erase(s, 'c');
    std::cout<<v.size()<<" "<<s<<"\n";
}
```
**Console output:**
```
2 abde
```

---

## Node handles: extract/merge between maps
- lets you move elements between compatible containers
- extract takes it out, insert puts it in
```cpp
#include <map>
#include <iostream>

int main(){
    std::map<int,char> a{{1,'a'},{2,'b'}};
    std::map<int,char> b{{3,'c'}};
    auto nh = a.extract(2);
    b.insert(std::move(nh));
    for(auto& [k,v]: b) std::cout<<k<<v;
    std::cout<<"\n";
}
```
**Console output:**
```
3c2b
```

---

## Heterogeneous lookup with transparent comparators
- you can use std::less to enable comparisons with keys that are not the intended type
	- they are different, but still comparable to a regular key.
	- with an ordered map using string keys to access int values, and std::less specified
	- you may take a string view that is equal to a string key, give it to the map, and it'll still work.
	- std::less<> with no parameter allows trying to compare different values
	- defining string inside <> forces the comparison to expect a string, not anything else. it'll convert other types.
```cpp
#include <map>
#include <string>
#include <string_view>
#include <iostream>

int main(){
    std::map<std::string,int,std::less<>> m{{"alpha",1},{"beta",2}};
    std::string_view sv="beta";
    std::cout<<m.find(sv)->second<<"\n";
}
```
**Console output:**
```
2
```

---

## Sorting variants: sort vs stable_sort (custom comparator)
- stable_sort retains the general position of values that are equal
	- even if values are equal, sort might still swap their places or change their order.
- you may also provide custom comparators
	- by their fields
	- with calculations
	- as a lambda, with pointers or objects
```cpp
#include <algorithm>
#include <vector>
#include <string>
#include <iostream>

struct P{ std::string name; int age; };

int main(){
    std::vector<P> v{{"Ann",20},{"Bob",20},{"Cal",19}};
    std::stable_sort(v.begin(), v.end(),
        [](const P& a,const P& b){return a.age<b.age;});
    for(auto& p: v) std::cout<<p.name<<" ";
    std::cout<<"\n";
}
```
**Console output:**
```
Cal Ann Bob
```

---

## nth_element & partial_sort
- nth element takes the nth defined element, puts it in its expected position after a full sort and leaving everything smaller before it (unordered)
- partial sort sorts n elements, placing them in the beginning n positions
	- sorts the entire thing
	- takes the first n elements and puts them in their proper positions
	- leaves everything else unsorted
```cpp
#include <algorithm>
#include <vector>
#include <iostream>

int main(){
    std::vector<int> v{7,1,5,3,9};
    std::nth_element(v.begin(), v.begin()+2, v.end());
    std::cout<<v[2]<<"\n";
    std::partial_sort(v.begin(), v.begin()+3, v.end());
    for(int i=0;i<3;++i) std::cout<<v[i]<<" ";
    std::cout<<"\n";
}
```
**Console output:**
```
5
1 3 5
```

---

## transform & accumulate — algorithmic pipelines
- just like the lab, transform lets you take a given container, iterate through each value, transform the value with a defined lambda function, and then insert it into a new container (using back inserter)
- accumulate lets you take an entire container and sum its contents.
	- sum, product, binary function enabling custom operation
	- reduces the container to one value
```cpp
#include <algorithm>
#include <numeric>
#include <vector>
#include <iostream>

int main(){
    std::vector<int> v{1,2,3};
    std::vector<int> sq; sq.reserve(v.size());
    std::transform(v.begin(), v.end(), std::back_inserter(sq),
                   [](int x){return x*x;});
    int sum = std::accumulate(sq.begin(), sq.end(), 0);
    std::cout<<sum<<"\n";
}
```
**Console output:**
```
14
```

---

## C++20 Ranges — views and projections
- composable algorithms
	- you can set an algorithm with the pipeline `|`
	- you can consider a pipeline as the below code in this form:
		- `v | mod 1 (filter) | mod 2 (transform) | rng`
		- `base object -> mod 1 -> mod 2 -> finished object`
- views
	- creates an adaptor that only passes through objects meeting a certain condition
- filter
	- a view that will only allow elements that meet a given function
- transform
	- a view that applies a given function transformation to every single element in the function and sends it through
```cpp
#include <ranges>
#include <vector>
#include <iostream>

int main(){
    std::vector<int> v{5,2,8,3,1};
    auto rng = v
        | std::views::filter([](int x){return x%2;})
        | std::views::transform([](int x){return x*10;});
    for(int x: rng) std::cout<<x<<" ";
    std::cout<<"\n";
}
```
**Console output:**
```
50 30 10
```

---

## Ranges pipelines — filter | transform | take
- view filers out even values, 1, 3, 5, 7, 9
- transform squares every single one, 1, 9, 25, 49, 81
- take reduces the range pipeline to only 3 values. 1, 9, 25 are kept, 49, 81 lost.
```cpp
#include <ranges>
#include <vector>
#include <iostream>

int main(){
    std::vector<int> v{1,2,3,4,5,6,7,8,9,10};
    auto rng = v
        | std::views::filter([](int x){return x%2==1;})
        | std::views::transform([](int x){return x*x;})
        | std::views::take(3);
    for(int x: rng) std::cout<<x<<" ";
    std::cout<<"\n";
}
```
**Console output:**
```
1 9 25
```

---

## ranges::sort with projections
- range algorithms can also accept projections
- given a callable, the algorithm will use the callable of the object instead of the entire object
	- in this case, the projection is the age of the person objects, so the algorithm uses each person's age to sort.
- {} for ranges sort defaults to less (less than comparison between ages)
```cpp
#include <ranges>
#include <algorithm>
#include <string>
#include <vector>
#include <iostream>

struct Person{ std::string name; int age; };

int main(){
    std::vector<Person> people{{"Cal",21},{"Ann",20},{"Bob",22}};
    std::ranges::sort(people, {}, &Person::age);
    for(const auto& p: people)
        std::cout<<p.name<<" ";
    std::cout<<"\n";
}
```
**Console output:**
```
Ann Cal Bob
```

---

## Handy views — iota, keys/values
- iota generates a sequence (start inclusive end exclusive) of arithmetic numbers
- keys / values are views that only expose the keys or values of an associative container.
```cpp
#include <ranges>
#include <map>
#include <iostream>

int main(){
    for(int x: std::views::iota(0,5))
        std::cout<<x<<" ";
    std::cout<<"\n";

    std::map<std::string,int> m{{"alpha",1},{"beta",2}};
    for(auto k: std::views::keys(m))
        std::cout<<k<<" ";
    std::cout<<"\n";
}
```
**Console output:**
```
0 1 2 3 4
alpha beta
```

---

## Complexity & invalidation
- key rules for vector
	- if the capacity is exceeded, everything is reallocated and stored memory addresses (references to addresses of elements, pointers to location of the container, iterators for the container)
	- Erase makes any addresses at or after the value which was erased invalid. anything beforehand is fine
	- .reserve() enables proactively saving memory of a size that you expect.
	- ensures that reallocation won't happen if the container is within the size you allocated.
	- if you don't need to reallocate anything, inserting is O(1) (random access)
	- when reallocation happens, it becomes O(N), as it has to copy (and therefore access) all N elements to reallocate them to a larger memory space.
		- random access (directly accessing indexes) is O(1)
		- Linear searches (using std find) is O(n)
- the below code demonstrates that when a vector is reallocated, it takes a different position in memory
	- the address changes, so p (which is defined as the memory address to the first element in that vector) is now invalid. it was defined before the vector became too full.
	- adding 3 forced the vector to move its memory to a different and bigger space, meaning p is no longer pointing at the correct address for v.
```cpp
#include <vector>
#include <iostream>

int main(){
    std::vector<int> v;
    v.reserve(2);
    v.push_back(1);
    v.push_back(2);
    auto p=&v[0];
    v.push_back(3);
    std::cout<<(p==&v[0]?"same":"moved")<<"\n";
}
```
**Console output:**
```
moved
```
# Templates I — Why templates?
- templates avoid algorithm duplication
- they prevent overhead of polymorphism and type-erasure
- the below example is what a template looks like:
	- `template<class T>` tells the compiler that what is below (a function) is going to be a template. `T` is a placeholder class.
	- `T my_max` defines a function, using two T objects as parameters
		- it returns a T object as well
	- The body uses a ternary operator, checking if the T object `b` is bigger than the T object `a`, and returning the bigger one.
- When you call on it in main, you give it integers or doubles.
	- when a template function receives parameters of a certain type, it will generate a version of the function that accepts that type (integer parameters will create a version of `my_max` that accepts integers), and run that function.
```cpp
#include   <iostream>
template<class T>  
T my_max(T a, T b){return (a<b) ? b : a;}  
int main(){  
 std::cout<< my_max(3,5) << "\n";  
 std::cout<< my_max(2.5,1.2) << "\n";  
}
```

**Console output:**  
```
5  
2.5
```


# Template parameters — type & non type
- NTTPs (Non-Type Template Parameters)
	- Integral values (size, bool)
	- pointers / references
- NTTPs can be used to encode behaviours into functions
	- size_t enables controlling the size
- NTTPs are also known at compile time, making operations more efficient.
```cpp
#include   <iostream>
template<size_t   N>  
struct Fixed { int data[N]{}; };  
template<size_t   N>  
void print_len(const Fixed<N>&){   std::cout<<N<<"\n";   }  
int   main(){ Fixed<4> a; Fixed<7>   b; print_len(a);  print_len(b); }
```

**Console output:**  
```
4  
7
```


# Class templates — defining generic types
- `T` defines a family of acceptable values
	- the values inside of the template can be defined with T
	- a string version of box has a string value T
	- an int version of box has an int value T
- Methods inside of a template can also use `T`
```cpp
#include   <iostream>
template<class T>  
struct Box{  
 T   value;  
 void print() const { std::cout<<value<<"\n"; }  
};  
int   main(){ Box<int> bi{42}; Box<std::string>  bs{"hi"}; bi.print();   bs.print();   }
```

**Console output:**  
```
42  
hi
```


# Specialization & SFINAE → Concepts — Overview
- Defining a template class with a specific parameter type (like `int` in the bottom example) is a full specialization of a template
	- The compiler will find and use that definition exclusively for that data type.
- The one below is a primary template, that works with any type `T`
- Substitution Failure Is Not An Error (SFINAE)
```cpp
#include   <iostream>
template<class T> struct Box { static void info(){  std::cout << "generic\n"; }   };  
template<> struct Box<int>   { static void info()  { std::cout << "int\n"; } };  
int   main(){ Box<double>::info();   Box<int>::info();  }
```

**Console output:**  
```
generic  
int
```


# Class templates — full vs partial specialization
- primary templates target a generic class `T` that enables all data types
- full specialization targets a specific data type (`printer<bool>`)
- partial specialization targets a pattern (targets a generic class U, but the implementation specifically targets pointers of that generic class)
	- It targets any object, as long as it is a *pointer*
	- other parameters remain generic
```cpp
#include   <iostream>
template<class T> struct Printer{   static void  print(){   std::cout <<   "T\n"; } };  
template<> struct Printer<bool>{   static   void  print(){   std::cout <<   "bool\n"; }   };  
template<class U> struct Printer<U*>{ static   void  print(){   std::cout <<   "pointer\n";   } };  
int   main(){ Printer<int>::print();  Printer<bool>::print(); Printer<int*>::print(); }
```

**Console output:**  
```
T  
bool  
pointer
```


# Function templates — overloads vs full specialization
- In the below example, if we passed two C style strings to the generic template function
	- it will use array-to-pointer conversion, or some method that will generally be incorrect
- We must create a different less_than with the same name and parameters.
	- This is not a template function, but it *overrides* the template function in the specific case that you call less than with two C style strings.
	- This specific case uses strcmp to return the correct answer.
	- In general, you cannot use partial specialization on template *functions.*
		- either overload the template (like in the below example)
		- or provide a full specialization for the specified case
		- usually overload is better, as it naturally results in overload resolution and they are more flexible. use it when possible.
```cpp
#include   <iostream>
#include   <cstring>
template<class T> bool less_than(T a, T   b){ return  a <   b; }  
bool less_than(const char* a, const char* b) { return   std::strcmp(a,b) <   0; }  
int   main(){ std::cout   << less_than(3,4)   << "\n" <<  less_than("a","b") <<   "\n";   }
```

**Console output:**  
```
1  
1
```


# Specialization pitfalls — ambiguity & ODR
- Template definitions must follow ODR.
	- If a given set of parameters can match multiple different specializations (`int int matches both T T and T int`)
	- C++20 has tie breaking rules, but even then this is generally not safe code to write, as it's hard to tell which will be used.
- The template must be defined in a header file.
	- if it is defined in multiple .cpp files, all implementations must have the exact same definition.
```cpp
#include   <iostream>
template<class T, class U> struct  PairPrint{ static void go(){ std::cout<<"gen\n"; }  };  
template<class T> struct PairPrint<T,T>{ static  void go(){ std::cout<<"same\n"; }   };  
template<class T> struct PairPrint<T,int>{ static  void go(){ std::cout<<"int\n"; }   };  
int   main(){ PairPrint<int,int>::go(); }
```

**Console output:**  
```
same
```


# Tag dispatch vs specialization
- Tags are empty classes that are used to convey information, not hold data
	- they allow assignment of algorithms (properties of an object over values), by overloading to a tag representing the property instead of the actual object `RandomItr` tag instead of `int`
- specialization focuses on types of objects instead.
```cpp
#include   <iostream>
#include   <type_traits>
struct InputItr{}; struct RandomItr{};  
template<class Tag> void algo(Tag)  { std::cout<<"generic\n"; }  
template<> void   algo(RandomItr){   std::cout<<"fast-path\n";   }  
int   main(){ algo(InputItr{}); algo(RandomItr{}); }
```

**Console output:**  
```
generic  
fast-path
```


# Constraining templates — SFINAE / enable_if
- SFINAE essentially allows you to use errors to control template conditions.
- Prevents certain types of parameters from being used.
	- If a given parameter does not meet the conditions required, it can be set to cause a substitution failure, or some other prevention of a proper declaration.
	- Instead of crashing, it is removed from the candidates, and a different one must be selected
- std::enable_if makes the function `void` if successful, and prevents the definition from being used otherwise.
```cpp
#include   <type_traits>
#include   <iostream>
template<class T, class =  std::enable_if_t<std::is_integral_v<T>>>  
T twice(T x){ return x*2; }  
int   main(){ std::cout<< twice(5)   << "\n";  /*twice(3.5);*/   }
```

**Console output:**  
```
10
```


# Concepts (C++20) — readable constraints
- concepts are predefined constraints that can be attached to generic types `T` in the template definition
	- they do the same thing as SFINAE but are easier to read, and immediately predictable
	- they require the concepts library.
	- use `requires` (`template T requires concept<T> void func`)
	- use `auto` (`func(Concept1 auto arg1`) defined in the parameters
```cpp
#include   <concepts>
#include   <iostream>
template<std::integral T>  
T gcd(T a, T b){ while(b){   T t=a%b; a=b; b=t;   }  return a;   }  
int   main(){ std::cout<< gcd(30,18) << "\n";  /*gcd(3.2,1.5);*/ }
```

**Console output:**  
```
6
```


# CTAD — Class Template Argument Deduction
- uses -> as a deduction guide - directly says that given a value of `T`, use the boxT implementation
- C++17 and later will automatically deduce the intended type based on the arguments given at compile time
```cpp
#include   <utility>
#include   <iostream>
template<class T>  
struct Box{ T v; Box(T x):v(x){}   };  
template<class T> Box(T) ->   Box<T>;  
int   main(){ Box   b{42}; std::cout<< b.v   << "\n"; }
```

**Console output:**  
```
42
```


# Templates — compilation model & headers
- Template definitions must be visible by the time they are compiled
	- Should be in the header so that it's immediately visible at the beginning of the code execution
	- use inline for function templates
- if you see a link error, the template wasn't made visible before it was called on
```cpp
#include   <iostream>
template<class T> T add(T a,T b){   return a+b;   }  
int   main(){ std::cout<< add(2,3)   << "\n"; }
```

**Console output:**  
```
5
```


# Non type template parameters — Array<T, N>
- NTTPs let templates take constant values
	- enables policy controls directly in the type
```cpp
#include   <iostream>
template<class T, std::size_t N>  
struct Array { T data[N]{};   };  
template<class T, std::size_t N>  
void print_N(const Array<T,N>&){   std::cout <<   N <<  "\n"; }  
int   main(){  Array<int,5> a; Array<double,8>   b;  print_N(a); print_N(b);  }
```

**Console output:**  
```
5  
8
```


# Type Deduction — Overview
- template argument deduction
	- for template functions, or when guides are given
- auto
	- discards const and & (top level references)
- decltype
	- follow stricter rules and enforces type categories
```cpp
#include   <iostream>
int   main(){  
 auto a   = 42;   // deduced int  
 const int x =   7;  
 decltype(x) y   = 9;   // y is const int  
 std::cout << a << "," << y << "\n";  
}
```

**Console output:**  
```
42,9
```


# Template argument deduction — basics
- passing an array to a function template by-value (takes `T` -> creates independent copy) decays it to a pointer.
	- any top level in general will be lost (think `const`)
- if the parameter is set to a reference to the original value, it will hold.
	- the parameter must be set to a reference. if you pass a reference to a by-value template, it still won't include top level details.
```cpp
#include   <iostream>
#include   <typeinfo>
template<class T> void f(T){ std::cout   <<  typeid(T).name() << "\n"; }  
template<class T> void g(const T&){ std::cout   <<  typeid(T).name() << "&\n"; }  
int   main(){  int i=0; const int ci=0; int a[3]{};  
 f(i); f(ci); f(a); g(i); }
```

**Console output:**  
```
int  
int  
int*  
int&
```


# Forwarding references & reference collapsing
- `T&&` parameters can deduce both types (lvalues and rvalues)
	- remember that if an lvalue argument is bound to an rvalue parameter, it is still deduced as an lvalue
	- only rvalue arguments can evaluate as rvalue parameters
- x is an int& (reference to an original int) -> becomes int& parameter, lvalue
- r is a prvalue, t is an int. int + && -> temporary rvalue -> lvalue reference fails and returns rvalue
- constexpr means the value is determined at compile time and not run time
	- technically const because we immediately know what the value is before the program even runs
	- not every const is constexpr though. values can be set to const without being known at runtime.
```cpp
#include   <iostream>
#include   <type_traits>
template<class T>  
void h(T&&){  
 if constexpr (std::is_lvalue_reference_v<T>)  
 std::cout << "lvalue\n";  
 else std::cout << "rvalue\n";  
}  
int   main(){ int   x=0; h(x); h(42); }
```

**Console output:**  
```
lvalue  
rvalue
```


# decltype rules — parentheses matter
- decltype(x) explicitly takes the value of type and evaluates its type.
	- decltype(x) a = x; -> a is an int object equal to x
- decltype((x)) evaluates the expression category
	- x is an lvalue reference.
	- therefore decltype((x)) returns int&, a reference to an int value.
	- b is set to be an integer reference, so int& b = x turns b into a reference into x
- therefore, when you change b, x becomes 7.
	- but a simply copied the value of x.
```cpp
#include   <iostream>
int   main(){  
 int x = 10;  
 decltype(x) a   = x;   // a: int  
 decltype((x))   b = x;   // b: int&  
 b = 7;  
 std::cout << a << "," << x << "\n";  
}
```

**Console output:**  
```
10,7
```


# auto vs decltype(auto)
- auto always decays top level references, because it assumes copy by-value by default
- you can add references to force auto to evaluate its result as a reference, and preserve value categories
- you can also use decltype(auto)
	- decltype forces the strict declaration of top levels, including references and pointers
	- while auto still figures out the actual type of the object
	- functionally the same behaviour as auto&
- auto& will fail to bind to rvalues unless const is specified (making it read-only). avoids copies
- auto&& is a forwarding reference, that preserves lvalue/rvalue
- decltype(auto) keeps EVERYTHING.
```cpp
#include   <iostream>
int   g=1;  
int& get(){ return g;   }  
int   main(){  
 auto a   = get();   // int (copy)  
 auto& b = get();   // int&  
 decltype(auto) c = get(); // int& (keeps reference)  
 b = 5;  
 std::cout << a << "," << b << "," <<   c << "\n";  
}
```

**Console output:**  
```
1,5,5
```


# Detection idiom
- std::void_t turns a valid type expression into void if the desired property does not exist.
- SFINAE can check for nested types/members.
	- feature-detection for previous versions of C++
- each overload should be constrained with the most precise concept, and the best match should win via overload resolution.

# Template Rules
- Don't natively tempatize a class hierarchy.
- Keep dynamic and static polymorphism separate
- keep constraints over SFINAE

# Iterators & Ranges
- Iterators and ranges can be used to write generic algorithms for lazy pipelines.
- Ranges are a unified and composable way to lazily operate on sequences.
- Concepts name iterator capabilities. Algorithms want the weakest concept that works for the data, to enable more types.
- Ranges can support different types for the beginning and end (including sentinel values)
- this is good as C APIs define the end as a condition rather than an iterator.
- views::iota generates arithmetic sequences, take_while will slice till the given condition fails.
- we use slices and ranges to avoid temporary containers and control evaluation.
- std::ranges::owning_view will take ownership (views are non-owning otherwise)
- never return a view into a local container
- you can also use projectors to use comparisons between types inside of objects
- combine multiple ranges into a range of tuples with zip. make overlapping groups of consecutive elements with adjacent
- note that ranges do not update when space is reallocated. list and map/set are generally safe.
- splicing and push_back is considered safe as well.
- you can create your own iterator for special use cases
	- must have a readable/writable access, movement and comparison (with end) operator.
- you can define iterator_traits for value or difference type, etc. if not, it will rely on the member typedefs.
- you need to provide begin() / end() and correct iterator categories so standard algorithms and ranges will work. also document invalidation and ownership
- before c++ 20, you would need SFINAE, as it uses enable_if and overloads if the condition fails instead of terminating. you can now use concepts for better clarity.
- if constexpr will discard branches that are never taken at compile time. this enables code that wouldn't compile otherwise.
- constexpr specifies that a function can be potentially evaluable at runtime, if all the arguments are compile time constants. otherwise, it is evaluated at runtime.
- consteval must be evaluated at compile time. constinit ensures a variable is initialized, but maybe not confirmed.
- 