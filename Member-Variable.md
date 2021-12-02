## Member Variable
>   Variable in the class not inside any type of method or constructor.

```cpp
class Foo {
    int bar; // Member variable
  public:
    void setBar(const int newBar) { 
      bar = newBar;
    }
};

int main () {
  Foo rect; // Local variable

  return 0;
}
```

[Source](https://en.wikipedia.org/wiki/Member_variable#:~:text=In%20object%2Doriented%20programming%2C%20a,its%20methods%20(member%20functions).)
