## Delegation / Differential Inheritance
   * A delegate prototype is an object that serves as a base for another object. When you inherit from a delegate 
     prototype, the new object gets a reference to the prototype.
   * When you try to access a property on the new object, it checks the object’s own properties first. If it 
     doesn’t find it there, it checks the `[[Prototype]]`, and so on up the prototype chain until it gets back to 
     `Object.prototype`, which is the root delegate for most objects.

## Concatenative Inheritance / Cloning / Mixins
  *  Concatenative inheritance is the process of copying the properties from one object to another, without 
     retaining a reference between the two objects. It relies on JavaScript’s dynamic object extension feature.
  *  Cloning is a great way to store default state for objects: This process is commonly achieved using 
     `Object.assign()`. Prior to ES6, it was common to use similar `.extend()` methods from Lodash, Underscore, or 
     jQuery.

## Functional Inheritance
   * Coined by Douglas Crockford in “JavaScript: The Good Parts”. Functional inheritance makes use of a factory 
     function, and then tacks on new properties using concatenative inheritance.
   * Functions created for the purpose of extending existing objects are commonly referred to as functional 
     mixins. The primary advantage of using functions for extension is that it allows you to use the function 
     closure to encapsulate private data. In other words, you can enforce private state.
   * It’s a bit awkward to hang the attributes on a public property where a user could set or get them without 
     calling the proper methods. What we really want to do is hide the attributes in a private closure 

## Composition Over Class Inheritance
   * Class inheritance creates is-a relationships with restrictive taxonomies, all of which are eventually wrong 
     for new use-cases. But it turns out, we usually employ inheritance for has-a, uses-a, or can-do 
     relationships.
   * Composition is more like a guitar effects pedalboard. Want something that can do delay, subtle distortion, 
     and a robot voice? No problem! Just plug them all in:
