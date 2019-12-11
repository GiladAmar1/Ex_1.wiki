This class represents a Polynom with add, multiply functionality, Riemann's Integral ,Finding a numerical value between two values (currently support root only f(x)=0) and Derivative. 
***
# [Polynom](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L17)

Create LinkedList of Monoms.
***
# Constructors
* [Polynom()](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L24)

empty polynom Constructor.
* [Polynom(String s)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L32)

init a Polynom from a String such as: 
{"x", "3+1.4X^3-34x", "(2x^2-4)*(-1.2x-7.1)", "(3-3.4x+1)*((3.1x-1.2)-(3X^2-3.1))"} 
s: is a string represents a Polynom
***
# Functions
![Functions](https://user-images.githubusercontent.com/57942113/70538134-45d08c00-1b6a-11ea-9c93-5d8299454cf5.jpg)
![Functions](https://user-images.githubusercontent.com/57942113/70538134-45d08c00-1b6a-11ea-9c93-5d8299454cf5.jpg)
* [String deleteSpace(String s)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L49)

Delte space.
* [double f(double x)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L62)

The function get value and solve this polynom with this value.
* [add(Polynom_able p1)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L78)

Add p1 polynom to this polynom.
* [add(Monom m1)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L91)

Add monom to this polynom.
* [substract(Polynom_able p1)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L119)

Substract p1  from this polynom.
* [multiply(Polynom_able p1)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L131)

Multiply p1 with this polynom.
* [boolean equals (Object p1)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L150)

Check if p1 is logically equals to this polynom.
* [boolean isZero()](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L166)

Check if this polynom is the Zero Polynom.
* [double root(double x0, double x1, double eps)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L184)

 starting range ,x1 end range ,eps step positive value

return the value that solve f(x)=0
* [Polynom_able copy()](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L205)

Create deep polynom of this polynom.
* [Polynom_able derivative()](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L220)

Calculates the derivative of the given function.
* [double area(double x0, double x1, double eps)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L241)

Compute a Riman's integral from x0 to x1 in eps steps.
* [Iterator<Monom> iteretor()](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L260)

Iterator for this LinkList.
* [multiply(Monom m1)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L268)

Multiply monom m1 with this polynom.
* [String toString()](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L278) 

print this polynom
* [function initFromString(String s)](https://github.com/GiladAmar1/Ex_1/blob/888c6fa2d69f4f8eab92e7d9187f3ae4571ae08a/src/myMath/Polynom.java#L290)

Get string and return function.