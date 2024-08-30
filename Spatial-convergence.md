# Spatial convergence

To evaluate formal spatial convergence of the scheme, we assign

```math
f \left( x, y \right)
=
\sin \left( \frac{2 \pi x}{L_x} \right)
\sin \left( \frac{2 \pi y}{L_y} \right)
```

for each scalar field ($u_x$, $u_y$, and $p$), and compare the resulting field with the analytical solution.

For instance, 

```math
-u_x \partial u_x / \partial x
```

with $u_x$ being the above sinusoidal function is

```math
- \frac{2 \pi}{L_x}
\cos \left( \frac{2 \pi x}{L_x} \right)
\sin \left( \frac{2 \pi y}{L_y} \right)
```

in theory, with which the numerical result obtained by a finite-difference scheme is compared.

Since we adopt the second-order accurate schemes in space, second-order convergence is expected for all lines.

## Discrete terms used to update x velocity

See [src/integrate/predict/compute_dux](https://github.com/NaokiHori/NS-Sandbox/blob/main/src/integrate/predict/compute_dux).

- `advx`: $-u_x \partial u_x / \partial x$
- `advy`: $-u_y \partial u_x / \partial y$
- `difx`: $\partial^2 u_x / \partial x^2$
- `dify`: $\partial^2 u_x / \partial y^2$
- `pres`: $-\partial p / \partial x$

<img src="https://raw.githubusercontent.com/NaokiHori/NS-Sandbox/artifacts/artifacts/spatial_convergence/compute_dux.png" width="50%" />

## Discrete terms used to update y velocity

See [src/integrate/predict/compute_duy](https://github.com/NaokiHori/NS-Sandbox/blob/main/src/integrate/predict/compute_duy).

- `advx`: $-u_x \partial u_y / \partial x$
- `advy`: $-u_y \partial u_y / \partial y$
- `difx`: $\partial^2 u_y / \partial x^2$
- `dify`: $\partial^2 u_y / \partial y^2$
- `pres`: $-\partial p / \partial y$

<img src="https://raw.githubusercontent.com/NaokiHori/NS-Sandbox/artifacts/artifacts/spatial_convergence/compute_duy.png" width="50%" />
