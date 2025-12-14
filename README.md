# Análisis topológico de EEG para Interfaces Cerebro-Computadora

Este repositorio contiene una notebook (pensada para Google Colab) donde se explora el uso de **Topological Data Analysis (TDA)** para analizar señales de EEG en tareas de **imaginación motora** dentro del contexto de las **Interfaces Cerebro-Computadora (BCI)**.

La idea general es estudiar si la **estructura geométrica y topológica** de la dinámica del EEG puede aportar información útil para comparar tareas (mano izquierda vs derecha) y sujetos distintos.

---

## Motivación

En BCI, el EEG suele analizarse usando:
- métodos basados en varianza y covarianzas (por ejemplo CSP),
- o modelos de deep learning (como EEGNet).

En esta notebook se toma una mirada complementaria:  
en lugar de describir cada trial solo por energía o potencia espectral, se lo interpreta como la observación de un **sistema dinámico**, y se analiza la forma que toma esa dinámica en el tiempo.

Este enfoque busca:
- capturar aspectos no lineales del EEG,
- ser más robusto a la variabilidad entre sujetos,
- ofrecer una representación más geométrica e interpretable.

---

## ¿Qué se hace en la notebook?

El pipeline implementado es el siguiente:

1. **Preprocesamiento**
   - Filtrado en banda 8–30 Hz (ritmos motores)
   - Normalización por trial (z-score)
   - Selección de canales (por ejemplo C3 / C4)

2. **Embedding temporal (Teorema de Takens)**
   - Cada señal EEG se transforma en una nube de puntos usando retardos temporales
   - Esto permite reconstruir el espacio de estados de la dinámica subyacente

3. **Análisis topológico**
   - Se calcula homología persistente sobre cada embedding
   - Se estudian principalmente ciclos (H1), asociados a patrones recurrentes
   - Cada trial queda representado por un diagrama de persistencia

4. **Comparación entre trials**
   - Los diagramas se comparan usando la distancia de Wasserstein
   - Esto define una métrica entre trials basada en su estructura topológica

5. **Visualización y clasificación**
   - Matrices de distancia
   - PCA sobre embeddings
   - Clasificación simple (k-NN) para comparar tareas y sujetos

Los resultados concretos y las visualizaciones se muestran directamente en la notebook.

---

## Marco teórico 
El enfoque se apoya en tres ideas principales:

- **Teorema de Takens**  
  Justifica que es posible reconstruir la dinámica de un sistema a partir de una sola señal temporal usando retardos.

- **Homología persistente**  
  Permite describir de forma multiescala la estructura topológica de una nube de puntos.

- **Distancia de Wasserstein**  
  Se usa para comparar diagramas de persistencia de manera geométricamente consistente.

---
---

## Requisitos

Principales dependencias:
- `numpy`, `scipy`, `matplotlib`
- `scikit-learn`
- `ripser`, `persim`
- `mne` (para manejo de EEG)

Pensado para ejecutarse en **Google Colab**.

---

## Autor

**Ian Bounos**  


El foco de este repositorio está en **mostrar y entender el pipeline**, no en reportar métricas finales.
Las conclusiones deben leerse en ese espíritu.
