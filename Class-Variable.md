## Class Variable 
> A class variable is any type of variable that is declared within the class 
> Main ones are Static Variable, instance variable, and local variable.

***
 
><img src=https://media.geeksforgeeks.org/wp-content/cdn-uploads/20191113121956/TypesofVariableInC.png>


```
struct Request {

    static int count;
    int number;

    Requestobject() {
        number = count; // modifies the instance variable "this->number"
        ++count; // modifies the class variable "Request::count"
    }

};

int Request::count = 0;

```


[Source](https://en.wikipedia.org/wiki/Class_variable)