### 📜 README.md

### Burgers' Equation Solver

This project provides a Python-based solver for the **1D viscous Burgers' equation** using two different numerical methods: **Explicit and Implicit finite-difference schemes**. The code also includes an implementation to solve the **exact solution** for comparison. The simulation visualizes the propagation of a shock wave over time, demonstrating the behavior of the equation.

-----

### 🚀 Getting Started

To run this project, you need Python installed along with the following libraries:

  * **NumPy:** For numerical operations and array manipulation.
  * **SymPy:** For symbolic mathematics, used to derive the exact solution.
  * **Matplotlib:** For plotting and animating the results.

You can install these libraries using pip:

```bash
pip install numpy sympy matplotlib
```

-----

### ⚙️ Code Description

#### 1\. Explicit Method

The `explicit_burgers` function implements the **explicit finite-difference scheme**. This method calculates the solution at a new time step (`u_new[i]`) based on the known values from the current time step (`u`). It is straightforward to implement but can be conditionally stable, meaning the time step (`dt`) must be small enough to ensure a stable solution.

The core equation for the explicit method is:

$$u_{i}^{n+1} = u_{i}^{n} - \frac{dt}{dx} \frac{(u_{i+1}^{n})^2 - (u_{i-1}^{n})^2}{4} + \frac{dt}{Re \cdot dx^2} (u_{i+1}^{n} - 2u_{i}^{n} + u_{i-1}^{n})$$

#### 2\. Implicit Method

The `implicit_burgers` function uses an **implicit finite-difference scheme**, which is more stable than the explicit method. This method solves a system of linear equations at each time step. The project uses the **TDMA (Tridiagonal Matrix Algorithm)**, also known as the Thomas algorithm, to efficiently solve this system. The `tdma` function is a helper function for this purpose.

The implicit formulation of the Burgers' equation results in a linear system `AX = B`, where the matrix `A` is tridiagonal, allowing for a fast solution using TDMA.

#### 3\. Exact Solution

The `exact` function computes the **analytical (exact) solution** of the viscous Burgers' equation for a given time (`t`) and Reynolds number (`Re`). This is done using **symbolic integration** in `SymPy`. The function plots the exact solution, providing a benchmark to validate the numerical methods.

-----

### ▶️ How to Run

1.  Save the code as `test_burger.py`.
2.  Run the script from your terminal:

<!-- end list -->

```bash
python test_burger.py
```

3.  The program will first ask for `t` and `Re` values to plot the exact solution.
4.  After the exact solution plot is displayed and closed, an animated plot will show the shock wave propagation calculated by both the explicit and implicit numerical methods. This animation runs for `nt` time steps, showing the results side-by-side.

-----

### 📝 Key Parameters

The following parameters can be adjusted at the beginning of the script to modify the simulation:

  * `nx`: Number of spatial grid points.
  * `nt`: Number of time steps.
  * `re`: Reynolds number, which controls the viscosity. Lower values mean higher viscosity.
  * `x_max`: The maximum extent of the spatial domain.
  * `dt`: Time step size.

### 🖼️ Example Output

-----

### 🧑‍💻 Contributing

Contributions are welcome\! If you find any issues or have suggestions for improvements, please open an issue or submit a pull request.