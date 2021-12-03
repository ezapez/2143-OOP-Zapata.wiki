## Abstraction
> To define this to a non-programmer lets think about how we use a social media app like twitter.
> For example, regular users on the app are allowed to tweet, dm, and view other functions the app allows to be seen for the user. 
> However the user does not know how each function they are using works. 
> This is basically what abstraction is it allows the essential information to be viewed, but hides the irrelevant details from the user.

><img src =https://www.sitesbay.com/cpp/images/real-life-example-of-abstraction-in-cpp.png>

***

```cpp
class implementAbstraction
{
    private:
        int a, b;
  
    public:
      
        // method to set values of 
        // private members
        void set(int x, int y)
        {
            a = x;
            b = y;
        }
          
        void display()
        {
            cout<<"a = " <<a << endl;
            cout<<"b = " << b << endl;
        }
};

```


[Source](https://www.geeksforgeeks.org/abstraction-in-c/#:~:text=Abstraction%20means%20displaying%20only%20essential,the%20background%20details%20or%20implementation.)