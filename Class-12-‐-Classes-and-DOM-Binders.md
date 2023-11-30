# Part1
More on Classes

```javascript
// Declare a class typically with a capitalize name. They may or may not extends a previous, inheriting al their properties.

class ClassName extends AnotherClass(){

  // the contructor creates an object (or instantiates the class)
  constructor(prop1 = "default1", prop2 = [], ...){

     // if the class extends another, you may call the super() method to evoke the original constructor
     super(prop1);
     
     // use *this* to refer to the object create and access or set up props and methods
     this.prop1 = prop1;
     for(let p2 pf prop2){
       this.someMethod(p2));
     }
  }

  // classes may have methods declared after the contructor
  someMethod(prop){
    ...
  }

  // classes may also have setters and getters for properties
  set aVariable(value){
    console.log(`This aVariable has been set to:${value}`);
    this.someOtherMethod();
    this._aVariable = this.aVariable;
  }

  get aVariable(){
    console.log('This aVariable has been retrieved');
    this.someOtherMethod();
    return this._aVariable;
  }

  // classes can only have static methods and constants which do not belong to the instantiated object but to the class
  static A_CONSTANT = "Some value that doesn't change";

  static A_Method(){
     console.log(ClassName.A_CONSTANT);
     ...
     /// static methods can only access static props of the class, not props of an instance
  }

}
```

# Part 2
DOM Binders

## Assignments
* Work on your logs
* Work on you finals
* Get office hoours with Lenin or Ruby