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


[Tablero en PBI Final](https://app.powerbi.com/view?r=eyJrIjoiOGViNmUyZTgtNWE3YS00NWU0LTkwMzYtNjA0M2JlMDczOTlkIiwidCI6ImZhYmQwNDdjLWZmNDgtNDkyYS04YmJiLThmOThiOWZiOWNjYSIsImMiOjR9)