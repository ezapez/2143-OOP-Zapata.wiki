## Instance Variables
>Are variables inside a class, but outside a constructor and are not to be confused with a member variable. They are non-static and accessible to all methods,constructors in that class. 

***

```
cpp

struct Request {

    static int count1; // variable name is not important
    int number;

    Request() {
        number = count1; // modifies the instance variable "this->number"
        ++count1; // modifies the class variable "Request::count1"
    }

};

int Request::count1 = 0;
```

[Source](https://en.wikipedia.org/wiki/Instance_variable)