#  David Cano Pérez
## Crear Cuenta

- Comprobación de existencia del correo introducido

Cabe destacar que en todo el proceso de Crear Cuenta hay bastantes detalles interesantes en cuanto a la realización del código y como se cubren todos los casos posibles. A pesar de esto es cierto que hay partes que destacan por su complejidad y por la cantidad de horas que dediqué a su realización debido a las grandes dificultades y problemas que me surgían.

Código:
```
while(CCusuario.CCPersona.correo[i] != '\0')
{
	i++;
}
int longitud = i;

while(CCusuario.CCPersona.correo[j] != '\0')
{
	if(CCusuario.CCPersona.correo[j] == '@')
	{
		if((CCusuario.CCPersona.correo[j] != '@') || (CCusuario.CCPersona.correo[j+1] != 'g') || (CCusuario.CCPersona.correo[j+2] != 'm') || (CCusuario.CCPersona.correo[j+3] != 'a') || (CCusuario.CCPersona.correo[j+4] != 'i') || (CCusuario.CCPersona.correo[j+5] != 'l') || (CCusuario.CCPersona.correo[j+6] != '.') || (CCusuario.CCPersona.correo[j+7] != 'c') || (CCusuario.CCPersona.correo[j+8] != 'o') || (CCusuario.CCPersona.correo[j+9] != 'm'))
		{
			do
			{
				printf("ERROR; la cuenta de correo ha de ser tipo: @gmail.com");
				printf("\n\n-Introduce tu Correo Electronico: ");
				scanf("%s", &CCusuario.CCPersona.correo);
			}
			while((CCusuario.CCPersona.correo[j] != '@') || (CCusuario.CCPersona.correo[j+1] != 'g') || (CCusuario.CCPersona.correo[j+2] != 'm') || (CCusuario.CCPersona.correo[j+3] != 'a') || (CCusuario.CCPersona.correo[j+4] != 'i') || (CCusuario.CCPersona.correo[j+5] != 'l') || (CCusuario.CCPersona.correo[j+6] != '.') || (CCusuario.CCPersona.correo[j+7] != 'c') || (CCusuario.CCPersona.correo[j+8] != 'o') || (CCusuario.CCPersona.correo[j+9] != 'm'));
		}
	}
	j++;
}
int longitud_correo = j;
				
char correo_pf2[500];
i = 0;

while(fscanf(pf2,"%c",&correo_pf2[i]) != EOF)
{		
	i++;
}
int longitud_cadena = i;
				
k = 0;
j = 0;
i = 0;

for(i = 0 ; i < longitud_cadena ; i++)
{
	if(CCusuario.CCPersona.correo[0] == correo_pf2[i])
	{
		j = i;
						
		for(k = 0 ; k < longitud_correo ; k++)
		{
			if(CCusuario.CCPersona.correo[k] != correo_pf2[j])
			{
				break;
			}
			else
			{
				j++;
			}
								
		}
	}
		
	if(k == longitud_correo)
	{
		printf("\nYa existe una cuenta con este correo\n");
		IniciarSesion();
		return 0;
	}
}
fclose(pf2);
```

Esta parte del código se puede encontrar entre las líneas 255-330 del trabajo, aconsejo analizarlo desde el propio código para ver todas las variables creadas, ya que considero que es más fácil entenderlo.


Explicación: 

Con el primer bucle lo que hago es calcular la longitud introducido por el usuario. La función del segundo bucle consiste en que el usuario no pueda meter un correo que no sea del tipo: _nombre@gmail.com_, cualquier otro tipo de correo no será aceptado y dará problemas. Y por último, el bucle for del final trata de encontrar coincidencias, es decir, a partir del correo introducido por el usuario y del fichero en el cuál se han guardado los correos utilizados en creaciones de cuentas anteriores lo que hago es comprobar si la primera letra del correo introducido por el usuario coincide con alguna letra del fichero, si se encuentra coincidencia pues analizamos las letras posteriores para ver si coinciden todas.  En el momento en el que la variable aleatoria k tenga el mismo valor que la longitud del correo significa que ese correo ya ha sido utilizado anteriormente, ya existiría una cuenta con ese correo introducido.


## Iniciar Sesión

- Comprobación de la existencia de la cuenta

También destaco este fragmento de código por situaciones parecidas a la anterior.

Código:

```
while(fscanf(pf5,"%c",&correo_pf5[i]) != EOF)
{		
	i++;
}
int longitud_cadena = i;
					
k = 0;
j = 0;
i = 0;
					
for(i = 0 ; i < longitud_cadena ; i++)
{
	if(ISusuario.ISpersona.correo[0] == correo_pf5[i])
	{
		j = i;
							
		for(k = 0 ; k < longitud_correo ; k++)
		{
			if(ISusuario.ISpersona.correo[k] != correo_pf5[j])
			{
				break;
			}
			else
			{
				j++;
			}
								
		}
	}
	if(k == longitud_correo)
	{
		int comprobacion = 0;
		int c = 0;
		do
		{
			printf("-Introduce la contrasena: ");
			scanf("%s", &ISusuario.ISpersona.contrasena);
			
			j = 0;
			k = 0;
					
			while(ISusuario.ISpersona.contrasena[k] != '\0')
			{
				k++;
			}
			int longitud_contrasena = k;
				
			int principio_contrasena = i + longitud_correo;
			principio_contrasena = principio_contrasena + 1;
					
					
				
			for(i = 0 ; i < longitud_contrasena ; i++)
			{
				if(ISusuario.ISpersona.contrasena[i] != correo_pf5[principio_contrasena + i])
				{
					break;
				}
						
			}
					
			if(longitud_contrasena == i)
			{
				printf("\nInicio de Sesion completado\n");
				comprobacion = 1;
				menu();
			}
			else
			{
				printf("CONTRASENA INCORRECTA\n\n");
				comprobacion = 0;
				
			}
			c++;
		}
		while((comprobacion != 1) && (c < 3));
		return 0;
	}
	else
	{
		printf("No existe una cuenta con este correo");
		CrearCuenta();
		return 0;
	}
}


```
Esta parte del código se puede encontrar entre las líneas 2635-2755 del trabajo, aconsejo analizarlo desde el propio código para ver todas las variables creadas, ya que considero que es más fácil entenderlo.



# Gonzalo Morcillo García

## Selección de Meses a Comparar

Una vez seleccionada la opción de Comparación en el Menú Principal, aparecerá un Segundo Menú propio de la parte de comparaciones en el que se podrá escoger qué tipo de datos se desea comparar, pudiendo elegir entre Datos Anuales (Parte de mi Compañero Álvaro) y Datos Mensuales (Parte de mi persona).
Este menú se encontrará dentro de la función "f_comparacion_menu" ya que si no se producía un fallo en el que el menú salía duplicado.

Código:

void f_comparacion_menu (char *eleccion_comparacion) /*Funcion Menu de Comparaciones*/ 
{
	char eleccion_comparacion_char;
	
	do /*Seleccion de la Funcion a Realizar */
    {	
        printf("\n");
		printf("Seleccione que datos desea comparar \n");
        printf("a.-Parte de Alvaro \n");
        printf("b.-Comparacion de Datos Mensuales \n");
        printf("c.-Salir al Menu \n ");
        printf("Seleccione la opcion a realizar introduciendo (a | b | c). \n");
        scanf("%c",&eleccion_comparacion_char);
        printf("\n");
        
        *eleccion_comparacion = eleccion_comparacion_char;
        
    } while ((eleccion_comparacion_char!='a')&&(eleccion_comparacion_char!='b')&&(eleccion_comparacion_char!='c'));
}

La funcionalidad de la Comparación de Datos Anuales será explicada con mayor detalle por mi compañero Álvaro en su correspondiente apartado de Github.
Si seleccionamos la opción de salir al menú, se llamará a la función "menu", volviendo de esta manera al Menú Principal.

Código: (Evidentemente, hay un switch-case declarado anteriormente)
 
case 'c': /*Salir al Menu*/
        {
            menu();
        }

Por otro lado, si seleccionamos la opción "Comparación de Datos Mensuales", se abrirá un Menú de Selección de los Meses a Comparar, pudiendo elegir un mes en específico desde el (01/2020) hasta el (04/2023). Esta elección se realizará mediante la función "f_comparación_eleccion_mes".

Código:

case 'b': /* Datos Mensuales */
        {
            int anio_mes_1;

            do /* Seleccion del Anio del Primer Mes */
            {
                printf("Seleccione en que anio se encuentra el mes que quiere comparar: \n");
                printf("2020 \n");
                printf("2021 \n");
                printf("2022 \n");
                printf("2023 \n");
                printf("Indique el anio seleccionado introduciendolo por el teclado (2020 | 2021 | 2022 | 2023) \n");
                scanf("%i",&anio_mes_1);
                printf("\n");
            } while ((anio_mes_1 < 2020)||(anio_mes_1 > 2023));

            int mes_1 = f_comparacion_eleccion_mes (anio_mes_1);


            int anio_mes_2;
            int mes_2;

            do
            {
                do /* Seleccion del Año del Segundo Mes */
                {
                    printf("Seleccione en que anio se encuentra el otro mes que quiere comparar: \n");
                    printf("No seleccione el mismo mes que ha seleccionado anteriormente. \n");
                    printf("2020 \n");
                    printf("2021 \n");
                    printf("2022 \n");
                    printf("2023 \n");
                    printf("Indique el anio seleccionado introduciendolo por el teclado (2020 | 2021 | 2022 | 2023) \n");
                    scanf("%i",&anio_mes_2);
                    printf("\n");
                    } while ((anio_mes_2 < 2020)||(anio_mes_2 > 2023));

                    mes_2 = f_comparacion_eleccion_mes (anio_mes_2);

            } while ((anio_mes_1 == anio_mes_2) && (mes_1 == mes_2));

Función "f_comparacion_eleccion_mes" :

int f_comparacion_eleccion_mes (int comparacion_eleccion_mes_int) /* Funcion Seleccion de Meses a Comparar */ 
{
    int comparacion_eleccion_mes;
    
    if (comparacion_eleccion_mes_int == 2020)
    {       
            do
            {
                printf("Seleccione el mes del que desea comparar los datos: \n");
                printf("1.- Enero 2020 \n");
                printf("2.- Febrero 2020 \n");
                printf("3.- Marzo 2020 \n");
                printf("4.- Abril 2020 \n");
                printf("5.- Mayo 2020 \n");
                printf("6.- Junio 2020 \n");
                printf("7.- Julio 2020 \n");
                printf("8.- Agosto 2020 \n");
                printf("9.- Septiembre 2020 \n");
                printf("10.- Octubre 2020 \n");
                printf("11.- Noviembre 2020 \n");
                printf("12.- Diciembre 2020 \n");
                scanf("%i",&comparacion_eleccion_mes);
                printf("\n");
            } while ((comparacion_eleccion_mes < 1)||(comparacion_eleccion_mes > 12));

    }

    if (comparacion_eleccion_mes_int == 2021)
    {       
            do
            {
                printf("Seleccione el mes del que desea comparar los datos: \n");
                printf("1.- Enero 2021 \n");
                printf("2.- Febrero 2021 \n");
                printf("3.- Marzo 2021 \n");
                printf("4.- Abril 2021 \n");
                printf("5.- Mayo 2021 \n");
                printf("6.- Junio 2021 \n");
                printf("7.- Julio 2021 \n");
                printf("8.- Agosto 2021 \n");
                printf("9.- Septiembre 2021 \n");
                printf("10.- Octubre 2021 \n");
                printf("11.- Noviembre 2021 \n");
                printf("12.- Diciembre 2021 \n");
                scanf("%i",&comparacion_eleccion_mes);
                printf("\n");
            } while ((comparacion_eleccion_mes < 1)||(comparacion_eleccion_mes > 12));

    }

    if (comparacion_eleccion_mes_int == 2022)
    {       
            do
            {
                printf("Seleccione el mes del que desea comparar los datos: \n");
                printf("1.- Enero 2022 \n");
                printf("2.- Febrero 2022 \n");
                printf("3.- Marzo 2022 \n");
                printf("4.- Abril 2022 \n");
                printf("5.- Mayo 2022 \n");
                printf("6.- Junio 2022 \n");
                printf("7.- Julio 2022 \n");
                printf("8.- Agosto 2022 \n");
                printf("9.- Septiembre 2022 \n");
                printf("10.- Octubre 2022 \n");
                printf("11.- Noviembre 2022 \n");
                printf("12.- Diciembre 2022 \n");
                scanf("%i",&comparacion_eleccion_mes);
                printf("\n");
            } while ((comparacion_eleccion_mes < 1)||(comparacion_eleccion_mes > 12));

    }

    if (comparacion_eleccion_mes_int == 2023)
    {       
            do
            {
                printf("Seleccione el mes del que desea comparar los datos: \n");
                printf("1.- Enero 2023 \n");
                printf("2.- Febrero 2023 \n");
                printf("3.- Marzo 2023 \n");
                printf("4.- Abril 2023 \n");
                scanf("%i",&comparacion_eleccion_mes);
                printf("\n");
            } while ((comparacion_eleccion_mes < 1)||(comparacion_eleccion_mes > 4));
    }
    return comparacion_eleccion_mes;
}

## Apertura, Lectura y Cierre de Ficheros

Para poder realizar las comparaciones de cada mes se debe de disponer de la información y los datos del balance de los distintos meses a disposición. Es por eso por lo que se han creado ficheros que contienen dicha información, que ha sido sacada en su totalidad de la pagina web de la Red ELéctrica Española.

## Comparación entre Ambos Meses

# Eduardo Arauz Yllanez

# Ávaro Cuesta Sanz
