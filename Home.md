> > > # TALLER DE CONSULTA - FUNCIONES ANÓNIMAS
***
## NOMBRE: Juan Pablo Landi
***
## FECHA: 29-10-2024
***
### ¿Qué son las funciones anónimas y como se la puede implementar?
***
Las funciones sin nombre (también denominadas funciones lambda o anónimas) son una característica muy valiosa para describir funciones de forma precisa, evitando la necesidad de especificar un nombre explícito para ellas. Una función anónima es una función que no se guarda en un archivo de programa, sin embargo, se vincula con una variable de tipo de datos denominada funcion_handle. Las funciones anónimas tienen la capacidad de acoger múltiples entradas y proporcionar una salida. Solo pueden incluir una instrucción que pueda ser ejecutada, estas funciones se las utiliza generalmente en casos donde es requerido pasar una función como parámetro a otra función.
En Scala, las funciones sin nombre, o funciones anónimas, se implementan de una forma más compacta utilizando la notación de flecha (=>).
***
val = sum (n: Int, m: Int) => n + m;    En este caso la variable SUM almacena la función anónima que devuelve la suma de ambos valores
***
En comparación con la anterior función sin nombre, la función normalmente se la definiría de la siguiente manera:
***
def sum (n: Int, m: Int): Int = { n + m }
***
![image](https://github.com/user-attachments/assets/adddbfe5-9071-46cd-ba71-3e65f1eb7076)

