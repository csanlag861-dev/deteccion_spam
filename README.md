# Detección de spam en correos electrónicos

Proyecto de **aprendizaje supervisado** que clasifica correos electrónicos como **spam** o **ham** (correo legítimo) a partir de su asunto y su cuerpo.

**Integrantes:** Cristian Sánchez Lagos y Elena Hermoso Silva

## Resultado principal

Una **regresión logística** con TF-IDF, sin redes neuronales, detecta el **97,0 % del spam** con una **precisión del 98,3 %** sobre correos que el modelo no había visto durante el entrenamiento.

| Métrica (conjunto de test, 1.186 correos) | Valor |
|---|---|
| Accuracy | 98,6 % |
| Precisión | 98,3 % |
| Recall | 97,0 % |
| F1 | 0,976 |
| Falsos positivos (ham marcado como spam) | 6 de 822 correos legítimos |
| Falsos negativos (spam que se cuela) | 11 de 364 correos de spam |

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Deteccion_Spam_Sencillo.ipynb` | Cuaderno con todo el proyecto, desde la descarga de los datos hasta las conclusiones |
| `README.md` | Este archivo |

## Datos

Se usa el **SpamAssassin Public Corpus**, publicado por el proyecto Apache SpamAssassin: https://spamassassin.apache.org/old/publiccorpus/

- 6.047 correos reales de 2002-2003, casi todos en inglés.
- Se descargan los **correos originales**, sin limpiar, y la etiqueta se obtiene del archivo del que proceden (`easy_ham`, `hard_ham`, `spam`).
- Tras eliminar 118 correos repetidos quedan 5.929 (4.110 ham y 1.819 spam).
- División estratificada: 80 % entrenamiento (4.743 correos) y 20 % test (1.186 correos).

El cuaderno descarga los datos automáticamente, así que no hay que añadir ningún archivo al repositorio.

## Metodología

El cuaderno sigue estos apartados:

1. **Objetivo.** Clasificación binaria. El error más grave es enviar a spam un correo legítimo.
2. **Obtención de los datos.** Descarga y lectura de los correos (asunto, cuerpo y si tenían HTML).
3. **Descripción de los datos.** Estructura, balance de clases (69 % ham, 31 % spam) y duplicados.
4. **Exploración y visualización.** El spam usa mucho más HTML, exclamaciones y símbolos de dinero.
5. **Preparación de los datos.** Eliminación de duplicados, limpieza del texto (minúsculas, tokenización, puntuación, *stopwords* y *stemming*) y separación en entrenamiento y test.
6. **Entrenamiento y comparación de modelos.** Naive Bayes, regresión logística y Random Forest, comparados con validación cruzada de 5 partes (TF-IDF + modelo en un `Pipeline`).
7. **Ajuste de hiperparámetros.** `GridSearchCV` optimizando el F1.
8. **Rendimiento final.** Evaluación sobre el test: aciertos y fallos, matriz de confusión, precisión, *recall*, F1, análisis de errores, palabras con más peso y efecto del umbral de decisión.
9. **Prueba con correos nuevos.**
10. **Conclusiones.**
11. **Fuentes.**

### Decisiones destacadas

- **El test no se toca hasta el apartado 8.** Los modelos se comparan y se ajustan solo con validación cruzada sobre el entrenamiento, para que la nota final no sea optimista.
- **TF-IDF dentro del `Pipeline`.** El vocabulario se aprende únicamente con los correos de entrenamiento de cada partición.
- **Del remitente y las cabeceras solo se usa el asunto.** Así el modelo no aprende de qué fuente se recopiló cada correo.
- **El F1 es la métrica para elegir modelo.** La *accuracy* no basta: decir siempre "ham" ya acierta un 69 %.

### Comparación de modelos (F1 con validación cruzada)

| Modelo | Opciones por defecto | Tras el ajuste |
|---|---|---|
| Naive Bayes | — | 0,959 |
| Regresión logística | — | **0,969** (`C=100`) |
| Random Forest | 0,954 | 0,956 |

Con las opciones por defecto ganaba Random Forest; tras el ajuste ganó la regresión logística, que además es rápida y permite ver el peso de cada palabra.

## Cómo ejecutarlo

Requisitos: Python 3.11 o superior y conexión a internet (para descargar los datos y los recursos de NLTK).

```bash
pip install pandas matplotlib seaborn scikit-learn nltk beautifulsoup4 jupyter
jupyter notebook Deteccion_Spam_Sencillo.ipynb
```

Después ejecuta todas las celdas de arriba abajo. La limpieza del texto tarda alrededor de un minuto.

## Limitaciones

- Los correos tienen más de 20 años y están casi todos en **inglés**: con spam actual o en español el rendimiento sería peor. En la prueba del cuaderno, un correo normal en español se clasifica como spam.
- Los correos legítimos proceden de pocas fuentes, y el modelo ha aprendido en parte su formato (por ejemplo, las palabras `url` y `date` empujan hacia ham porque unos 600 correos legítimos son noticias automáticas que empiezan así).

## Posibles mejoras

- Añadir correos recientes y en español.
- Subir el umbral de decisión (por ejemplo, de 0,5 a 0,8) para reducir todavía más los falsos positivos, valorando cuánto *recall* se pierde.

## Fuentes

- SpamAssassin Public Corpus: https://spamassassin.apache.org/old/publiccorpus/
- scikit-learn, validación cruzada: https://scikit-learn.org/stable/modules/cross_validation.html
- scikit-learn, evaluación de modelos: https://scikit-learn.org/stable/modules/model_evaluation.html
