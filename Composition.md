## Composition
> Basic term is building complex objects from smaller ones 
> The main use in c++ is to make it more easier and simple to input complex classes in our class.

***
![complex to simple](https://romax.co.uk/wp-content/uploads/2020/01/making-simple-880x560.jpg)


```
class Fraction
{
private:
	int m_numerator;
	int m_denominator;

public:
	Fraction(int numerator=0, int denominator=1)
		: m_numerator{ numerator }, m_denominator{ denominator }
	{
		// We put reduce() in the constructor to ensure any fractions we make get reduced!
		// Since all of the overloaded operators create new Fractions, we can guarantee this will get called here
		reduce();
	}
};

```

[Source](https://www.learncpp.com/cpp-tutorial/composition/)