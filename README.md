![Bioinformatics & Biostatistics](assets/banner.webp)

# Bioinformatics & Biostatistics Knowledge Base

An evolving Anki knowledge base focused on biostatistics, bioinformatics, scientific programming and biomedical applications.

## Overview

This project is a personal learning initiative developed alongside my training in Bioinformatics and Biostatistics.

Its goal is to build a structured collection of knowledge that promotes conceptual understanding, statistical reasoning and practical problem-solving through active recall and spaced repetition.

## Preview

![Anki deck preview](assets/anki-deck-preview.png)

## Language

**Flashcards:** Spanish (Español).

**Repository documentation:** English.

## Topics Covered

- **Biostatistics:** descriptive statistics, probability, hypothesis testing, regression and experimental design.
- **Bioinformatics:** RNA-seq, differential gene expression, sequence analysis and computational workflows.
- **Scientific Programming:** Python, R, SQL, Bash, NumPy, pandas, SciPy and Biopython.
- **Computational Tools:** Git, testing, Docker and workflow management.
- **Biomedical Applications:** biomarkers, laboratory techniques and analytical method validation.

## Sample Flashcards

Real cards from the deck, one per core area. Each one asks you to interpret, predict or diagnose rather than recite a definition. Cards are written in Spanish.

### 1. Biostatistics: confidence intervals

Diferencia tratado − control = 8 unidades, IC 95 % [−1; 17]. ¿Qué concluyes?

**Respuesta:** Los datos son compatibles desde ningún efecto (o ligeramente negativo) hasta un efecto grande positivo: resultado impreciso, no «sin efecto». Hace falta más información (mayor n o menos ruido).

##### **English terms:** Estimation, Imprecision. 

##### **Source:** Greenland S et al. 2016. Statistical tests, P values, confidence intervals, and power. Eur J Epidemiol 31:337. [doi:10.1007/s10654-016-0149-3](https://doi.org/10.1007/s10654-016-0149-3) · Altman DG, Bland JM. 1995. Absence of evidence is not evidence of absence. BMJ 311:485. [doi:10.1136/bmj.311.7003.485](https://doi.org/10.1136/bmj.311.7003.485)

### 2. Probability: the Central Limit Theorem

Los datos individuales son muy asimétricos. El Teorema Central del Límite, ¿qué dice que tiende a ser normal?

**Respuesta:** La **distribución de la media muestral** (repitiendo el muestreo), no los datos individuales.

**Explicación:** Con muestras independientes, varianza finita y n suficiente, las medias se agrupan de forma cada vez más simétrica alrededor de la media real. Cuánto es «suficiente» depende de la asimetría: «n ≥ 30» es solo una heurística.

##### **English terms:** Central Limit Theorem (CLT), Sampling distribution. 

##### **Source:** Holmes S, Huber W. *Modern Statistics for Modern Biology*. Cambridge University Press, 2019.

### 3. Bioinformatics: RNA-seq normalization

Tres genes: control = 10, 10, 80; tratado = 10, 10, **380**. Solo el tercero cambia en realidad. ¿Qué error produce normalizar por el total?

**Respuesta:** Los genes 1 y 2 parecen **reprimidos** (de 10 % a 2,5 % del total) sin haber cambiado.

**Explicación:** Es el **sesgo de composición**: un gen muy inducido acapara reads. TMM y median-of-ratios asumen que **la mayoría de genes no cambia** y son resistentes a ello. **Cuidado.** Si hay un cambio transcripcional global, ese supuesto falla; se requieren controles externos (spike-ins) u otro diseño.

##### **English terms:** Composition bias. 

##### **Source:** Robinson MD, Oshlack A. 2010. Genome Biol 11:R25. [doi:10.1186/gb-2010-11-3-r25](https://doi.org/10.1186/gb-2010-11-3-r25) · Love MI, Huber W, Anders S. 2014. Genome Biol 15:550. [doi:10.1186/s13059-014-0550-8](https://doi.org/10.1186/s13059-014-0550-8). Viñeta de DESeq2.

### 4. Python: NumPy broadcasting

Quieres centrar cada **gen** (fila) de una matriz genes × muestras. `X - X.mean(axis=1)` falla o resta mal. ¿Por qué y qué falta?

**Respuesta:** La media tiene forma `(genes,)` y se alinea con la **última** dimensión (muestras). Falta `keepdims=True` para obtener `(genes, 1)`.

**Explicación:** Broadcasting compara las formas de derecha a izquierda: cada dimensión debe ser igual o valer 1. **Cuidado.** Si genes == muestras, la versión errónea **no da error** y resta lo que no es.

**Código:**
```python
Xc = X - X.mean(axis=1, keepdims=True)  # (g, n) - (g, 1)
```

##### **English terms:** Broadcasting, keepdims. 

##### **Source:** Documentación de NumPy ([numpy.org/doc](https://numpy.org/doc)).

### 5. Applied statistics: regression assumptions

Con n = 200, residuos algo asimétricos y varias medidas por sujeto tratadas como independientes, ¿qué problema es más grave para la inferencia?

**Respuesta:** La **falta de independencia**.

**Explicación:** Con n grande, la normalidad importa poco (el CLT ayuda) y una asimetría moderada apenas afecta. Una dependencia ignorada subestima los errores estándar y **no se arregla con más datos**.

##### **English terms:** Non-independence, Robustness. 

##### **Source:** James G, Witten D, Hastie T, Tibshirani R. *An Introduction to Statistical Learning with Applications in Python*. Springer, 2023.

## Getting Started

1. Install [Anki](https://apps.ankiweb.net/).
2. Download `Bioinformatics_Biostatistics.apkg`.
3. Open Anki and select **File → Import**.
4. Select the downloaded file and start reviewing.

## Current Status

- **422 notes**
- **440 cards**
- Multiple subject areas organized through hierarchical tags.

This is an ongoing project, with new concepts, practical examples and resources added as learning progresses.

## Disclaimer

Educational purposes only. The content is continuously evolving and may contain errors. Independent verification is recommended.

---

**A personal learning project in Bioinformatics and Biostatistics.**
