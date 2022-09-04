# HelloWorld for Java 11, version 1.00.01-delta(rc)-Hola

(Semantic version 1.0.1-rc-Java)

Released 31 August 2022.

HelloWorld for Java, including subpackages _TextUI, version 1.01.01-delta(rc)-Model T_ and _QuadraticFormula, version 1.00.00-delta(rc)-Thales of Miletis_. Has iteration test (simple for loop counting from 0 to 9) and recursion test (simple method that passes n - 1 to itself until n == 0). After this, it asks the user for coefficients to a quadratic equation (a must not be 0, or it will display a message and ask again), then computes the solutions using the quadratic formula. There are 3 possibilities: 2 real solutions that are different, 2 real solutions that are identical, or two complex solutions that are conjugates of one another. These solutions are displayed and the program ends.

# HelloWorld for Java 11, version 1.00.02-delta(rc)-Hola

(Semantic version v1.0.2-rc-Java)

Released 03-04 September 2022.

![Screenshot_20220903-192410_JStudio](https://user-images.githubusercontent.com/36542298/188300510-79daca24-e39b-4f8e-9a7e-a22ba6d12ec7.jpg)

HelloWorld for Java, including subpackages TextUI, version 1.01.01-delta(rc)-Model T and QuadraticFormula, version 1.00.01-delta(rc)-Thales of Miletis. Has iteration test (simple for loop counting from 0 to 9) and recursion test (simple method that passes n - 1 to itself until n == 0). After this, it asks the user for coefficients to a quadratic equation (a must not be 0, or it will display a message and ask again), then computes the solutions using the quadratic formula. There are 3 possibilities: 2 real solutions that are different, 2 real solutions that are identical, or two complex solutions that are conjugates of one another. These solutions are displayed and the program ends.

The previous version had an error where it was comparing b to the square root of 4ac, whereas it should have been comparing the absolute value of b, abs(b), to sqrt(4ac). This algorithm is basically a variant of calculating the discriminant, b² - 4ac, and comparing it to 0 to determine the types of solutions that will come out of the quadratic formula. The error has been corrected.