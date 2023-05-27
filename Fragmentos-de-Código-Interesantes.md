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

Código de la Función "f_comparacion_menu":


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


La funcionalidad de la Comparación de Datos Anuales será explicada con mayor detalle por mi compañero Álvaro en su correspondiente apartado de Github.

Si seleccionamos la opción de salir al menú, se llamará a la función "menu", volviendo de esta manera al Menú Principal.


Por otro lado, si seleccionamos la opción "Comparación de Datos Mensuales", se abrirá un Menú de Selección de los Meses a Comparar, pudiendo elegir un mes en específico desde el (01/2020) hasta el (04/2023). Esta elección se realizará mediante la función "f_comparación_eleccion_mes".

Código (No perteneciente a la función "f_comparacion_menu" pero que interviene en el proceso de selección):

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

Código de la Función "f_comparacion_eleccion_mes" :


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


## Apertura, Lectura y Cierre de Ficheros

Para poder realizar las comparaciones de cada mes se debe de disponer de la información y los datos del balance de los distintos meses a disposición. Es por eso por lo que se han creado ficheros que contienen dicha información, que ha sido sacada en su totalidad de la pagina web de la Red Eléctrica Española.
Para abrir, leer y cerrar cada uno de los ficheros, se ha desarrollado la función "f_comparacion_ficheros". Además, esta función imprime los datos del mes escogido por si se desea tomar algún dato en específico o por si se quiere comprobar que la comparación sea correcta.

Esta función consta de 3336 líneas puesto que abre, lee, redirige y cierra la información de 40 ficheros. Además, en esta función destaca el uso de punteros para extraer los datos de la función para que puedan ser usados en la comparación.

Código (No perteneciente a la función "f_comparacion_ficheros" pero que interviene en el proceso explicado anteriormente):

/*Declaramos las variables necesarias para la funcion de apertura, lectura y cierre de los ficheros*/

            int hidraulica_0, hidraulica_1, eolica_0, eolica_1, solar_fotovoltaica_0, solar_fotovoltaica_1, solar_termica_0, solar_termica_1, otras_renovables_0, otras_renovables_1, residuos_renovables_0, residuos_renovables_1, Generacion_Renovable_0, Generacion_Renovable_1, turbinacion_bombeo_0, turbinacion_bombeo_1, nuclear_0, nuclear_1, ciclo_combinado_0, ciclo_combinado_1, carbon_0, carbon_1, cogeneracion_0, cogeneracion_1, residuos_no_renovables_0, residuos_no_renovables_1, Generacion_No_Renovable_0, Generacion_No_Renovable_1, consumos_en_bombeo_0, consumos_en_bombeo_1, enlace_peninsula_baleares_0, enlace_peninsula_baleares_1, saldo_intercambios_internacionales_0, saldo_intercambios_internacionales_1, Demanda_0, Demanda_1;
    
            f_comparacion_ficheros (anio_mes_1,mes_1, &hidraulica_0, &hidraulica_1, &eolica_0, &eolica_1, &solar_fotovoltaica_0, &solar_fotovoltaica_1, &solar_termica_0, &solar_termica_1, &otras_renovables_0, &otras_renovables_1, &residuos_renovables_0, &residuos_renovables_1, &Generacion_Renovable_0, &Generacion_Renovable_1, &turbinacion_bombeo_0, &turbinacion_bombeo_1, &nuclear_0, &nuclear_1, &ciclo_combinado_0, &ciclo_combinado_1, &carbon_0, &carbon_1, &cogeneracion_0, &cogeneracion_1, &residuos_no_renovables_0, &residuos_no_renovables_1, &Generacion_No_Renovable_0, &Generacion_No_Renovable_1, &consumos_en_bombeo_0, &consumos_en_bombeo_1, &enlace_peninsula_baleares_0, &enlace_peninsula_baleares_1, &saldo_intercambios_internacionales_0, &saldo_intercambios_internacionales_1, &Demanda_0, &Demanda_1);
            
            /*Declaramos las variables y asignamos su valor extraido de los ficheros (mediante punteros) */
            
			/*Primer Mes*/ 
            int datos_mes_1_hidraulica_1 = hidraulica_0;
            int datos_mes_1_eolica_1 = eolica_0;
            int datos_mes_1_solar_fotovoltaica_1 = solar_fotovoltaica_0;
            int datos_mes_1_solar_termica_1 = solar_termica_0;
            int datos_mes_1_otras_renovables_1 = otras_renovables_0;
            int datos_mes_1_residuos_renovables_1 = residuos_renovables_0;
            int datos_mes_1_Generacion_Renovable_1 = Generacion_Renovable_0;
            int datos_mes_1_turbinacion_bombeo_1 = turbinacion_bombeo_0;
            int datos_mes_1_nuclear_1 = nuclear_0;
            int datos_mes_1_ciclo_combinado_1 = ciclo_combinado_0;
            int datos_mes_1_carbon_1 = carbon_0;
            int datos_mes_1_cogeneracion_1 = cogeneracion_0;
            int datos_mes_1_residuos_no_renovables_1 = residuos_no_renovables_0;
            int datos_mes_1_Generacion_No_Renovable_1 = Generacion_No_Renovable_0;
            int datos_mes_1_consumos_en_bombeo_1 = consumos_en_bombeo_0;
            int datos_mes_1_enlace_peninsula_baleares_1 = enlace_peninsula_baleares_0;
            int datos_mes_1_saldo_intercambios_internacionales_1 = saldo_intercambios_internacionales_0;
            int datos_mes_1_Demanda_1 = Demanda_0;
            
            /*Primer Mes Acumuladas*/
            int datos_mes_1_hidraulica_2 = hidraulica_1;
            int datos_mes_1_eolica_2 = eolica_1;
            int datos_mes_1_solar_fotovoltaica_2 = solar_fotovoltaica_1;
            int datos_mes_1_solar_termica_2 = solar_termica_1;
            int datos_mes_1_otras_renovables_2 = otras_renovables_1;
            int datos_mes_1_residuos_renovables_2 = residuos_renovables_1;
            int datos_mes_1_Generacion_Renovable_2 = Generacion_Renovable_1;
            int datos_mes_1_turbinacion_bombeo_2 = turbinacion_bombeo_1;
            int datos_mes_1_nuclear_2 = nuclear_1;
            int datos_mes_1_ciclo_combinado_2 = ciclo_combinado_1;
            int datos_mes_1_carbon_2 = carbon_1;
            int datos_mes_1_cogeneracion_2 = cogeneracion_1;
            int datos_mes_1_residuos_no_renovables_2 = residuos_no_renovables_1;
            int datos_mes_1_Generacion_No_Renovable_2 = Generacion_No_Renovable_1;
            int datos_mes_1_consumos_en_bombeo_2 = consumos_en_bombeo_1;
            int datos_mes_1_enlace_peninsula_baleares_2 = enlace_peninsula_baleares_1;
            int datos_mes_1_saldo_intercambios_internacionales_2 = saldo_intercambios_internacionales_1;
            int datos_mes_1_Demanda_2 = Demanda_1;

            f_comparacion_ficheros (anio_mes_2,mes_2, &hidraulica_0, &hidraulica_1, &eolica_0, &eolica_1, &solar_fotovoltaica_0, &solar_fotovoltaica_1, &solar_termica_0, &solar_termica_1, &otras_renovables_0, &otras_renovables_1, &residuos_renovables_0, &residuos_renovables_1, &Generacion_Renovable_0, &Generacion_Renovable_1, &turbinacion_bombeo_0, &turbinacion_bombeo_1, &nuclear_0, &nuclear_1, &ciclo_combinado_0, &ciclo_combinado_1, &carbon_0, &carbon_1, &cogeneracion_0, &cogeneracion_1, &residuos_no_renovables_0, &residuos_no_renovables_1, &Generacion_No_Renovable_0, &Generacion_No_Renovable_1, &consumos_en_bombeo_0, &consumos_en_bombeo_1, &enlace_peninsula_baleares_0, &enlace_peninsula_baleares_1, &saldo_intercambios_internacionales_0, &saldo_intercambios_internacionales_1, &Demanda_0, &Demanda_1);
            
			/*Segundo Mes*/
            int datos_mes_2_hidraulica_1 = hidraulica_0;
            int datos_mes_2_eolica_1 = eolica_0;
            int datos_mes_2_solar_fotovoltaica_1 = solar_fotovoltaica_0;
            int datos_mes_2_solar_termica_1 = solar_termica_0;
            int datos_mes_2_otras_renovables_1 = otras_renovables_0;
            int datos_mes_2_residuos_renovables_1 = residuos_renovables_0;
            int datos_mes_2_Generacion_Renovable_1 = Generacion_Renovable_0;
            int datos_mes_2_turbinacion_bombeo_1 = turbinacion_bombeo_0;
            int datos_mes_2_nuclear_1 = nuclear_0;
            int datos_mes_2_ciclo_combinado_1 = ciclo_combinado_0;
            int datos_mes_2_carbon_1 = carbon_0;
            int datos_mes_2_cogeneracion_1 = cogeneracion_0;
            int datos_mes_2_residuos_no_renovables_1 = residuos_no_renovables_0;
            int datos_mes_2_Generacion_No_Renovable_1 = Generacion_No_Renovable_0;
            int datos_mes_2_consumos_en_bombeo_1 = consumos_en_bombeo_0;
            int datos_mes_2_enlace_peninsula_baleares_1 = enlace_peninsula_baleares_0;
            int datos_mes_2_saldo_intercambios_internacionales_1 = saldo_intercambios_internacionales_0;
            int datos_mes_2_Demanda_1 = Demanda_0;
            
            /*Segundo Mes Acumuladas*/
            int datos_mes_2_hidraulica_2 = hidraulica_1;
            int datos_mes_2_eolica_2 = eolica_1;
            int datos_mes_2_solar_fotovoltaica_2 = solar_fotovoltaica_1;
            int datos_mes_2_solar_termica_2 = solar_termica_1;
            int datos_mes_2_otras_renovables_2 = otras_renovables_1;
            int datos_mes_2_residuos_renovables_2 = residuos_renovables_1;
            int datos_mes_2_Generacion_Renovable_2 = Generacion_Renovable_1;
            int datos_mes_2_turbinacion_bombeo_2 = turbinacion_bombeo_1;
            int datos_mes_2_nuclear_2 = nuclear_1;
            int datos_mes_2_ciclo_combinado_2 = ciclo_combinado_1;
            int datos_mes_2_carbon_2 = carbon_1;
            int datos_mes_2_cogeneracion_2 = cogeneracion_1;
            int datos_mes_2_residuos_no_renovables_2 = residuos_no_renovables_1;
            int datos_mes_2_Generacion_No_Renovable_2 = Generacion_No_Renovable_1;
            int datos_mes_2_consumos_en_bombeo_2 = consumos_en_bombeo_1;
            int datos_mes_2_enlace_peninsula_baleares_2 = enlace_peninsula_baleares_1;
            int datos_mes_2_saldo_intercambios_internacionales_2 = saldo_intercambios_internacionales_1;
            int datos_mes_2_Demanda_2 = Demanda_1;
            
            /*Impresion de la diferencia de valores del Primer y el Segundo mes*/

            printf("Los valores obtenidos tras realizar la comparacion son: \n");
            printf("\n");

            printf("                     Variacion Mensual (GWh) ||  Variacion Acumulado Anual (GWh)  \n");
                printf("  Hidraulica:                           %i   %i  \n",datos_mes_1_hidraulica_1-datos_mes_2_hidraulica_1, datos_mes_1_hidraulica_2-datos_mes_2_hidraulica_2);
                printf("  Eolica:                               %i   %i  \n",datos_mes_1_eolica_1-datos_mes_2_eolica_1, datos_mes_1_eolica_2-datos_mes_2_eolica_2);
                printf("  Solar Fotovoltaica:                   %i   %i  \n",datos_mes_1_solar_fotovoltaica_1-datos_mes_2_solar_fotovoltaica_1, datos_mes_1_solar_fotovoltaica_2-datos_mes_2_solar_fotovoltaica_2);
                printf("  Solar Termica:                        %i   %i  \n",datos_mes_1_solar_termica_1-datos_mes_2_solar_termica_1, datos_mes_1_solar_termica_2-datos_mes_2_solar_termica_2);
                printf("  Otras Renovables:                     %i   %i  \n",datos_mes_1_otras_renovables_1-datos_mes_2_otras_renovables_1, datos_mes_1_otras_renovables_2-datos_mes_2_otras_renovables_2);
                printf("  Residuos Renovables:                  %i   %i  \n",datos_mes_1_residuos_renovables_1-datos_mes_2_residuos_renovables_1, datos_mes_1_residuos_renovables_2-datos_mes_2_residuos_renovables_2);
                printf("  GENERACION RENOVABLE:                 %i   %i  \n",datos_mes_1_Generacion_Renovable_1-datos_mes_2_Generacion_Renovable_1, datos_mes_1_Generacion_Renovable_2-datos_mes_2_Generacion_Renovable_2);
                printf("  Turbinacion Bombeo:                   %i   %i  \n",datos_mes_1_turbinacion_bombeo_1-datos_mes_2_turbinacion_bombeo_1, datos_mes_1_turbinacion_bombeo_2-datos_mes_2_turbinacion_bombeo_2);
                printf("  Nuclear:                              %i   %i  \n",datos_mes_1_nuclear_1-datos_mes_2_nuclear_1, datos_mes_1_nuclear_2-datos_mes_2_nuclear_2);
                printf("  Ciclo Combinado:                      %i   %i  \n",datos_mes_1_ciclo_combinado_1-datos_mes_2_ciclo_combinado_1, datos_mes_1_ciclo_combinado_2-datos_mes_2_ciclo_combinado_2);
                printf("  Carbon:                               %i   %i  \n",datos_mes_1_carbon_1-datos_mes_2_carbon_1, datos_mes_1_carbon_2-datos_mes_2_carbon_2);
                printf("  Cogeneracion:                         %i   %i  \n",datos_mes_1_cogeneracion_1-datos_mes_2_cogeneracion_1, datos_mes_1_cogeneracion_2-datos_mes_2_cogeneracion_2);
                printf("  Residuos No Renovables:               %i   %i  \n",datos_mes_1_residuos_no_renovables_1-datos_mes_2_residuos_no_renovables_1, datos_mes_1_residuos_no_renovables_2-datos_mes_2_residuos_no_renovables_2);
                printf("  GENERACION NO RENOVABLE:              %i   %i  \n",datos_mes_1_Generacion_No_Renovable_1-datos_mes_2_Generacion_No_Renovable_1, datos_mes_1_Generacion_No_Renovable_2-datos_mes_2_Generacion_No_Renovable_2);
                printf("  Consumos en Bombeo:                   %i   %i  \n",datos_mes_1_consumos_en_bombeo_1-datos_mes_2_consumos_en_bombeo_1, datos_mes_1_consumos_en_bombeo_2-datos_mes_2_consumos_en_bombeo_2);
                printf("  Enlace Peninsula-Baleares:            %i   %i  \n",datos_mes_1_enlace_peninsula_baleares_1-datos_mes_2_enlace_peninsula_baleares_1, datos_mes_1_enlace_peninsula_baleares_2-datos_mes_2_enlace_peninsula_baleares_2);
                printf("  Saldo Intercambios Internacionales::  %i   %i  \n",datos_mes_1_saldo_intercambios_internacionales_1-datos_mes_2_saldo_intercambios_internacionales_1, datos_mes_1_saldo_intercambios_internacionales_2-datos_mes_2_saldo_intercambios_internacionales_2);
                printf("  DEMANDA:                              %i   %i  \n",datos_mes_1_Demanda_1-datos_mes_2_Demanda_1, datos_mes_1_Demanda_2-datos_mes_2_Demanda_2);
                printf("\n");

            break;
        }

Código de la Función "f_comparacion_ficheros" (Solo para un fichero, puesto que el resto se realizan de manera similar):

int i;

    if (anio_mes_void == 2020)
    {
        if (mes_void == 1)
        {
            FILE *plectura_2020_enero;
            plectura_2020_enero = fopen("Ficheros_Comparaciones/2020/2020_enero.csv", "r");
            if (plectura_2020_enero == NULL)
            {
                printf("Error al abrir el fichero de lectura (01/2020).\n");
                printf("\n");
            }
            else
            {
                printf("Fichero de lectura (01/2020) abierto correctamente.\n");
                printf("\n");

                datos_mes enero_2020;

                 for (i = 0; i < N; i++)
                {
                    fscanf(plectura_2020_enero, "%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,", &enero_2020.hidraulica [i], &enero_2020.eolica [i], &enero_2020.solar_fotovoltaica [i], &enero_2020.solar_termica [i], &enero_2020.otras_renovables [i], &enero_2020.residuos_renovables [i], &enero_2020.Generacion_Renovable [i], &enero_2020.turbinacion_bombeo [i], &enero_2020.nuclear [i], &enero_2020.ciclo_combinado [i], &enero_2020.carbon [i],&enero_2020.cogeneracion [i], &enero_2020.residuos_no_renovables [i], &enero_2020.Generacion_No_Renovable [i], &enero_2020.consumos_en_bombeo [i], &enero_2020.enlace_peninsula_baleares [i], &enero_2020.saldo_intercambios_internacionales [i], &enero_2020.Demanda [i]);
                }

                printf("                           Enero 2020 (GWh) ||  Acumulado Anual (GWh)  \n");
                printf("  Hidraulica:                           %i   %i  \n",enero_2020.hidraulica[0], enero_2020.hidraulica[1]);
                printf("  Eolica:                               %i   %i  \n",enero_2020.eolica[0], enero_2020.eolica[1]);
                printf("  Solar Fotovoltaica:                   %i   %i  \n",enero_2020.solar_fotovoltaica[0], enero_2020.solar_fotovoltaica[1]);
                printf("  Solar Termica:                        %i   %i  \n",enero_2020.solar_termica[0], enero_2020.solar_termica[1]);
                printf("  Otras Renovables:                     %i   %i  \n",enero_2020.otras_renovables[0], enero_2020.otras_renovables[1]);
                printf("  Residuos Renovables:                  %i   %i  \n",enero_2020.residuos_renovables[0], enero_2020.residuos_renovables[1]);
                printf("  GENERACION RENOVABLE:                 %i   %i  \n",enero_2020.Generacion_Renovable[0], enero_2020.Generacion_Renovable[1]);
                printf("  Turbinacion Bombeo:                   %i   %i  \n",enero_2020.turbinacion_bombeo[0], enero_2020.turbinacion_bombeo[1]);
                printf("  Nuclear:                              %i   %i  \n",enero_2020.nuclear[0], enero_2020.nuclear[1]);
                printf("  Ciclo Combinado:                      %i   %i  \n",enero_2020.ciclo_combinado[0], enero_2020.ciclo_combinado[1]);
                printf("  Carbon:                               %i   %i  \n",enero_2020.carbon[0], enero_2020.carbon[1]);
                printf("  Cogeneracion:                         %i   %i  \n",enero_2020.cogeneracion[0], enero_2020.cogeneracion[1]);
                printf("  Residuos No Renovables:               %i   %i  \n",enero_2020.residuos_no_renovables[0], enero_2020.residuos_no_renovables[1]);
                printf("  GENERACION NO RENOVABLE:              %i   %i  \n",enero_2020.Generacion_No_Renovable[0], enero_2020.Generacion_No_Renovable[1]);
                printf("  Consumos en Bombeo:                   %i   %i  \n",enero_2020.consumos_en_bombeo[0], enero_2020.consumos_en_bombeo[1]);
                printf("  Enlace Peninsula-Baleares:            %i   %i  \n",enero_2020.enlace_peninsula_baleares[0], enero_2020.enlace_peninsula_baleares[1]);
                printf("  Saldo Intercambios Internacionales::  %i   %i  \n",enero_2020.saldo_intercambios_internacionales[0], enero_2020.saldo_intercambios_internacionales[1]);
                printf("  DEMANDA:                              %i   %i  \n",enero_2020.Demanda[0], enero_2020.Demanda[1]);
                printf("\n");

                *hidraulica_0 = enero_2020.hidraulica[0];
                *hidraulica_1 = enero_2020.hidraulica[1];
                *eolica_0 = enero_2020.eolica[0];
                *eolica_1 = enero_2020.eolica[1];
                *solar_fotovoltaica_0 = enero_2020.solar_fotovoltaica[0];
                *solar_fotovoltaica_1 = enero_2020.solar_fotovoltaica[1];
                *solar_termica_0 = enero_2020.solar_termica[0];
                *solar_termica_1 = enero_2020.solar_termica[1];
                *otras_renovables_0 = enero_2020.otras_renovables[0];
                *otras_renovables_1 = enero_2020.otras_renovables[1];
                *residuos_renovables_0 = enero_2020.residuos_renovables[0];
                *residuos_renovables_1 = enero_2020.residuos_renovables[1];
                *Generacion_Renovable_0 = enero_2020.Generacion_Renovable[0];
                *Generacion_Renovable_1 = enero_2020.Generacion_Renovable[1];
                *turbinacion_bombeo_0 = enero_2020.turbinacion_bombeo[0];
                *turbinacion_bombeo_1 = enero_2020.turbinacion_bombeo[1];
                *nuclear_0 = enero_2020.nuclear[0];
                *nuclear_1 = enero_2020.nuclear[1];
                *ciclo_combinado_0 = enero_2020.ciclo_combinado[0];
                *ciclo_combinado_1 = enero_2020.ciclo_combinado[1];
                *carbon_0 = enero_2020.carbon[0];
                *carbon_1 = enero_2020.carbon[1];
                *cogeneracion_0 = enero_2020.cogeneracion[0];
                *cogeneracion_1 = enero_2020.cogeneracion[1];
                *residuos_no_renovables_0 = enero_2020.residuos_no_renovables[0];
                *residuos_no_renovables_1 = enero_2020.residuos_no_renovables[1];
                *Generacion_No_Renovable_0 = enero_2020.Generacion_No_Renovable[0];
                *Generacion_No_Renovable_1 = enero_2020.Generacion_No_Renovable[1];
                *consumos_en_bombeo_0 = enero_2020.consumos_en_bombeo[0];
                *consumos_en_bombeo_1 = enero_2020.consumos_en_bombeo[1];
                *enlace_peninsula_baleares_0 = enero_2020.enlace_peninsula_baleares[0];
                *enlace_peninsula_baleares_1 = enero_2020.enlace_peninsula_baleares[1];
                *saldo_intercambios_internacionales_0 = enero_2020.saldo_intercambios_internacionales[0];
                *saldo_intercambios_internacionales_1 = enero_2020.saldo_intercambios_internacionales[1]; 
                *Demanda_0 = enero_2020.Demanda[0];
                *Demanda_1 = enero_2020.Demanda[1];
            }

            fclose(plectura_2020_enero);
        }

## Comparación entre Ambos Meses
La comparación consiste en la diferencia de los datos de ambos meses pudiendo así comparar si han incrementado o disminuido los valores de los balances específicos de cada mes y los acumulados.
En la comparación aparecen 18 parámetros:
- Energía Hidráulica 
- Energía Eólica
- Energía Solar Fotovoltaica
- Energía Solar Térmica
- Otras Energías Renovables
- Residuos Renovables 
- Generación de Energía Renovable
- Energía de Turbinación de Bombeo
- Energía Nuclear
- Energía de Ciclo Combinado
- Energía de Carbón
- Energía de Cogeneración
- Residuos No Renovables
- Generación de Energía No Renovable
- Consumos en Bombeo
- Enlace entre Península y Baleares
- Saldo de Intercambios Internacionales 
- Demanda

Código:
/*Impresion de la diferencia de valores del Primer y el Segundo mes*/

            printf("Los valores obtenidos tras realizar la comparacion son: \n");
            printf("\n");

            printf("                     Variacion Mensual (GWh) ||  Variacion Acumulado Anual (GWh)  \n");
                printf("  Hidraulica:                           %i   %i  \n",datos_mes_1_hidraulica_1-datos_mes_2_hidraulica_1, datos_mes_1_hidraulica_2-datos_mes_2_hidraulica_2);
                printf("  Eolica:                               %i   %i  \n",datos_mes_1_eolica_1-datos_mes_2_eolica_1, datos_mes_1_eolica_2-datos_mes_2_eolica_2);
                printf("  Solar Fotovoltaica:                   %i   %i  \n",datos_mes_1_solar_fotovoltaica_1-datos_mes_2_solar_fotovoltaica_1, datos_mes_1_solar_fotovoltaica_2-datos_mes_2_solar_fotovoltaica_2);
                printf("  Solar Termica:                        %i   %i  \n",datos_mes_1_solar_termica_1-datos_mes_2_solar_termica_1, datos_mes_1_solar_termica_2-datos_mes_2_solar_termica_2);
                printf("  Otras Renovables:                     %i   %i  \n",datos_mes_1_otras_renovables_1-datos_mes_2_otras_renovables_1, datos_mes_1_otras_renovables_2-datos_mes_2_otras_renovables_2);
                printf("  Residuos Renovables:                  %i   %i  \n",datos_mes_1_residuos_renovables_1-datos_mes_2_residuos_renovables_1, datos_mes_1_residuos_renovables_2-datos_mes_2_residuos_renovables_2);
                printf("  GENERACION RENOVABLE:                 %i   %i  \n",datos_mes_1_Generacion_Renovable_1-datos_mes_2_Generacion_Renovable_1, datos_mes_1_Generacion_Renovable_2-datos_mes_2_Generacion_Renovable_2);
                printf("  Turbinacion Bombeo:                   %i   %i  \n",datos_mes_1_turbinacion_bombeo_1-datos_mes_2_turbinacion_bombeo_1, datos_mes_1_turbinacion_bombeo_2-datos_mes_2_turbinacion_bombeo_2);
                printf("  Nuclear:                              %i   %i  \n",datos_mes_1_nuclear_1-datos_mes_2_nuclear_1, datos_mes_1_nuclear_2-datos_mes_2_nuclear_2);
                printf("  Ciclo Combinado:                      %i   %i  \n",datos_mes_1_ciclo_combinado_1-datos_mes_2_ciclo_combinado_1, datos_mes_1_ciclo_combinado_2-datos_mes_2_ciclo_combinado_2);
                printf("  Carbon:                               %i   %i  \n",datos_mes_1_carbon_1-datos_mes_2_carbon_1, datos_mes_1_carbon_2-datos_mes_2_carbon_2);
                printf("  Cogeneracion:                         %i   %i  \n",datos_mes_1_cogeneracion_1-datos_mes_2_cogeneracion_1, datos_mes_1_cogeneracion_2-datos_mes_2_cogeneracion_2);
                printf("  Residuos No Renovables:               %i   %i  \n",datos_mes_1_residuos_no_renovables_1-datos_mes_2_residuos_no_renovables_1, datos_mes_1_residuos_no_renovables_2-datos_mes_2_residuos_no_renovables_2);
                printf("  GENERACION NO RENOVABLE:              %i   %i  \n",datos_mes_1_Generacion_No_Renovable_1-datos_mes_2_Generacion_No_Renovable_1, datos_mes_1_Generacion_No_Renovable_2-datos_mes_2_Generacion_No_Renovable_2);
                printf("  Consumos en Bombeo:                   %i   %i  \n",datos_mes_1_consumos_en_bombeo_1-datos_mes_2_consumos_en_bombeo_1, datos_mes_1_consumos_en_bombeo_2-datos_mes_2_consumos_en_bombeo_2);
                printf("  Enlace Peninsula-Baleares:            %i   %i  \n",datos_mes_1_enlace_peninsula_baleares_1-datos_mes_2_enlace_peninsula_baleares_1, datos_mes_1_enlace_peninsula_baleares_2-datos_mes_2_enlace_peninsula_baleares_2);
                printf("  Saldo Intercambios Internacionales::  %i   %i  \n",datos_mes_1_saldo_intercambios_internacionales_1-datos_mes_2_saldo_intercambios_internacionales_1, datos_mes_1_saldo_intercambios_internacionales_2-datos_mes_2_saldo_intercambios_internacionales_2);
                printf("  DEMANDA:                              %i   %i  \n",datos_mes_1_Demanda_1-datos_mes_2_Demanda_1, datos_mes_1_Demanda_2-datos_mes_2_Demanda_2);
                printf("\n");

# Eduardo Arauz Yllanez

# Ávaro Cuesta Sanz
