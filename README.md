# Reto Técnico - Automatización UiPath
## Autor: Jonathan Andrés Mayorga Segura

### 🧠 Descripción
El proyecto automatiza la lectura y procesamiento de un archivo CSV con más de 60,000 registros.  
Calcula la suma de las columnas **"Impuestos"** y **"Precio Total Sin Impuestos"**, agregando el resultado en una nueva columna **"Suma total"**.

### ⚙️ Tecnologías
- UiPath Studio
- .NET / VB Expressions
- DataTables
- CSV Automation

### 🪜 Flujo principal
1. Lee el archivo `DataFacturas.csv`
2. Agrega columna `Suma total`
3. Calcula la suma redondeada a 2 decimales por temas de error en celda
4. Escribe los resultados en `DataFacturas_Resultado.csv`


