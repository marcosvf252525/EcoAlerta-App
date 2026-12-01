# 🌱 EcoAlerta — Monitoreo de calidad del aire (IoT + Android)

Aplicación Android nativa que muestra la **calidad del aire** medida por sensores conectados a **Arduino y ESP32**: CO₂, material particulado (PM2.5 y PM10), temperatura y humedad. Presenta los datos con gráficos, alertas por niveles y explicaciones generadas con IA.

Proyecto académico individual — Universidad Autónoma del Perú (2025).

## Funcionalidades

- **Carga y limpieza de datos:** al abrir la app descarga las lecturas de los sensores y corrige valores inválidos (por ejemplo, picos de CO₂ por error del sensor), usando la última lectura válida.
- **Panel por contaminante:** secciones de Inicio, CO₂, Material Particulado y Temperatura/Humedad, con menú lateral.
- **Gráficos interactivos** de líneas, barras y circulares (MPAndroidChart), con promedio, máximo y mínimo.
- **Semáforo de calidad del aire:** cada nivel (excelente, moderado, alto, crítico) tiene su color y su recomendación.
- **Explicaciones con IA:** Google Gemini explica en lenguaje sencillo qué significa el nivel medido para la salud. Si no hay conexión, muestra un texto predeterminado.
- **Mapa** con la ubicación del sensor (Google Maps).
- **Actualización deslizando hacia abajo** (pull to refresh).

## Arquitectura

```
Sensores (Arduino / ESP32) ──► Google Sheets ──► Google Apps Script (JSON) ──► App Android
                                                                                │
                                                                    Google Gemini (explicaciones)
```

Código organizado en **MVC**:

```
app/src/main/java/com/jnm/apptesis/
├── model/        SensorData, DataRepository
├── controller/   SheetDataLoader (descarga y limpieza), RecommendationEngine (niveles y
│                 recomendaciones), StatisticsHelper (promedio, máximo, mínimo)
└── view/         Carga (pantalla inicial), fragments (Inicio, Co, Pm, TempH),
                  RecommendationDetailActivity (explicación con IA)
```

## Tecnologías

| Área | Herramientas |
|---|---|
| App | Java 11, Android SDK (minSdk 26, targetSdk 36), View Binding, Material Design |
| Gráficos | MPAndroidChart |
| IA | Google Gemini (`gemini-2.5-flash`) con el SDK Generative AI |
| Mapas | Google Maps SDK |
| Datos | Google Sheets + Google Apps Script, Gson |
| Hardware | Arduino, ESP32, sensores de CO₂, PM2.5/PM10, temperatura y humedad |
| Pruebas | JUnit 4 |

## Pruebas

Pruebas unitarias de la lógica de recomendaciones (límites de cada nivel) y de las estadísticas:

```bash
./gradlew testDebugUnitTest
```

Resultado actual: **9 pruebas, 0 fallos**.

## Cómo ejecutarlo

1. Clona el repositorio y ábrelo con **Android Studio**:
   ```bash
   git clone https://github.com/marcosvf252525/EcoAlerta-App.git
   ```
2. Crea tus claves en [Google Cloud](https://console.cloud.google.com/) y en [Google AI Studio](https://aistudio.google.com/).
3. Agrégalas en el archivo `local.properties` de la raíz del proyecto, que no se sube a GitHub:
   ```properties
   MAPS_API_KEY=tu_clave_de_google_maps
   GEMINI_API_KEY=tu_clave_de_gemini
   ```
4. Ejecuta la app en un emulador o en un celular con Android 8.0 o superior.

## Seguridad

- Las claves de API se leen desde `local.properties` y nunca se guardan en el código ni en el repositorio.
- Se recomienda **restringir las claves** en Google Cloud al nombre del paquete (`com.jnm.apptesis`) y a la huella SHA-1 de la app, porque cualquier clave incluida en un APK se puede extraer.

## Autor

**Marcos Villafuerte Fajardo** — [GitHub @marcosvf252525](https://github.com/marcosvf252525)
