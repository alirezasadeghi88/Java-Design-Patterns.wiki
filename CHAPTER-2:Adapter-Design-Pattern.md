# CHAPTER 2:Adapter Design Pattern

---

## Adapter 

- Sometimes, there could be a scenario when two objects don’t fit together, as they should in-order to get the work done. This
situation could arise when we are trying to integrate a legacy code with a new code, or when changing a 3rd party API in the
code. This is due to incompatible interfaces of the two objects which do not fit together.
The Adapter pattern lets you to adapt what an object or a class exposes to what another object or class expects. It converts
the interface of a class into another interface the client expects. It lets classes work together that couldn’t otherwise because of
incompatible interfaces. It allows to fix the interface between the objects and the classes without modifying the objects and the
classes directly.An adapter uses composition to store the object it is supposed to adapt, and when the adapter’s methods are called, it translates
those calls into something the adapted object can understand and passes the calls on to the adapted object. The code that calls the
adapter never needs to know that it’s not dealing with the kind of object it thinks it is, but an adapted object instead.

<img width="618" height="253" alt="image" src="https://github.com/user-attachments/assets/31adcf7d-261e-40b4-89fb-91969f867a3a" />

---

## Class Adapter

- There are two types of adapters, the object adapter, and the class adapter. So far, we have seen the example of the object adapter
which use object’s composition, whereas, the class adapter relies on multiple inheritance to adapt one interface to another. As
Java does not support multiple inheritance, we cannot show you an example of multiple inheritance, but you can keep this in
mind and may implement it in one of your favorite Object Oriented Language like c++ which supports multiple inheritance.
To implement a class adapter, an adapter would inherit publicly from Target and privately from Adaptee. As the result, adapter
would be a subtype of Target, but not for Adaptee.

<img width="564" height="242" alt="image" src="https://github.com/user-attachments/assets/9127ed9e-d2fd-4f8c-ad3e-a7c35f512a2b" />

---

## When to use Adapter Pattern

- The Adapter pattern should be used when: 

    • There is an existing class, and its interface does not match the one you need.

    • You want to create a reusable class that cooperates with unrelated or unforeseen classes, that is, classes that don’t necessarily
    have compatible interfaces.

    • There are several existing subclasses to be use, but it’s impractical to adapt their interface by subclassing every one. An object
    adapter can adapt the interface of its parent class.