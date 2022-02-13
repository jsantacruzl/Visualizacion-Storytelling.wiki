_La siguiente entrada tiene como objetivo resumir el proceso seguido para la elaboración de la tarea 2 del curso de Visualización y Storytelling de la Maestría en Inteligencia Analítica de Datos (MIAD) de la Universidad de los Andes._

**Trabajo Elaborado por: Johan Steven Santacruz**

[Archivo original de datos](https://github.com/jsantacruzl/Visualizacion-Storytelling/blob/main/Ask%20A%20Manager%20Salary%20Survey%202021%20(Responses).xlsx)

# Variables en base de datos original

| Variable  |Tipo   |  Descripción |
|---|---|---|
| How old are you?  | Texto  | Rango de edades con límite superior e inferior  |
|  Industry |  Texto  |  Industria para la que trabaja actualmente el manager |
|  Job title | Texto  |  Cargo actual del manager |
| Additional context on job title  | Texto  | Información adicional sobre trabajos alternativos etc.  |
| Annual salary  | Numérico  | Salario bruto anual  |
| Other monetary comp  | Numérico  | Otros ingresos anuales. Pueden ser de diversas fuentes (rendimientos financieros, bonos etc)  |
| Currency  |  Texto | Moneda del salario (USD, EUR, COP etc)  |
|Currency - other   | Texto  | Moneda de los otros ingresos (USD, EUR, COP etc)   |
| Additional context on income  |  Texto | Comentarios adicionales sobre los ingresos adicionales.  |
| Country  | Texto  | País en el cual labora el manager  |
| State  | Texto  |  Estado o Provincia en la cual labora el manager |
| City  |  Texto |  Ciudad en la cual labora el manager |
| Overall years of professional experience  | Texto |  Rango de años de experiencia general con límite superior e inferior |
| Years of experience in field  | Texto |  Rango de años de experiencia específica con límite superior e inferior  |
| Highest level of education completed  | Texto  | Máximo nivel académico alcanzado por el manager  |
| Gender  | Texto  | Género del manager  |
| Race  | Texto  | Raza con la cual se identifica el manager  |

# Variables luego de Modelado

| Variable | Traducción |  Tipo Variable |
|---|---|---|
| How old are you?  | Edad | Original-Base  |
|  Industry |  Industria |  Original-Base |
|  Job title | Cargo |  Original-Base |
| Additional context on job title  | InfoAdicionalCargo | Original-Base  |
| Annual salary  | SalarioAnual | Original-Base  |
| Other monetary comp  | OtrosIngresos | Original-Base  |
| Currency  |  MonedaSalario | Original-Base  |
|Currency - other   | MonedaOtrosIngresos | Original-Base   |
| Additional context on income  |  InfoAdicionalIngresos | Original-Base  |
| Country  | País | Original-Base  |
| State  | Estado |  Original-Base |
| City  |  Ciudad |  Original-Base |
| Overall years of professional experience  | AñosExperiencia|  Original-Base |
| Years of experience in field  | AñosExperienciaCampo |  Original-Base  |
| Highest level of education completed  | Educación | Original-Base  |
| Gender  | Género | Original-Base  |
| Race  | Raza | Original-Base  |
|   | SalariosAnuales (COP)| Derivada: Se Convierten los salarios (usando la el campo MonedaSalario) a COP. La tasa esta definida en el cálculo y se debe actualizar manualmente si se debe reflejar la tasa más reciente.  |
|   | OtrosIngresos (COP)| Derivada: Se Convierten los otrosingresos (usando la el campo MonedaOtrosIngresos) a COP. La tasa esta definida en el cálculo y se debe actualizar manualmente si se debe reflejar la tasa más reciente.   |
|   | TotalIngresos (COP) | Derivada: La suma de las dos Derivadas previamente explicadas  |

# Procedimiento para la elaboración del Dashboard

1. Limpieza de campos. Se ha identificado que las variables Country y City presentan múltiples inconsistencias relacionadas a valores de Países y Ciudades inexistentes o mal escritos. Para ello, vamos a tomar como ejemplo el proceso seguido para limpiar la columna Country:
 - Se Eliminan espacios al inicio y al final de cada uno de los valores del archivo.
 - Para cada valor mal escrito, se realiza un mapeo que reemplaza los valores erróneos por los correctos, Ejemplo: _test$Country[grepl("NZ", test$Country)]<-"New Zealand"_ Con el anterior comando, se esta reemplazando los valores que el script encuentre como "NZ" por el valor de "New Zealand"
 - Este es un proceso iterativo que llevó al rededor de 2 horas, en el cual se fue limpiando cada uno de los errores que se encontraron en la fuente de datos original (estamos limpiando únicamente la columna Country).
 - Finalmente, guardamos la nueva base depurada en un archivo de excel diferente, que será usado como la base de datos para el tablero en PowerBI.
 - Se adjunta el [script de R](https://github.com/jsantacruzl/Visualizacion-Storytelling/blob/main/SCRIPT_DATA_FIX_R.R) usado para dicha limpieza. 
 - Se deja pendiente el limpiado de la columna State y City, ya que es un proceso que toma muchísimo tiempo y no se cuentan con los recursos necesarios para realizarlo al 100%.

2. Creación de Campos Derivados: Esto se realiza en PBI y se utiliza DAX para la creación de dichas columnas. Se adjunta el codigo realizado en una de ellas a manera de ejemplo (el resto del detalle se puede validar directamente usando PBIDesktop al [descargar el proyecto](https://github.com/jsantacruzl/Visualizacion-Storytelling/blob/main/An%C3%A1lisis%20Salarios%20Managers%20Global.pbix) de esta wiki)

  _SalariosAnuales (COP) = SWITCH(TRUE(),_
  _[MonedaSalario] = "USD" , [SalarioAnual] * 3956.54,_
  _[MonedaSalario] = "CAD" , [SalarioAnual] * 3101.64,_
  _[MonedaSalario] = "GBP" , [SalarioAnual] * 5356.28,_
  _[MonedaSalario] = "EUR" , [SalarioAnual] * 4529.90,_
  _[MonedaSalario] = "AUD/NZD" , [SalarioAnual] * 2797.49,_
  _[MonedaSalario] = "CHF" , [SalarioAnual] * 4275.53,_
  _[MonedaSalario] = "SEK" , [SalarioAnual] * 432.22,_
  _[MonedaSalario] = "JPY" , [SalarioAnual] * 34.34,_
  _[MonedaSalario] = "ZAR" , [SalarioAnual] * 255.11,_
  _[MonedaSalario] = "HKD" , [SalarioAnual] * 507.06, _
  _[MonedaSalario] = "Other", [SalarioAnual] * 3956.54,_
  _[SalarioAnual])_

3. Creación del tablero de Power BI: Se crean todas las medidas necesarias usando DAX y finalmente se realiza el montaje de la historia planteada. En el primer tab, se presenta a grandes rasgos algunos indicadores globales, como la cantidad de filas (respuestas) que contiene la base. La información se relaciona a cada País (USA es el país con mas información). También se realiza el análisis de promedio de ingresos por industria. En el segundo tab, se presentan otros gráficos adicionales que le permiten entender rápidamente al equipo de trabajo la naturaleza de los datos que se están trabajando.
Dado que no es posible insertar un iframe en la Wiki de Git, se deja el enlace público del tablero para su visualización: [Tablero en PBI Final](https://app.powerbi.com/view?r=eyJrIjoiOGViNmUyZTgtNWE3YS00NWU0LTkwMzYtNjA0M2JlMDczOTlkIiwidCI6ImZhYmQwNDdjLWZmNDgtNDkyYS04YmJiLThmOThiOWZiOWNjYSIsImMiOjR9)

# Actualización de datos en el Dashboard

1. Ejecutar el Script de R de limpiado usando el nuevo archivo de entrada. Esto va a general un nuevo archivo llamado base_limpia. Es posible que en el nuevo archivo se cuenten con escenarios de datos erróneos no contemplados en el script de R. Por favor validar y modificar el script de R de ser necesario.
2. Modificar el archivo de PBI para que use el nuevo archivo xslx generado por R.
3. Si se van a modificar las tasas de cambio de las diferentes monedas a COP, usando DAX se debe modificar el código de las columnas derivadas SalariosAnuales (COP) y OtrosIngresos (COP) manualmente.
4. Modificar la última fecha y hora de actualización de datos de los tabs del archivo de Power BI (esquina superior derecha).

# Próximos pasos (Trabajo pendiente)

1. Limpiar adecuadamente las columnas City y State. Actualmente ambas son georeferenciadas por Power BI, lo cual permite su uso, pero si se quiere mayor certeza en la información, se debe realizar un proceso de limpiado similar al realizado en Country.
2. Revisar/validar datos de Salarios. Hay Managers con salarios anuales muy bajos (menos de 1000 USD o equivalente al año). Esto debe ser validado por alguien con conocimiento en el negocio/sector.
3. Proponer nuevas métricas y charts para el tablero de Power BI.