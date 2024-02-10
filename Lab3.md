# Background:
## describe ODE
An ODE is an ordinary differential equation, which is a differential equation that is only dependent on a single independent variable. EX: DY/DX =x
## Taylor Expansion
A Taylor Expansion is a way to approximate a function as a polynomial with an infinite number of terms. It is as follows, $f ( x ) = f ( a ) f ′ ( a ) 1 ! ( x − a ) + f ” ( a ) 2 !$

## Euler method
The Euler method is a method of solving differential equations which calculates the tangent line for many values of the differential equation and creates an array of points which accurately depicts the real unknown curve of the differential equation. When plotted the amount of error between the real curve and the Euler curve is usually low, and can be decreased by increasing the amount of steps.

## Analytic Solution
The Accuracy of the result directly correlates to the amount of time steps. Not to say that the result will not be accurate with less time steps. The more time steps we include the more individual values the tangent line will be calculated for and the more defined our curve will be.

## Effect Of Time Step
Depending on the scenario, make the timestep a value that seems uncalculatable by the human eye, but could be measured by an instrument. For example the time step of 0.1 second we used is a perfect sweet spot since to us, the values provided back when calculating still make reasonable sense to us, but could never be calculated without a tool.