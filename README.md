---

## 📚 Fundamentos Teóricos y Matemáticos

He desarrollado una serie de documentos técnicos que sirven de base para entender la lógica detrás de los algoritmos de transformación y proyección.

### 🌎 1. Elementos Geométricos de la Esfera y el Elipsoide
Este estudio aborda la transición analítica entre el modelo esférico y el elipsoidal, herramientas críticas para la representación precisa de la Tierra.

* **Conceptos:** Modelado de sólidos de revolución, sistemas de coordenadas $(x, y, z)$ vs $(\phi, \lambda)$, y radios de curvatura ($\nu$ y $\rho$).
* **Temas Avanzados:** Líneas geodésicas (Ecuación de Clairaut) y áreas sobre el elipsoide.
* **Descarga:** [📥 Descargar PDF Técnico (.pdf)](https://github.com/gactopo1/geodesia/blob/main/Elementos-geométricos-de-la-esfera-y-el-elipsoide.pdf?raw=true)



### 🗺️ 2. Introducción a las Proyecciones Cartográficas
Un análisis profundo sobre las leyes matemáticas que rigen la transformación de una superficie curva a una plana, centrándose en las deformaciones inevitables del proceso.

* **Convergencia de Meridianos:** Estudio de la diferencia entre el azimut geodésico y el plano ($\theta = \Delta\lambda \sin \phi$).
* **Módulos de Deformación:** Análisis de los coeficientes de escala lineal en meridianos ($m$) y paralelos ($p$).
* **Propiedades de Proyección:**
    * **Conformidad:** Conservación de ángulos.
    * **Equivalencia:** Conservación de áreas (Condición: $\rho \nu \cos \phi = \frac{\partial x}{\partial \lambda} \frac{\partial y}{\partial \phi} - \frac{\partial x}{\partial \phi} \frac{\partial y}{\partial \lambda}$).
* **Descarga:** [📥 Descargar Introducción a Proyecciones (.pdf)](https://github.com/gactopo1/geodesia/blob/main/Introducción-a-las-proyecciones.pdf?raw=true)

---

### 📐 Ecuaciones Principales (Resumen)
| Elemento | Fórmula |
| :--- | :--- |
| **Radio Primer Vertical ($\nu$)** | $\nu = \frac{a}{\sqrt{1 - e^2 \sin^2 \phi}}$ |
| **Radio Meridiano ($\rho$)** | $\rho = \frac{a(1 - e^2)}{(1 - e^2 \sin^2 \phi)^{3/2}}$ |
| **Convergencia Angular ($\theta$)** | $\theta = \Delta\lambda \sin \phi$ |
| **Deformación de Área ($D_A$)** | $D_A = m \cdot p \cdot \sin \gamma'$ |

---

## 📖 Citas y Referencias Bibliográficas

Este trabajo se fundamenta en los principios clásicos y modernos de la geodesia geométrica y cartografía matemática:

1. **Jordan, W.** (1941). *Tratado General de Topografía*. Novena Edición. Editorial Paraninfo.
2. **Rapp, R. H.** (1991). *Geometric Geodesy - Part I & II*. Ohio State University.
3. **Zakatov, P. S.** (1981). *Curso de Geodesia Superior*. Editorial Mir.
4. **Bugayevskiy, L. M. & Snyder, J. P.** (1995). *Map Projections: A Reference Manual*. Taylor & Francis.

---
