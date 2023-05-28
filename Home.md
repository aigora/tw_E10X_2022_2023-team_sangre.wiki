# Índice
## **1. Distribución del Trabajo**


## **2. Fragmentos de Código Interesantes**

### 2.1. David Cano Pérez

- Crear Cuenta

- Inicio de Sesión
 
### 2.2. Gonzalo Morcillo García  

- Selección de Meses a Comparar

- Apertura, Lectura y Cierre de Ficheros

- Comparacion entre Ambos Meses

### 2.3. Álvaro Cuesta Sanz

- Selección de años a comparar

- Apertura, lectura y cierre de ficheros

- Comparación entre los años

### 2.4. Jose Eduardo Arauz Yllanez

- Algoritmo para manejar ficheros y guardar datos en la estructura

- Función de impresión de datos

- Función de regresión lineal

- Función de error absoluto 2023-2022

## **3. ¿Cómo Utilizar el Código?**

### 3.1. David Cano Pérez

- Crear Cuenta

- Inicio de Sesión

- Menú

### 3.2. Gonzalo Morcillo García

- Comparación de Datos Mensuales

### 3.3. *Parte Álvaro*

- Comparación de Datos Anuales

### 3.4. Jose Eduardo Arauz Yllanez

- Funcionabilidad 1 (mostrar datos)

- Funcionabilidad 2 (error absoluto medio 2021-2022)

- Funcionabilidad 3 (predicciones para el año 2023 y error absoluto medio esperado 2022-2023)

## **4. Recursos utilizados**

### 4.1. Ficheros

### Predicciones (Jose Eduardo Arauz Yllanez)

- Documentos .csv de Red.Electrica (ree.es): *generación mensual*, *emisiones de la generación*, *evolución de potencia instalada*.

### 4.2. Estructuras

### Predicciones (Jose Eduardo Arauz Yllanez)

**Estructuras que guardan datos del fichero**

```

typedef struct
{
	char nombre[30];
	double datos[100];
}energias;

```

```

typedef struct
{
	float datos[100];
}prediccion;

```

**Estructura de lectura de ficheros**

```

typedef struct
{
	char lector0_e[5000];
}lectores_e;

```

### 4.3. Funciones

### Predicciones (Jose Eduardo Arauz Yllanez)

* Predicciones, función principal que contiene el menú y funcionabilidades: *void predicciones()*
    * Predicciones CO2, permite elegir una funcionabilidad de escoger en el menú el apartado de emisiones de CO2: *void prediccionesemisionco2()*
    * Predicciones evolución de potencia instalada, permite elegir una funcionabilidad después de escoger en el menú el apartado de evolución de potencia instalada: *void prediccionesevpi()*
    * Predicciones generación mensual, permite elegir una funcionabilidad después de escoger en el menú el apartado de generación mensual: *void prediccionesgeneracionmensual()*

* Cada una de las anteriores funciones lleva consigo las siguientes:
    * Imprimir datos del fichero, muestra en pantalla los datos del fichero si es que se escoge esta funcionabilidad: *void imprimirDatos(energias energia1[], int numDatos,int indice)*
    * Imprimir solo un tipo de dato, imprime en pantalla el dato en específico que se escribió: *void imprimirDatosPredicciones(energias energia1[],int numDatos,int indice)*
    * Cálculo del error absoluto medio 2021-2022, realiza esta operación matemática y muestra en pantalla el resultado: *void errorabsolutomedio(energias energia1[], int indice, int fechas)*
    * Regresión lineal, hace los cálculo necesarios para obtener los datos esperados de 2023: *void rectaregresion(energias energia1[], int indice, int fechas)*
    * Cálculo del error absoluto medio 2022-2023, mezcla de regresión lineal y cálculo del error absoluto medio 2021-2022: *void errorabsolutomedio(energias energia1[], int indice, int fechas)*

## **5. Explicación de la forma de subir el trabajo**

### Predicciones (Jose Eduardo Arauz Yllanez)

Las causas son:

1. Complejidad del código. Debido a la gran cantidad de lineas que ocupan todas las tareas que realiza esta parte fue necesario hacerlo de esta manera, de otra forma el tiempo disponible para poder ocuparme de la misma no sería suficiente.

2. Orden y facilidad de integración. Haberlo hecho de esta manera hizo que, además de tener más tiempo, fuera más fácil desplazarme por el código y poder modificarlo hasta el punto de tranformarlo en una función. Fue mucho más fácil de incorporar al resto del trabajo

3. Facilidad para la realización de pruebas. La disponibilidad de mi parte del trabajo en cualquier momento del desarrollo del mismo, hizo que pudiera comprobar y corregir errores de manera fácil y sencilla sin poner en riesgo otras funcionabilidades hechas por mis compañeros.