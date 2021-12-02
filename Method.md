## Method 
> A function that is define inside a class. It is called in the main if you want to use it. 

```cpp
class MyClass {        // The class
  public:              // Access specifier
    void myMethod() {  // Method/function defined inside the class
      cout << "Hello World!";
    }
};

int main() {
  MyClass myObj;     // Create an object of MyClass
  myObj.myMethod();  // Call the method
  return 0;
}
```

[Source](https://www.w3schools.com/cpp/cpp_class_methods.asp)