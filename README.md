# tfg-superconductors

Code used for the numerical analysis of my Bachelor's thesis in Physics at the Universitat de València.

**Title:** Room-temperature superconductors?

**Author:** Javier Cabrera Torres.

**Supervisor:** Daniel Jorge Errandonea Ponce.

![BCS gap versus temperature](Gap_ecuation.png)

## Contents

- `bcs_gap.py`: Numerical solution of the BCS gap equation at finite temperature using the bisection method (Python, SciPy). It compares the result with the analytic approximation near Tc and saves the plot.
- `penetracion_campo.m`: Visualization of how the electromagnetic field decays inside a rectangular superconducting wire (MATLAB).

## Requirements

- Python 3 with NumPy, SciPy and Matplotlib (for bcs_gap.py). Run it with `python bcs_gap.py`.
- MATLAB (for penetracion_campo.m).

---

# Español

Código utilizado para el análisis numérico de mi Trabajo de Fin de Grado en Física en la Universitat de València.

**Título:** ¿Superconductores a temperatura ambiente?

**Autor:** Javier Cabrera Torres.

**Tutor:** Daniel Jorge Errandonea Ponce.

## Contenido

- `bcs_gap.py`: Resolución numérica de la ecuación del gap BCS a temperatura finita mediante el método de bisección (Python, SciPy).
- `penetracion_campo.m`: Visualización del decaimiento del campo electromagnético en un cable superconductor rectangular (MATLAB).

## Requisitos

- Python 3 con NumPy, SciPy y Matplotlib (para el script de bcs_gap).
- MATLAB (para el script de penetración de campos).

## License

[MIT](LICENSE)
