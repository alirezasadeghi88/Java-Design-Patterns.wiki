# CHAPTER 1:Introduction to Design Patterns

---

## 1.2 What are Design Patterns!

-  But there are some set of solutions already written by some of the advanced
and experienced developers while facing and solving similar designing problems. These solutions are known as Design Patterns.
In general, a pattern has four essential elements:
• Pattern name, is used to provide a single and meaningful name to the pattern which defines a design problem and a solution
for it. Naming a design pattern helps itself to be referred to others easily. It also becomes easy to provide documentation for
and the right vocabulary word makes it easier to think about the design.

   • The problem describes when to apply the pattern. It explains the problem and its context. It might describe specific design
   problems such as how to represent algorithms as objects. It might describe a class or object structures that are symptomatic of
   an inflexible design. Sometimes the problem will include a list of conditions that must be met before it makes sense to apply
   the pattern.

   • The solution describes the elements that make up the design, their relationships, responsibilities, and collaborations. The
   solution is not the complete code, but it works as a template which can be fulfilled with code. Instead, the pattern provides an
   abstract description of a design problem and how a general arrangement of elements (classes and objects in our case) solves it.

   • The results and consequences of applying the pattern. The consequences for software often concern space and time trade
   offs. They may address language and implementation issues as well. Since reuse is often a factor in object-oriented design, the
   consequences of a pattern include its impact on a system’s flexibility, extensibility, or portability. Listing these consequences
   explicitly helps you understand and evaluate them.

---

## 1.3 Why use them

- Flexibility: Using design patterns your code becomes flexible. It helps to provide the correct level of abstraction due to which
objects become loosely coupled to each other which makes your code easy to change.
Reusability: Loosely coupled and cohesive objects and classes can make your code more reusable. This kind of code becomes
easy to be tested as compared to the highly coupled code.
Shared Vocabulary: Shared vocabulary makes it easy to share your code and thought with other team members. It creates more
understanding between the team members related to the code.
Capture best practices: Design patterns capture solutions which have been successfully applied to problems. By learning these
patterns and the related problem, an inexperienced developer learns a lot about software design.
Design patterns make it easier to reuse successful designs and architectures.

---

## 1.4 How to select and use one

- There are a number of design patterns to choose from; to choose one, you must have good knowledge of each one of them. There
are many design patterns which look very similar to one another. They solve almost a similar type of design problem and also
have similar implementation. One must have a very deep understanding of them in order to implement the correct design pattern
for the specific design problem.
First, you need to identify the kind of design problem you are facing. A design problem can be categorized into creational,
structural, or behavioral. 

---

## 1.5 Categorization of patterns

- Design patterns can be categorized in the following categories:

    • Creational patterns

    • Structural patterns

    • Behavior patterns

### 1.5.1 Creational patterns

- Creational design patterns are used to design the instantiation process of objects. The creational pattern uses the inheritance to
vary the object creation.
There are two recurring themes in these patterns. First, they all encapsulate knowledge about which concrete classes the system
uses. Second, they hide how instances of these classes are created and put together. All the system at large knows about the
objects is their interfaces as defined by abstract classes. Consequently, the creational patterns give you a lot of flexibility in what
gets created, who creates it, how it gets created, and when.
There can be some cases when two or more patterns looks fit as a solution to a problem. At other times, the two patterns
complement each other for example; Builder can be used with other pattern to implements which components to get built.

### 1.5.2 Structural patterns

- Structural patterns are concerned with how classes and objects are composed to form larger structures. Structural class patterns
use inheritance to compose interfaces or implementations. As a simple example, consider how multiple inheritance mixes two or
more classes into one. The result is a class that combines the properties of its parent classes. This pattern is particularly useful
for making independently developed class libraries work together.
Rather than composing interfaces or implementations, structural object patterns describe ways to compose objects to realize new
functionality. The added flexibility of object composition comes from the ability to change the composition at run-time, which
is impossible with static class composition.

### 1.5.3 Behavior patterns

- Behavioral patterns are concerned with algorithms and the assignment of responsibilities between objects. Behavioral patterns
describe not just patterns of objects or classes but also the patterns of communication between them. These patterns characterize
complex control flow that’s difficult to follow at run-time. They shift your focus away from flow of control to let you concentrate
just on the way objects are interconnected.

---

<img width="667" height="198" alt="image" src="https://github.com/user-attachments/assets/11a226b2-1c37-458e-b34a-f6610d44ec97" />

---

