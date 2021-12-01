## Friend
>Are functions of a class define outside the scope of it. Which have the right to access all the
> private and protected members of the class.

***

![friends](https://captainjaq.files.wordpress.com/2021/05/signs-of-a-strong-friendship-1.jpg?w=330&h=440)

***
```
class A{
private:
public:
friend class B // B can access A's Private's
};


class B{
public:
};
```

