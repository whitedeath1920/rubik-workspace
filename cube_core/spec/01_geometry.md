# 01 - Geometry, pieces, orbits, and moves

## 1. Dimension parameters

$$
n=\{x\in\mathbb{Z}\mid x\ge 2\}
$$

$$
h = \lfloor \frac{n}{2} \rfloor
$$

$$
\delta = n \bmod 2
$$

$$
K = h - 1
$$

Thus $K = (n - 2 - \delta)$, $h = K + 1$ and $K \geq 0$.
$K$ is the number of non-degenerate concentric circles (orbits) of the cube.

## 2. Coordinates and positions

The cubie positions live in the integer lattices

$$
C_n=\{c\in\mathbb{Z}\;\mid\;-h\le c\le h, \text{and }(n\text{ is odd or}\ c\ne 0)\}
$$

$$
P_n=\{(x,y,z)\in C_n^3\;\mid\;\max\bigl(|x|,|y|,|z|\bigr)=h\}
$$

The condition $\max\bigl(|x|,|y|,|z|\bigr)=h$ says that the position is on the surface shell. For even $n$, the coordinate $0$ is not used; the lattice has a gap at the centre, which is exactly why a physical even cube has no central slice of cubies.

The number of positions is:

$$
|P_n| = n^3 - (n-2)^3 = 6n^2 - 12n + 8
$$

Equivalently,

$$
|P_n| = 8 + 18\delta + 24K(K + \delta + 1)
$$

The first formula is the simplest count; the second is the orbit count derived in [`4`](<01_geometry#4. Piece classes and orbits>).

## 3. Faces

The six faces are fixed in space by their outward normals:

| Face | Normal      | Axis |
| ---- | ----------- | ---- |
| `U`  | `(0, 1, 0)` | `+y` |
| `F`  | `(0, 0, 1)` | `+z` |
| `R`  | `(1, 0, 0)` | `+x` |
| `D`  | `(0,-1, 0)` | `-y` |
| `B`  | `(0, 0,-1)` | `-z` |
| `L`  | `(-1,0, 0)` | `-x` |

A position `p` has a sticker on face `X` if the relevant coordinate is `+h` (for `U`, `F` ,`R`) or `-h` (for `D`, `B`, `L`). Or in other words:

$$
\text{faces}(p) = \{ i: |p_i| = h \}
$$

That means `p` has size 3 for a corner, 2 for an edge, and 1 for a face centre.

## 4. Piece classes and orbits

Piece clases are determined by `k = faces(p)`.

### 4.1 Corners (`k = 3`, all `n`)

All eight positions `(+/-h, +/-h, +/-h)`. One orbit of size 8 denoted

`Corner`; a permutation state is $\sigma \in S_{24}$

### 4.2 Edges (`k = 2`)

Let `c` be the unique non-extreme coordinate.

- `c = 0` (only when $\delta = 1$): **single edge**. There are 12 positions, one orbit, denoted `Edge`; a permutation state is  $\tau \in S_{12}$

- `c = 1..K` (all `n`): **wing/coupled edges**. The value `|c|` is the **circle** of the wing. For each circle `c` there are 24 positions; a permutation state is $\rho_c \in S_{24}$. The code's coupled-edge group `g = K - c` enumerates circle `c` (`g = 0` is the outermost circle `c = K`).

A wing position has a **type** $\text{type}(p) = \text{sgn}(c) \in \{0, 1\}$ where (`0` = minus, `1` = plus). The two positions of one physical edge are those with the same two extreme coordinates; there are 12 such pais per circle.

### 4.3 Face centres (`k = 1`, all `n`)

Let `(u, v)` be the two non-extreme coordinates. A face-centre position is one of the following; the **circle** is the magnitude shown.

| Family | Condition on `(u,v)` | Presence | Circle | Pieces |
| --- | --- | --- | --- | --- |
| fixed centre | `(u,v) = (0,0)` | odd `n` | — | 6 |
| `+`-centre (centre edge) | `{u,v} = {0, a}` | odd `n` | `a` | `24K` |
| X-centre (centre corner) | $\mid u \mid =  \mid v \mid = a$ | all `n` | `a` | `24K` |
| O-centre (oblique) | $\mid u \mid,\mid v \mid$ nonzero and distinct | all `n` | $max(\mid u \mid,\mid v \mid)$ | `24K(K-1)` |

For an O-centre, write

```text
m = max(|u|, |v|)        (major magnitude, 2 <= m <= K)
s = min(|u|, |v|)        (minor magnitude, 1 <= s < m)
epsilon = sign of the coordinate whose magnitude is s
```

The two sign choices `epsilon = +/-` give two distinct 24-piece groups
for each pair `{m,s}`; both carry the same circle `m`. This is why the
O-centre count is `24 K (K-1)`: there are `K(K-1)/2` pairs `{m,s}` and
two sign groups per pair

### 4.4 Orbit summary

| Code family | Symbol | Groups | Pieces/group | Presence | Total |
| --- | --- | ---: | ---: | --- | ---: |
| corners | `Corner` | 1 | 8 | all | 8 |
| single edges | `Edge` | 1 | 12 | odd | $12 \delta$ |
| fixed centres | `Center` | 1 | 6 | odd | $6 \delta$ |
| X-centres | `X` | $K$ | 24 | all | $24K$ |
| `+`-centres | `P` | $K \delta$ | 24 | odd | $24K\delta$ |
| O-centres | `O` | $K(K-1)$ | 24 | all | $24K(K-1)$ |
| wings | `CE` | $K$ | 24 | all | $24K$ |

The total number of pieces is $8 + 18 \delta + 24K(K + \delta + 1)$.

