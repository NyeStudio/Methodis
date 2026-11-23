<p align="center">
  <img src="docs/Logo/methodia_logo.svg" alt="Methodia Logo" width="500">
</p>

<p align="center">
  <strong>Plataforma <em>open-core</em> para la ejecución de protocolos científicos, captura de datos en poyata con validación dimensional, control de calidad determinista y estadística reproducible.</strong>
</p>

<p align="center">
  <a href="#el-problema">El Problema</a> •
  <a href="#la-solución-protocol-as-code">La Solución</a> •
  <a href="#funcionalidades-principales">Funcionalidades</a> •
  <a href="#flujo-de-trabajo">Flujo de Trabajo</a> •
  <a href="#visión-arquitectural">Arquitectura</a> •
  <a href="#hoja-de-ruta">Hoja de Ruta</a> •
  <a href="#licencia">Licencia</a>
</p>

---

## El Problema

En laboratorios académicos y centros de investigación, el ciclo de vida de un ensayo experimental se encuentra fragmentado en tres fases desconectadas:

1. **Protocolos estáticos y cálculos manuales:** Las recetas experimentales se documentan en archivos de texto, documentos PDF o cuadernos de papel. Cuando varía el tamaño muestral ($N$) o el número de réplicas técnicas, el personal investigador debe recalcular manualmente masas, volúmenes de reactivos y disoluciones. Esta práctica introduce errores aritméticos y variaciones de pipeteo que comprometen la comparabilidad entre ensayos.
2. **Hojas de cálculo frágiles:** Los datos crudos se introducen habitualmente en hojas de cálculo genéricas que carecen de contexto físico. Es frecuente mezclar magnitudes incompatibles (como microlitros con mililitros), arrastrar fórmulas defectuosas o sobreescribir lecturas originales sin registro de auditoría ni control de cambios.
3. **Análisis estadístico aislado:** El análisis posterior suele depender de software comercial con licencias privativas costosas o de scripts dispersos. Con el paso del tiempo, se pierde la correspondencia exacta entre las mediciones primarias del instrumento, la versión del protocolo empleada y las figuras finales, dificultando la reproducibilidad exigida en publicaciones científicas y auditorías.

---

## La Solución: *Protocol-as-Code*

**Methodia** estructura el ensayo de laboratorio bajo el paradigma de *Protocol-as-Code*: transforma el protocolo experimental en un documento estructurado, versionable, ejecutable y auditable.

* **Fase previa (Planificación y preparación):** El sistema calcula automáticamente las mezclas maestras, volúmenes y tiempos requeridos según los parámetros del ensayo ($N$ muestras, réplicas técnicas y factor de margen de pipeteo).
* **Fase de ejecución (Poyata de laboratorio):** La aplicación guía la ejecución paso a paso mediante una interfaz optimizada para tabletas y dispositivos móviles (*Bench Mode*), valida las unidades de medida en tiempo real y evalúa criterios de control de calidad (QC) sobre las lecturas.
* **Fase posterior (Estadística y publicación):** Diagnostica los supuestos metodológicos (normalidad, homogeneidad de varianzas), aplica el contraste estadístico adecuado, genera figuras vectoriales de calidad editorial y empaqueta el material suplementario reproducible en un único archivo.

---

## Funcionalidades Principales

### 1. Definición y Escalado Paramétrico de Protocolos
* **Plantillas estructuradas:** Los protocolos se declaran mediante esquemas estructurados y tipados (especificación canónica en JSON Schema) que describen reactivos, pasos procedimentales, esquemas de tablas de datos y reglas de análisis.
* **Escalado algebraico determinista:** Las fórmulas de preparación ajustan reactivos y disoluciones automáticamente según el número de muestras y réplicas declaradas, integrando factores de corrección por pérdida de volumen.
* **Control de versiones inmutable:** Cada modificación de un protocolo genera una versión inmutable con versionado semántico (SemVer), asegurando la trazabilidad temporal de los métodos empleados.

### 2. Motor Dimensional y Validación Física Estricta
* **Tipado estricto de unidades:** Cada valor cuantitativo está vinculado a una unidad física del Sistema Internacional (volumen, masa, concentración, tiempo, temperatura).
* **Álgebra dimensional segura:** El motor resuelve operaciones entre magnitudes físicas y realiza conversiones automáticas de escala (por ejemplo, microgramos por mililitro a gramos por litro).
* **Bloqueo de incoherencias:** Rechaza en tiempo de ejecución operaciones dimensionalmente inconsistentes (como intentar sumar magnitudes de volumen con concentración).

### 3. Modo Laboratorio (*Bench Mode*)
* **Diseñado para la poyata:** Interfaz táctil de alto contraste y tipografía optimizada para lectura a distancia en entornos de laboratorio con guantes y tabletas.
* **Resiliencia ante pérdidas de red (*Offline-first*):** Almacenamiento local de lecturas durante la sesión experimental para asegurar la continuidad del trabajo si falla la conexión Wi-Fi del laboratorio.
* **Temporizadores y verificación secuencial:** Cronómetros integrados por paso experimental y listas de verificación para minimizar omisiones en procedimientos sensibles al tiempo.
* **Integridad de datos crudos:** Congelado criptográfico de las tablas de datos primarias mediante hash SHA-256 al finalizar la captura, impidiendo modificaciones retroactivas no auditadas.

### 4. Controles de Calidad (QC) en Tiempo Real
* **Verificación de linealidad:** Evaluación inmediata del coeficiente de determinación ($R^2$) en curvas de calibración y dilución estándar frente a los umbrales exigidos por el método.
* **Precisión entre réplicas técnicas:** Cálculo instantáneo del coeficiente de variación ($\text{CV}$) entre réplicas. Señaliza discrepancias para repetición antes de promediar o descartar muestras.
* **Validación de rangos y controles negativos:** Alertas inmediatas cuando las lecturas se sitúan fuera del rango lineal del instrumento o cuando los controles blanco superan los umbrales de ruido aceptables.

### 5. Árbol de Decisión Estadística Automatizado
* **Diagnóstico sistemático de supuestos:** Verificación previa de normalidad (test de Shapiro-Wilk) y homocedasticidad (test de Levene) sobre cada grupo experimental.
* **Selección fundamentada de contrastes:**
  * **Dos grupos independientes:** Test $t$ de Student (varianzas iguales), test $t$ de Welch (varianzas desiguales) o test $U$ de Mann-Whitney (distribución no normal o muestras reducidas).
  * **Dos grupos pareados:** Test $t$ pareado o test de rangos con signo de Wilcoxon.
  * **Múltiples grupos ($\ge 3$):** ANOVA de una vía con contrastes *post-hoc* de Tukey, ANOVA de Welch con Games-Howell, o Kruskal-Wallis con comparaciones de Dunn (corrección Holm-Bonferroni).
  * **Modelos continuos:** Regresión por mínimos cuadrados ordinarios (OLS) o ponderados (WLS).
* **Tamaños del efecto estandarizados:** Cálculo de $d$ de Cohen, $\eta^2$ e intervalos de confianza del 95% junto al valor $p$.
* **Transparencia científica:** Si el investigador decide forzar una prueba distinta a la recomendada, el sistema lo permite pero documenta formalmente la advertencia del supuesto no cumplido en el informe final.

### 6. Paquetes de Publicación Reproducible (*Publication-Ready*)
* **Gráficos vectoriales editoriales:** Exportación de figuras en `SVG` y `PDF` (así como mapas de bits a 600 DPI) con paletas aptas para daltonismo (*Okabe-Ito*, *Viridis*), representación de puntos individuales sobre distribuciones y corchetes automáticos de significación estadística.
* **Redacción automática de metodología:** Generación de un párrafo técnico con el detalle de los contrastes, supuestos, correcciones por comparaciones múltiples y versiones exactas del software y librerías utilizadas, listo para insertar en la sección de Materiales y Métodos del manuscrito.
* **Paquete de Ciencia Abierta:** Descarga de un archivo comprimido (`.zip`) que reúne los datos crudos originales (`.csv`), la especificación inmutable del protocolo (`.json`) y un script independiente en Python (`.py`) capaz de replicar el cálculo y las figuras sin depender de la plataforma.

---

## Flujo de Trabajo

```mermaid
flowchart LR
    A["1. Definir\nProtocolo"] --> B["2. Escalar\nReactivos"]
    B --> C["3. Captura\ny QC (Poyata)"]
    C --> D["4. Diagnóstico\nEstadístico"]
    D --> E["5. Paquete\nReproducible"]
```

1. **Definición:** Selección o diseño del protocolo base indicando los pasos, reactivos, columnas de datos esperadas y reglas de aceptación de QC.
2. **Escalado:** Introducción de las muestras a procesar ($N$); la plataforma calcula las cantidades exactas a preparar considerando mermas de pipeteo.
3. **Captura:** Introducción de lecturas en tiempo de ejecución. El motor valida unidades físicas y verifica el cumplimiento de las reglas de control de calidad.
4. **Diagnóstico:** Evaluación automática de supuestos y ejecución de contrastes estadísticos documentados.
5. **Exportación:** Obtención de figuras vectoriales, texto de metodología y script reproducible independiente.

---

## Visión Arquitectural

La plataforma sigue una arquitectura desacoplada para garantizar tanto el rigor científico como la operatividad en el laboratorio:

* **Cliente de Usuario (Web / PWA):** Diseñado con React y TypeScript. Proporciona el entorno visual para la creación de protocolos, el visor de resultados editoriales y la ejecución táctil en modo poyata con almacenamiento local.
* **Núcleo de Dominio y Gestión de Datos:** Desarrollado con NestJS y TypeScript. Gestiona la gobernanza de espacios de trabajo, el versionado inmutable de protocolos, la persistencia estructurada y el sellado criptográfico de ensayos.
* **Motor Científico Especializado:** Servicio aislado en Python que encapsula la computación de datos de laboratorio:
  * Evaluación matemática segura mediante análisis de árboles sintácticos (AST restringido, sin ejecución de código arbitrario).
  * Álgebra dimensional y consistencia métrica mediante librerías de magnitudes físicas.
  * Contrastes estadísticos validados empleando el ecosistema científico estándar (`SciPy`, `Statsmodels`, `Pingouin`).
  * Generación vectorial de figuras científicas.

---

## Hoja de Ruta

- [x] Especificación canónica del esquema de protocolos (*Protocol-as-Code* v1).
- [x] Motor de análisis seguro de fórmulas y validación dimensional de magnitudes.
- [x] Motor determinista de reglas de control de calidad (QC).
- [ ] Árbol de decisión estadística y generación de figuras editoriales vectoriales.
- [ ] Módulo central de gestión de protocolos inmutables y trazabilidad en backend.
- [ ] Interfaz de usuario para constructor de protocolos y modo poyata (*Bench Mode*).
- [ ] Empaquetado y exportación de paquetes reproducibles de Ciencia Abierta.

---

## Licencia

Este proyecto está distribuido bajo licencia de código abierto. Consulta el archivo `LICENSE` para conocer los términos y condiciones de uso y distribución.
