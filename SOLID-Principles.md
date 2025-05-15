
The SOLID principles are a time-tested rubric for creating quality software.

But in a world of **multi-paradigm programming** and **cloud computing**, do they still hold up?

SOLID was proposed as a way to think specifically about the quality of object-oriented (OO) programming. As a whole, SOLID principles make arguments for how code should be split up, which parts should be internal or exposed, and how code should use other code.

### What has changed?

In the early 2000s Java and C+ plus were king. Since then, the changes in the software industry have been profound. A few notable ones:

1. **Dynamically typed languages** such as Python, Ruby and especially JavaScript have become just as popular as Java - overtaking it in some industries and types of companies. 
2. **Non-object-oriented paradigms**, most notably functional programming (FP), are also common in these new languages. Even Java itself introduced lambdas. Techniques such as a **metaprogramming** (adding and changing methods and features of objects) have gained popularity as well. There are also "softer" OO flavors, such as Go (GoLang), which has static typing but not inheritance. All this means that classes and inheritance are less important in modern software than in the past.
3. open source software has proliferated.
Where is earlier the most common practice would be to write close source compiled software to be used by custo nowadays? It's much more common for your dependencies to be open source.
Because of this the kind of logic and data hiding that used to be imperative when writing a library is no longer as important.
Micro services and software as a service exploded onto the scene rather than applying an application as a big executable that links all dependence is together it's much more common to deploy a small service that talks to other services either your own or powered by a third-party. Taken as a whole many of the things that sold really cared about such as classes and the interfaces data hiding and polymorphism – are no longer things that programmers deal with every day.
What hasn't changed.
The industry is different in many ways now but there are some things that haven't changed and likely want
This include:
1.code is written and modified by people.
Code is written once and modified many many times.
There will always be need for well documented code, particularly well documented API S, whether internal or external.
2.
Code is or into modules.
In some languages, there are classes.
In others, they may be individual source fails.
In JavaScript, they may be exported objects.
Regardless, they exist some way of separating and organising code into distinct, bounded units.
Therefore, there will always be a need to decide how best to group called together.
3.
Code can be internal or external. Some code is written to be used by yourself for your team.
Other code is written to be used by other teams or even by external customers through APA.
This means there needs to be some way to decide what code is visible and what is hidden modern solid.

In the following sections, I will restate each of the five so the principles in a more general statement that can apply to OO, FP, or multi paradigm programming and provide examples.
In many cases this principles can even apply to whole services or systems.
Note that I will use the world "" module in the following paragraphs to refer to a grouping of code.
This would be a class, a module, a file, et cetera.
Single responsibility principle.
Original definition: "there should never be more than one reason for a class to change."
If you write a class with many concerns, or "reasons to change", then you need to change the same code whenever any of this concerns has to change that.
This increases the likelihood that the change to one feature will accidentally break a different feature.
As an example here's a Franken – class that should never make it to production: class class.
New definition: space "each module should do one thing and do it well on ".
The principal is closely related to the topic of high cohesion.
Essentially your coach should not make multiple roles or purposes together.
Here's a functional programming version of the same example using JavaScript: con con con export import.
This could also apply in micro service design:, If you have a single service that handles all three of this functions, it's trying to do too much.
Close principal.
Original principle: "software entities should be open for extension, but closed for modification".
This is part of the design of languages like Java – you can create classes and extend them by creating a sub class, but you can't modify the original class.
One reason for making things "opened for extension" is to limit the dependency on the author of the class– if you need to change to the class, you'd constantly need to ask the original author to change it for you, or you'd need to dive into it to change it yourself.
What's more, the class would start to incorporate many different concerns, which breaks the single responsibility principle.
The reason for closing classes for modification is that we may not trust any and all downstream consumers to understand older "private" code we used to get our feature working, and we want to protect it from unskilled hands.
Class.
New definition: "you should be able to use and add to module without rewriting it ".
This comes for free in object oriented land in functional programming world. Your code has to define explicit "hook points" to allow modification.
Here's an example we're not only before and after hooks are allowed, but even the base behaviour can be overwritten bypassing a function to your function.
Library code calling code
List Cove substitution principle.
Original definition: FS is a subtitle sub type of tea, then object of type tea may be replaced with objects of type S without altering any of the desirable properties of the program: ".space
This is a basic attribute of object oriented languages.
It means that you should be able to use any sub class in a place of their parent class.
This allows for confidence in your contract you can safely depend on any object that is a type of T to continue to behave like a T.
Here it is in practice: class vehicle, class bicycle extends a vehicle, calling code, public static, public, bicycle, system tire cost bicycle.
New definition: "you should be able to substitute one thing for another if those things are declared to behave the same way ".
In dynamic languages, the importance thing is to take from this is that if your program "promises" to do something such as implement an interface or a function, you need to keep your promise and not surprise your clients.
Many dynamic languages use duct typing to accomplish this.
Essentially, your function either formally or informally declares that it expected input to behave a particular way and proceeds on that assumption.
Here's an example using Ruby:
In this case, the function doesn't care what type in input is only that it has a 2S function that behaves the way all to as functions are supposed to behave, it turns the input into a string.
Many dynamic languages don't have a way to force this behaviour, so this becomes more of discipline issue than a formal technique.


### What hasn't changed?

### Modern SOLID

### Single responsibility principle

### Open-closed principle

### Liskov substitution principle

### Interface segregation principle

### Dependency inversion principle

### Conclusion