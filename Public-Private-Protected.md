## Public/Private/Protected
> Public: c++ class protection that allows any access to its methods and member variables 
> Private: Restricted access doesn't  allow outside things to access its  things
> Protected: Like private just a little less strict 

***


***
```cpp
class MyClass {
  public:    // Public access specifier
    int x;   // Public attribute
  private:   // Private access specifier
    int y;   // Private attribute
};

int main() {
  MyClass myObj;
  myObj.x = 25;  // Allowed (public)
  myObj.y = 50;  // Not allowed (private)
  return 0;
}
```