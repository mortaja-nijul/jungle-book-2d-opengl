<div align="center">

# The Jungle Book in 2D

**A moving jungle drawn entirely by code**

Mowgli walks, Baloo follows, birds fly and rain falls. Every shape is made by code in C++ and OpenGL. There is not one picture file in the scene.

<a href="https://nijul.vercel.app"><img src="https://img.shields.io/badge/Portfolio-16181B?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>

<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++">
<img src="https://img.shields.io/badge/OpenGL-4B7A94?style=for-the-badge&logo=opengl&logoColor=white" alt="OpenGL">
<img src="https://img.shields.io/badge/GLUT-334155?style=for-the-badge" alt="GLUT">

</div>

---

<p align="center"><img src="docs/day.png" width="85%" alt="Day: a sun, mountains, trees, Baloo the bear, Mowgli and a river with a reflected tree"></p>

| Rain | Night |
|---|---|
| ![The same jungle in the rain](docs/rain.png) | ![Night with a crescent moon, stars and fireflies](docs/night.png) |

## About

A mini project for computer graphics. The aim was to use the classic drawing algorithms in one living scene instead of in separate exercises.

## Controls

| Key | What it does |
|---|---|
| `R` | Rain on or off |
| `N` | Day or night |
| `+` / `-` | Faster or slower, from 0.5 to 4 times |
| `Esc` | Close |

## Algorithms

| Algorithm | Function | Where you see it |
|---|---|---|
| DDA line | `ddaLine` | Rain, vines, river ripples and the glow of fireflies |
| Bresenham line | `bresenhamLine` | Tree trunks, sun rays, bird wings, arms and legs |
| Filled circle, line by line | `midpointCircle(…, true)` | Sun, moon, clouds, tree tops, flowers and faces |
| Midpoint circle outline | `midpointCircle(…, false)` | Written and ready. The scene uses only filled circles |

## Transformations

| | |
|---|---|
| **Translation** | Mowgli, Baloo, the birds, the clouds and the sun move across the sky and ground |
| **Rotation** | The flowers turn |
| **Scaling** | The trees grow and shrink a little |
| **Shear** | The grass bends in the wind |
| **Reflection** | A tree upside down in the river |

## Run locally

Everything is in one file, [`main.cpp`](main.cpp).

**macOS**

```bash
g++ main.cpp -o jungle_book -DGL_SILENCE_DEPRECATION -framework OpenGL -framework GLUT -lm
./jungle_book
```

**Linux** (Ubuntu or Debian)

```bash
sudo apt install g++ freeglut3-dev
g++ main.cpp -o jungle_book -lGL -lGLU -lglut -lm
./jungle_book
```

**Windows:** use MinGW with FreeGLUT and link `-lfreeglut -lopengl32 -lglu32`.

## Known limits

- The window is made for 900 × 600.

## Author

**Khandokar Mortaja Nijul**, Computer Science and Engineering, Daffodil International University

[Portfolio](https://nijul.vercel.app) · [GitHub](https://github.com/mortaja-nijul) · [LinkedIn](https://www.linkedin.com/in/mortaja-nijul-9a5a9b1ba)

The characters come from *The Jungle Book* by Rudyard Kipling (1894). The drawings here are my own.

## License

[MIT](LICENSE) © 2026 Khandokar Mortaja Nijul
