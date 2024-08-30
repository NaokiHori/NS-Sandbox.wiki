# Discrete terms used to update x velocity

See [src/integrate/predict/compute_dux](https://github.com/NaokiHori/NS-Sandbox/blob/main/src/integrate/predict/compute_dux).

- `advx`: $-u_x \partial u_x / \partial x$
- `advy`: $-u_y \partial u_x / \partial y$
- `difx`: $\partial^2 u_x / \partial x^2$
- `dify`: $\partial^2 u_x / \partial y^2$
- `pres`: $-\partial p / \partial x$

<img src="https://raw.githubusercontent.com/NaokiHori/NS-Sandbox/artifacts/artifacts/spatial_convergence/compute_dux.png" width="50%" />

# Discrete terms used to update y velocity

See [src/integrate/predict/compute_duy](https://github.com/NaokiHori/NS-Sandbox/blob/main/src/integrate/predict/compute_duy).

- `advx`: $-u_x \partial u_y / \partial x$
- `advy`: $-u_y \partial u_y / \partial y$
- `difx`: $\partial^2 u_y / \partial x^2$
- `dify`: $\partial^2 u_y / \partial y^2$
- `pres`: $-\partial p / \partial y$

<img src="https://raw.githubusercontent.com/NaokiHori/NS-Sandbox/artifacts/artifacts/spatial_convergence/compute_duy.png" width="50%" />
