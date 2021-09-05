# For Quadratics

~~~
from extramaths import quadsolver

value1, value2 = quadsolver.quadraticsolver(a, b, c)

print(value1)
print(value2)
~~~

For the equation: 6x^2 + 11x - 35 = 0, the input would be:

~~~
value1, value2 = quadsolver.quadraticsolver(6, 11, -35)
~~~

The output of value1 and value2 would be:
~~~
1.6666666666666667
-3.5
~~~

# For Areas of 2D Shapes

~~~
from extramaths import areasolver
~~~

## Square

~~~
area_of_square = areasolver.area_square(length)

print(area_of_square)
~~~

If the length of the sides is 2, then the input would be:

~~~
area_of_square = areasolver.area_square(2)
~~~

The output would be:

~~~
4
~~~

## Rectangle

~~~
areasolver.area_rect(height, width)
~~~
If the height and width of the rectangle are 2 and 4 respectively, then

heigth = 2

width = 4

The output would be 