## Overloading
> Allows you to define the same methods within it each other. You can have a void method that prints out different things, but the complier will chose what is appropriate. 

```cpp
#include <iostream>
using namespace std;
 
class printData {
   public:
      void print(int i) {
        cout << "Printing int: " << i << endl;
      }
      void print(double  f) {
        cout << "Printing float: " << f << endl;
      }
      void print(char* c) {
        cout << "Printing character: " << c << endl;
      }
};

int main(void) {
   printData pd;
 
   // Call print to print integer
   pd.print(5);
   
   // Call print to print float
   pd.print(500.263);
   
   // Call print to print character
   pd.print("Hello C++");
 
   return 0;
}
```
[Source](https://www.tutorialspoint.com/cplusplus/cpp_overloading.htm)