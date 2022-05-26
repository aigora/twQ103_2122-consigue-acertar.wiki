🖥Welcome to the twQ103_2122-consigue-acertar wiki! 🖥

![](https://github.com/aigora/twQ103_2122-consigue-acertar/blob/master/Images/logo.jpeg)

El juego que hemos realizado trata sobre un Escape Room, nosotros nos hemos situado en una oficina cualquiera de Madrid en la que se produce un asesinato, y el jugador debe resolver los diferentes mini juegos implicados en el Escape Room para poder averiguar quien es el asesino. En cada mini juego o prueba mental que superes obtendrás una letra, cuando superes todas las pruebas podrás formar una palabra clave para descubrir quien fue el asesino, y así ganar el juego. 

Las funcionalidades principales del trabajo son los bucles y los ficheros para almacenar los datos y los usuarios en el juego. Los bucles utilizados son principalmente do-while, utilizados para repetir la prueba hasta que el jugador acierte, aunque tambien destaca la aparicion de bucles for, en el caso, por ejemplo, de los ficheros o del mini juego "piedra, papel o tijera", y el bucle switch-case para los usuarios nuevos o previamente registrados. Otras funcionalidades son por ejemplo las estructuras struct, o las funciones, y como no el uso de if-else. Tambien destacamos el uso de la libreria `string.h`.

un ejemplo del uso del bucle do-while es, por ejemplo, en la prueba "ADIVINANZA"

```

            do
            {
                printf("¿Qué entra en el río y no se moja?\n");
                scanf("%s",&respuesta);
                cont=0;
                if(strcmp(solucion,&respuesta) != 0){
                    cont=1;
                }else{
                    cont=0;
                }
            }
            while(cont==1);

```

Ejemplo de bucle for en "piedra, papel o tijera": 

```

    for (i=0;i<1;i++){

     if (c1[i] == 'I' && c2[i] == 'T'){
        printf ("ganas el otro jugador elijio tijera\n");
        printf("la letra obtenida es A\n");
    }

```

Ejemplo de bucle switch-case en "Usuarios"

```

   switch(inicio){
    
   //Vamos a introducir un nuevo usuario:
        
    case 1:
        usuarios[i].registro=i+1;

```

Ejemplo de codigo de la funcionalidad struct: 

```

struct lista{
    char nombre[100];
    char contrasennya[100];
    int registro;
};

```

Ejemplo de funciones, aqui introducimos al usuario en la historia:

`void historia(void);`


Ejemplo de if-else: 

```

             if(strcmp(respDos,&preguntados) != 0){
                    cont=1;
                }else{
                    cont=0;
                }

```



El programa diseñado para este Escape Room es fácil de utilizar, empezamos pidiendo al usuario que se registre si es la primera vez que juega para guardar sus datos, o pidiendo que introduzca su usuario y contraseña si ya ha jugado alguna vez y quiere seguir jugando con su propio usuario. Una vez hecho esto, se introduce al usuario en la historia para que pueda resolver el crimen. En cuanto se introduce al usuario a la historia empieza la investigación y empiezan las pruebas.
Cada prueba consta de 2 o 3 mini juegos bastante fáciles y algunos relativos a la Informática y a la Química, algunos mini juegos de los que se incluyen en el Escape Room son una sopa de letras, un trivial, averiguar el código... y un montón de pruebas mas para conseguir averiguar quien es el asesino. Con cada prueba que completes obtendrás una letra, y cunado completes todas las pruebas podrás formar una palabra con todas las otras obtenidas que te ayudará a averiguar quien es el asesino de la oficina.


Las funciones utilizadas son tres: 
- La primera para introducir al usuario la historia, y contarle como se ha hallado el cuerpo y que debe hacer para descubrir al asesino `void historia(void);`.
- La segunda para introducir el piedra, papel o tijera, y así realizar un mini juego de una forma distinta a los anteriores 
`int piedrapapeltijera(char c1[], char c2[])`.
- La tercera es para pedirla al usuario la prueba final, en la cual se le pide formar la palabra clave para descubrir al asesino con las letras obtenidas tras superar todas las pruebas `int textoUltiPreg()`.


Los ficheros utilizados son para guardar al usuario cuando se registra la primera vez, para así guardar su nombre de usuario y contraseña para cuando quiera volver a jugar poder usar su propio usuario, utilizamos mas ficheros para guardar las soluciones a todos los mini juegos utilizados, es decir, las respuestas del trivial, de las adivinanzas, de la sopa de letras..., para comparar si la respuesta pedida al usuario es igual que la respuesta correcta, la cual se encuentra en el fichero, para compararlas utilizamos la función `strcmp`. 



**Diagrama de flujo**
![](https://github.com/aigora/twQ103_2122-consigue-acertar/blob/master/Images/diagrama%20de%20flujo.jpg)