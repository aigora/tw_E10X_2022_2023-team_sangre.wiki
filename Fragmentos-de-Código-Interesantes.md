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

## Apertura, Lectura y Cierre de Ficheros

## Comparación entre Ambos Meses

# Eduardo Arauz Yllanez

# Ávaro Cuesta Sanz
