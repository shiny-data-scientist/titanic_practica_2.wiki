# Bienvenido a la Wiki!

## Explicación de los ficheros

El repositorio contiene dos ficheros con los datos de los pasajeros del Titanic extraídos de la competición de [kaggle](https://www.kaggle.com/c/titanic). Los ficheros son los siguientes:


---
[train.csv](https://github.com/shiny-data-scientist/titanic_practica_2/blob/master/data/train.csv): El fichero de train contiene los datos en crudo extraídos de la competición y contiene la siguiente información:

- **PassagerId**: Identifica a cada pasejero por un identificador.   
- **Survived**: Especifica si un pasajero sobrevivió (1) o no (0).
- **Pclass**: Indica la clase en que un pasajero viajaba. 
- **Name**: Nombre del pasajero.
- **Sex**: Sexo del pasajero.  
- **Age**: Edad del pasajero en años. 
- **SibSp**: Número de familiares o cónyugues a bordo.  
- **Parch**: Número padres e hijos a bordo. 
- **Ticket**. Número de ticket del pasajero. 
- **Fare**: Precio del ticket en dolares. 
- **Cabin**: Número de cabina del pasajero.  
- **Embarked**: Lugar de embarque del pasajero.

Este fichero contiene algunos valores perdidos o erroneos en algunas de sus variables y un total de 891 registros. La variable **Age** contiene un total de 177 valores NA. Además, las variables **Cabin** y **Embarked** tienen un total de 687 y 2  valores vacios respectivamente. Por otro lado, los ceros pueden ser un valor aceptable en variables como **Survived** indicando que el pasajero no sobrevivió, en **SibSp** indicando el número de familiares o cónyugues, o en **Parch** indicando el número de padres e hijos. Sin embargo, los 15 valores 0 de la variable **Fare** carecen de sentido, así que serán tratados como valores perdidos. 


---
[train_clean_data.csv](https://github.com/shiny-data-scientist/titanic_practica_2/blob/master/data/titanic_clean_data.csv): Este fichero contiene los datos limpios y procesados para gestionar los valores perdidos y extremos del fichero crudo. Contiene las siguientes variables:

- **PassagerId**: Identifica a cada pasejero por un identificador.   
- **Survived**: Especifica si un pasajero sobrevivió (1) o no (0).
- **Pclass**: Indica la clase en que un pasajero viajaba. 
- **Name**: Nombre del pasajero.
- **Sex**: Sexo del pasajero.  
- **Age**: Variable categórica que indica si el pasajero era niño, adulto o edad no especificada. 
- **Parents**: Número de familiares o cónyugues y padres e hijos a bordo. 
- **Ticket**. Número de ticket del pasajero. 
- **Fare**: Transformación del precio del ticket en dolares mediante la función BoxCox. 
- **Cabin**: Variable categórica que indica si el pasajero viajaba o no con cabina.  
- **Embarked**: Lugar de embarque del pasajero.

Este fichero no contiene valores perdidos o vacíos. Para consultar el procesado del fichero dírigase al [fichero de salida html](https://github.com/shiny-data-scientist/titanic_practica_2/blob/master/R_environment_files/Titanic.html) o [pdf](https://github.com/shiny-data-scientist/titanic_practica_2/blob/master/R_environment_files/Titanic.pdf) dónde están todos los pasos detallados y el respectivo código de R.

