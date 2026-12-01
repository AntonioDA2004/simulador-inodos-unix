# 🗂️ Simulador y Calculadora de Niveles de Indirección en Inodos (UNIX)

Herramienta web interactiva diseñada para la asignatura de **Sistemas Operativos** (Tema 4: Sistemas de Ficheros) de la **ETSISI — Universidad Politécnica de Madrid (UPM)**.

Permite calcular paso a paso la estructura de direccionamiento de un fichero en un sistema basado en inodos tipo UNIX, visualizar dinámicamente la ocupación de los bloques de índices y practicar con ejercicios aleatorios autocorregibles.

## ✨ Características principales

* **Cálculo matemático exacto paso a paso:**
  * Cálculo del factor de ramificación (`P_I`) a partir de `P_I` directo, tamaño de puntero (`T_puntero`) o capacidad del disco (`T_disco`).
  * Bloques de datos necesarios (`n_B`) y tamaño máximo direccionable por el inodo (`T_f_max`).
  * Nivel mínimo de indirección exacto (`mín(M)`) y aproximación para ficheros grandes.
  * Desglose de bloques de índices creados (`B_índices`), punteros utilizados (`P_usados`) y punteros sobrantes (`P_sobran`).
  * Detección automática de desbordamiento de capacidad del sistema operativo (**error `EFBIG`**).

* **Diagrama Estructural Interactivo (SVG):**
  * Representación visual alineada por niveles de indirección (`m = 1 ... M_max`).
  * Código de colores según ocupación (*Ocupado*, *Parcial*, *Libre* o *EFBIG*) e inspector táctil al pasar el cursor o tocar cada bloque.

* **Modo Ejercicio Práctico:**
  * Generador infinito de enunciados aleatorios con parámetros variados.
  * Autoevaluación con marcado visual en verde y rojo por cada casilla.
  * Sistema de pistas progresivas para desbloquear paso a paso sin revelar el resultado final ni el diagrama antes de tiempo.

* **Tutor IA Integrado (Gemini):**
  * Asistente contextual que conoce los parámetros actuales del inodo para resolver dudas teóricas o guiar al estudiante sin revelar la solución si está en modo práctica.

* **Exportación y Tema Oscuro:**
  * Copiado al portapapeles y descarga directa de la resolución completa en formato `.txt`.
  * Soporte nativo para modo claro y modo oscuro.

## 🚀 Cómo usarlo

### Opción 1: Versión web online (Recomendado)

Puedes abrir y utilizar la aplicación directamente desde tu navegador, sin descargar ni instalar nada, a través de GitHub Pages:

👉 **[Abrir Simulador de Inodos UNIX](https://antonioda2004.github.io/simulador-inodos-unix/)**

### Opción 2: Ejecución en local

El proyecto está contenido íntegramente en un único archivo `index.html` sin dependencias de compilación:

1. Descarga o clona este repositorio:

   ```bash
   git clone https://github.com/AntonioDA2004/simulador-inodos-unix.git
   ```

2. Haz doble clic sobre `index.html` para abrirlo en tu navegador habitual.

### Configuración del Tutor IA (Gemini)

Para utilizar el chat del **Tutor IA** (tanto desde GitHub Pages como en local):

1. Obtén una clave gratuita en [Google AI Studio](https://aistudio.google.com/).
2. Pulsa el botón **`Configurar API Key`** en el apartado 4 de la web y pega tu clave (se guarda únicamente en la memoria de la sesión actual de tu navegador).

## 📐 Fundamentación Matemática y Fórmulas Implementadas

Todo el motor de cálculo de la aplicación está respaldado y demostrado formalmente paso a paso en el documento adjunto del repositorio:

📄 **[Ver desarrollo y demostración matemática completa (Sistemas_Operativos.pdf)](./Sistemas_Operativos.pdf)**  
*Incluye las deducciones de cada ecuación y los ejercicios resueltos precargados en la barra superior de la calculadora.*

| Magnitud | Fórmula |
| :--- | :--- |
| **Factor de ramificación** | `P_I = ⌊T_bloque / T_puntero⌋` |
| **Bloques de datos** | `n_B = ⌈T_f / T_bloque⌉` |
| **Capacidad máxima del inodo** | `B_datos_max = P_D + Σ(m=1..M_max) P_I^m` |
| **Nivel mínimo exacto (`n_B > P_D`)** | `mín(M) = ⌈log_{P_I}((n_B - P_D)(P_I - 1) + P_I) - 1⌉` |
| **Bloques restantes en nivel `M`** | `R = (n_B - P_D) - Σ(m=1..M-1) P_I^m` |
| **Bloques de índices en nivel `M`** | `Σ(k=1..M) ⌈R / P_I^k⌉` |
| **Punteros usados** | `P_usados = n_B + B_índices` |
| **Punteros sobrantes en índices** | `P_sobran = (B_índices · P_I) - (n_B - P_D + B_índices - M)` |

## 👨‍💻 Autor

**Antonio De Angelis**  
Escuela Técnica Superior de Ingeniería de Sistemas Informáticos (ETSISI) — Universidad Politécnica de Madrid (UPM).