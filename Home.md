🖥Welcome to the twQ103_2122-consigue-acertar wiki! 🖥

(imagen del logo)

El juego que hemos realizado trata sobre un Escape Room, nosotros nos hemos situado en una oficina cualquiera de Madrid en la que se produce un asesinato, y el jugador debe resolver los diferentes mini juegos implicados en el Escape Room para poder averiguar quien es el asesino. En cada mini juego o prueba mental que superes obtendrás una letra, cuando superes todas las pruebas podrás formar una palabra clave para descubrir quien fue el asesino, y así ganar el juego. 

Las funcionalidades principales del trabajo son los bucles y los ficheros para almacenar los datos y los usuarios en el juego. Los bucles utilizados son principalmente do-while, utilizados para repetir la prueba hasta que el jugador acierte, aunque tambien destaca la aparicion de bucles for, en el caso por ejemplo de los ficheros o del mini juego "piedra, papel o tijera", y el bucle switch-case para los usuarios nuevos o previamente registrados. Otras funcionalidades son por ejemplo las estructuras struct, o las funciones, y como no el uso de if-else. Tambien destacamos el uso de la libreria `string.h`.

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






