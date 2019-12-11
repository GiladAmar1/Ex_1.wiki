# [Monom](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L15)
has two variables: coefficient and power.
***
# Constructors
* [Constructor](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L31)
 Gets (double) Coefficient and  (int) Power . Power need to be positive ,  if not we get error.
* [String constructor](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L108)
Gets String constructor example '4x^2' (coefficient is 4 and power is 2)
* [Copy constructor](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L40)
Get Monom
***
# Functions
![Functions](https://user-images.githubusercontent.com/57942113/70538134-45d08c00-1b6a-11ea-9c93-5d8299454cf5.jpg)
* [get_coefficient()](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L48)

Get coefficient.
* [ get_power()](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L55)

Get power.
* [set_coefficient(double a)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L63)

Set coefficient.
* [set_power(int p)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L71)

Set power.
* [Monom derivative()](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L81)

This method returns the derivative monom of this.
* [double f(double x) ](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L89)

The function get value and return a solve of the monom.
* [boolean isZero()](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L100)

Check if Monom is zero.
* [add(Monom m)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L130)

Add m Monom with the same power to my Monom.
* [multipy(Monom d)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L145)

Multiply d with my Monom.
* [String toString()](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L159)

Print my Monom.
* [monoPositive(String d)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L175)

The function get positive Monom and restart the Monom.
* [parsePower(String a)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L204)

The function restart the power.
* [equals(Monom m)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L213)

Check if Monom m equals to my Monom.
* [function copy()](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L225)

Deep copy Monom.
* [function initFromString(String s)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Monom.java#L219)

Get String and return function.
