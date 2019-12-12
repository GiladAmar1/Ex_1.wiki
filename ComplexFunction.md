# [ComplexFunction](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L5)

Have 3 variables. function left that can contain Polynom,monom or complexFunction. function right. Operation op , operation is an enum that contains: Plus, Times, Divid, Max, Min, Comp , None and Error.
***
# Constructors
* [ComplexFunction()](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L14)

Empty constructor.
* [ComplexFunction(function left)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L19)
 
Get function left.
* [ComplexFunction( Operation op, function left,function right)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L25)

Get Operation ,left function and function right.
* [ComplexFunction(String s,function left,function right)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L31)

Get String ,left function and function right.
***
# Functions
![Functions](https://user-images.githubusercontent.com/57942113/70538134-45d08c00-1b6a-11ea-9c93-5d8299454cf5.jpg)
![Functions](https://user-images.githubusercontent.com/57942113/70538134-45d08c00-1b6a-11ea-9c93-5d8299454cf5.jpg)
* [Operation getOpFromString(String op)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L68)

Function for determining operation.
* [function initFromString(String s)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L96)

Build new complex function from String.
* [String deleteSpace(String s)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L125)

The function delet oll the space from the String.
* [function copy()](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L136)

Deep copy of complexfunctoin.
* [public void plus(function f1)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L142)

Connects between left function and right function.
* [mul(function f1)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L157)

Multiply between left function and right function.
* [div(function f1) ](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L173)

Derivative between left function and right function.
*[max(function f1)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L189)


Calculates by value and returns the function with the maximum value.
* [min(function f1)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L204)

Calculates by value and returns the function with the minimum value.
* [comp(function f1)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L219)

* [function left()](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L234)

Return left.
* [function right()](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L240)

Return right.
* [Operation getOp() ](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L245)

Return Operation.
*[double f(double x)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L250)

Calculating with value left function , right function and after it use Operation.

* [String toString()](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/ComplexFunction.java#L289)

print the ComplexFinction.