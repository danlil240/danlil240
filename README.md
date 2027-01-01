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

[smf](https://github.com/danlil240/smf-solver) is a free sparse linear solver that plugs into the IPOPT you already have in CasADi, cyipopt and JuMP. In [this benchmark](https://github.com/danlil240/smf-solver/blob/main/docs/performance/2026-12-03-ipopt-ampl-nlp.md), IPOPT ran faster with smf than with MA57 on 40 of 41 problems:

<a href="https://github.com/danlil240/smf-solver">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danlil240/smf-solver/main/docs/images/ipopt-speedup-dark.svg">
    <img src="https://raw.githubusercontent.com/danlil240/smf-solver/main/docs/images/ipopt-speedup-light.svg" alt="How many times faster IPOPT is with smf than with MA57, for each of 41 benchmark problems" width="100%">
  </picture>
</a>

```bash
pip install smf-solver
```

## More tools for robots and drones

- **[spectra-flight](https://github.com/danlil240/spectra-flight):** Opens a PX4 flight log and shows what went wrong, with the plots to prove it
- **[ros2bag2csv](https://github.com/danlil240/ros2bag2csv):** Repairs ROS 2 bags and exports them to CSV or JSON Lines, no ROS needed
- **[ros2-supercharged](https://github.com/danlil240/ros2-supercharged):** Makes ROS 2 faster to use in the terminal, with search and live previews for zsh

Building something that moves on its own? Find me on [LinkedIn](https://www.linkedin.com/in/daniel-lilintal).
