## Friend
>Are functions of a class define outside the scope of it. Which have the right to access all the
> private and protected members of the class.

***

![https://previews.123rf.com/images/cienpies/cienpies1808/cienpies180800163/111920050-happy-friendship-day-greeting-card-friends-doing-high-five-for-special-event-celebration-in-simple-s.jpg](Friends)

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

