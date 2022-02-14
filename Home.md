# Visualización y Storytelling
## Dashboard 2: visualización y documentación para narrar a un equipo de trabajo
### Modelar los datos  

Variables en la base de datos original, variables transformadas y descripciones:

![](https://github.com/lduranb/VST/blob/main/Capture1.PNG)

### Modelado de datos
Los datos modelas fueron:
* Salario total anual:   Annual salary
Primero se convierten todas las monedas a COP en la variable Annual salary (COP):
![](https://github.com/lduranb/VST/blob/main/Capture2.PNG)
* Compensación salarial: Other monetary comp
Se procede de igual forma con Compensation:
![](https://github.com/lduranb/VST/blob/main/Capture3.PNG)
Y se eliminan los nulls en la variable Monetary comp
* Países:                Country:
Con el campo países se realiza la limpieza se renombra la variable Country como País -Sucio y se almacenan los datos trasnformados en Country:
![](https://github.com/lduranb/VST/blob/main/Capture4.PNG)
* Género:                Genre
Finalmente con la variable género se agrupa en un solo campo a quienes respodieron otro género o no quiere responder:

![](https://github.com/lduranb/VST/blob/main/Capture5.PNG)
* No se transformó la variable City dada su extensión y de acuerdo con el diseño del tablero no se requería un nivel de desagregación de ciudad.

### Diseño del tablero
Finalmente para alimentar el tablero se utilizan las variables transformadas:
* Total Annual Salary
* Country
* GenderTotal
* Industry
* Overall years of professional experience
Para construir el tablero se configuran los campos así:
* Mapa:
![](https://github.com/lduranb/VST/blob/main/Capture6.PNG)
Barras verticales:
![](https://github.com/lduranb/VST/blob/main/Capture7.PNG)
Barras horizontales:
![](https://github.com/lduranb/VST/blob/main/Capture8.PNG)
## Finalmente el tablero diseñado:
![](https://github.com/lduranb/VST/blob/main/Capture9.PNG)

[**Dash Board Interactivo Ask a Manager Survey 2021**](https://datastudio.google.com/s/g6DhNufgaDE)
