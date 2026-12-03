# tfg-superconductors

**English** · [Español](#español)

Code used for the numerical analysis in my Bachelor's thesis in Physics at the Universitat de València, *Room-Temperature Superconductors?* (graded 9/10), supervised by Prof. Daniel Jorge Errandonea Ponce.

![BCS gap versus temperature](figures/bcs_gap.png)

*Numerical solution of the finite-temperature BCS gap equation (red) compared with the analytic approximation Δ(T)/Δ(0) ≈ 1.74 √(1 − T/Tc) near Tc (blue, dashed).*

## Contents

| File | What it does | Language |
| --- | --- | --- |
| `bcs_gap.py` | Solves the finite-temperature BCS gap equation in reduced variables, using bisection to find the root and numerical integration (SciPy `quad`) at each step. Saves the plot above as `bcs_gap.png` and `bcs_gap.pdf`. | Python |
| `penetracion_campo.m` | Plots how an external field decays inside a rectangular superconducting wire, F(x) = F₀ cosh(x/λ) / cosh(a/λ), showing the London penetration depth λ. | MATLAB |

## How to run

```bash
pip install numpy scipy matplotlib
python bcs_gap.py
```

For the MATLAB script, open `penetracion_campo.m` in MATLAB and run it.

---

## Español

Código utilizado para el análisis numérico de mi Trabajo de Fin de Grado en Física en la Universitat de València.

**Título:** ¿Superconductores a temperatura ambiente?

**Autor:** Javier Cabrera Torres.

**Tutor:** Daniel Jorge Errandonea Ponce.

### Contenido

- `bcs_gap.py`: Resolución numérica de la ecuación del gap BCS a temperatura finita mediante el método de bisección (Python, SciPy).
- `penetracion_campo.m`: Visualización del decaimiento del campo electromagnético en un cable superconductor rectangular (MATLAB).

### Requisitos

- Python 3 con NumPy, SciPy y Matplotlib (para el script de bcs_gap).
- MATLAB (para el script de penetración de campos).

## License

[MIT](LICENSE)
