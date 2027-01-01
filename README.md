# Hi, I'm Daniel

**The future flies itself.** I build brains for drones and robots, and insanely fast open source tools to get us there sooner. 🚁

## Spectra: plots that keep up with your data

[Spectra](https://github.com/danlil240/Spectra) draws 2D, 3D and live plots on the GPU, from C++, Python or Rust. Here a Fourier series draws a drone, and the drone takes off:

<a href="https://github.com/danlil240/Spectra">
  <img src="https://raw.githubusercontent.com/danlil240/Spectra/main/docs/images/hero/fourier-drone.webp" alt="The Spectra window: turning circles of a Fourier series draw a quadcopter in a 2D plot. The plot turns to 3D, and the drone takes off and flies over a rippling surface" width="100%">
</a>

```bash
pip install spectra-plot
```

## smf: make IPOPT faster

[smf](https://github.com/danlil240/smf-solver) is a free sparse linear solver that plugs into the IPOPT you already have in CasADi, cyipopt and JuMP. With MUMPS, the solver most IPOPT packages ship, IPOPT takes [2.6 times as long on average](https://github.com/danlil240/smf-solver/blob/main/docs/performance/2027-01-01-ipopt-all-solvers.md) over 42 benchmark problems, with one thread each.

<a href="https://github.com/danlil240/smf-solver">
  <img src="https://raw.githubusercontent.com/danlil240/smf-solver/main/docs/images/smf-poster.jpg" alt="Poster: a green contour map with the letters smf as a blue lake in the valley. An orange route, a real IPOPT run, leads from Initial Guess in the mountains down into the lake. The slogan reads: All paths lead down to smf." width="100%">
</a>

```bash
pip install smf-solver
```

It also solves `A x = b` on its own, from Python, C++ and C, when `A` is sparse, real and symmetric.

## More tools for robots and drones

- **[spectra-flight](https://github.com/danlil240/spectra-flight):** Opens a PX4 flight log and shows what went wrong, with the plots to prove it
- **[ros2bag2csv](https://github.com/danlil240/ros2bag2csv):** Repairs ROS 2 bags and exports them to CSV or JSON Lines, no ROS needed
- **[ros2-supercharged](https://github.com/danlil240/ros2-supercharged):** Makes ROS 2 faster to use in the terminal, with search and live previews for zsh

Building something that moves on its own? Find me on [LinkedIn](https://www.linkedin.com/in/daniel-lilintal).
