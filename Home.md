# BIENVENIDOS A ESCAPE ROOM LEGENDS
![logo](https://user-images.githubusercontent.com/79969798/170064756-b21128bd-cb05-4153-9337-5a418c1fd9e2.png)

En ESCAPE ROOM LEGENDS el jugador se verá inmerso en un mundo que pondrá a prueba su paciencia y sus habilidades.
Estas habilidades serán necesarias para superar diversos retos y pruebas que se interpondrán en tu camino a la victoria. En cada habitación el jugador se enfrentara a enigmas, códigos y juegos que deberá superar para pasar a la siguiente habitación. Una vez atravieses la última puerta habrás vencido a nuestro Escape Room...
Sin nada más que añadir... ¡¡¡QUE COMIENCE EL ESCAPE ROOM!!!

# FUNCIONES PRINCIPALES UTILIZADAS EN EL PROGRAMA

```
int ice_cave();
int candado();
int laberinto();
int enigmas1();
int habitacion(void );
```
Estas funciones Se encargan de ejecutar las pruebas que el jugador debe realizar en el Escape Room.

- `int ice_cave();` : Se encarga de ejecutar la primera prueba de una habitación con suelo resbaladizo.

- `int candado();` : Se encarga de ejecutar la prueba del candado, donde el usuario debe adivinar los números que lo abren.

- `int laberinto();` : Se encarga de ejecutar la prueba del laberinto, en esta prueba el jugador deberá hallar 3 monedas y posteriormente la salida.

- `int enigmas1();` : Se encarga de ejecutar una serie de pruebas en donde hay 2 habitaciones y debes resolver los acertijos y enigmas que hay en ellas para poder pasar a la última prueba.

- `int habitacion(void );` : Se encarga de ejecutar una prueba de inspección, donde tendrás que buscar en distintos objetos de la habitación, la contraseña para poder abrir la puerta. 

# FUNCIONES NECESARIAS PARA EL FUNCIONAMIENTO DEL PROGRAMA.

```
void imprimefn(char *pf,int x,int y,int xmax,int xmin,int ymax,int ymin,int N)
{
//el puntero pf apunta a la matriz de caracteres que queremos imprimir
    for(int i=xmin; i<xmax; i++)
    {
        //usamos este bucle for  para ddar el doble de grosor a los bloques
        for(int k=0; k<2; k++)
        {
            for(int j=ymin; j<ymax; j++)
            {
                /*como el mapa en la matriz esta por asi decirlo encriptado lo desencriptamos con este if else
                si las coordenadas a dibujar coinciden con las del jugador no imprimimos nada , si estas coinciden
                con una M imprimimos una pared y si estas coinciden con un . imprimimos el fondo*/
                if(x==i&&y==j) printf("    ");
                else
                {
                    if(*(pf + i*N + j )=='M')printf("%c%c%c%c", 219,219,219,219);
                    if(*(pf + i*N + j )=='.')printf("%c%c%c%c", 177,177,177,177);
                    if(*(pf + i*N + j )=='/')printf("%c%c%c%c", 178,178,178,178);
                }
            }
            printf("\n");
        }
    }
}
```
- `void imprimefn(char *pf,int x,int y,int xmax,int xmin,int ymax,int ymin,int N)` : Esta función es necesaria para imprimir las pruebas del laberinto y del suelo resbaladizo.

```
void imprime(FILE *pf,int solucion)
{
    printf("\n\n\n\n\n\n\n\n\n\n\n\n\n");//la funciojn imprime muestra en pantalla el contenido de un fichero que le haya sido dado.
    char foto;
    while(fscanf(pf, "%c",&foto) !=EOF )
    {
        //los ficheros tienen caracteres clave por asi decirlo que pretenden realizar una accion que no se puede realizar desde el fichero como es el caso de 'º' que indica que se ha de realizar una poausa de un segundo
        //hay otros carcteres como '%' que pretenden imprimir en pantalla numeros que haya introducido el usuario que no estan almacenados en el fichero
        if(foto=='º') delay(1);
        else if(foto=='^')delay(0.5);
        else if(foto=='%') printf("%i", solucion/1000);
        else if(foto=='#') printf("%i", (solucion%1000)/100);
        else if(foto=='+') printf("%i", (solucion%100)/10);
        else if(foto=='&') printf("%i", (solucion%10));
        else printf("%c",foto);
    }
}
```

- `void imprime(FILE *pf,int solucion)` : Esta función es necesaria para imprimir los ficheros que se utilizan en las prueba suelo resbaladizo, laberinto, la habitación de la inspección y también para imprimir el menú inicio.

```
void casa(void )
{
    FILE *pf;
    pf = fopen("Proyecto/Puerta Entrada.txt", "r"); //Esta función imprime una imagen guardada en un fichero, que se imprimirá mediante la función imprime
    imprime(pf,0);
    fclose(pf);
}
``` 
- `void casa(void )` : Esta función imprime la casa en donde se le pregunta al usuario si desea ingresar para comenzar el Escape Room.

```
void oscuridad1(void )
{
    FILE *pf;
    pf=fopen("Proyecto/Oscuridad.txt", "r"); //Esta funcion imprime una imagen guardada en un fichero, que se imprimira mediante la funcion imprime
    imprime(pf,0);
    getch();
    delay(1);
    printf("\n\n\n\n");
}
``` 

- `void oscuridad1(void )` : Esta función imprime un fichero que contiene la introducción y las instrucciones para realizar la prueba de suelo resbaladizo.

```
void imprime1(FILE *pf,int solucion)
{
    //la funciojn imprime muestra en pantalla el contenido de un fichero que le haya sido dado.
    char foto;
    while(fscanf(pf, "%c",&foto) !=EOF )
    {
    printf("%c",foto);
    }
    printf("\n");
    fclose(pf);
}

```
- `void imprime1(FILE *pf,int solucion)` : Esta función es necesaria para imprimir los ficheros de las pruebas de las puertas de los enigmas y acertijos que se ejecutan en la función enigmas.

```
void delay(float number_of_seconds)
{
    // Converting time into milli_seconds
    int milli_seconds = 1000 * number_of_seconds;
    // Storing start time
    clock_t start_time = clock();
    // looping till required time is not achieved
    while (clock() < start_time + milli_seconds)
        ;
}
```
- `void delay(float number_of_seconds)` : Esta función es necesaria para crear pausas antes de que se ejecute una acción en el programa, la hemos utilizado bastante.

# FUNCION MAIN 

```
int main()
{
char usuario[20];
/*ejecutamos el menu principal , si el usuario no cambia la dificultad esta sera facil
 la variable dificultad lo que haces es que cuanto mayor dificultad haya menos puntos recibe el usuario por prueba*/
float dificultad=carga();
//imprimimos 10000 saltos de linea ya para llegar al final de el ejecutador del programa ya que asi las imagenes se ven mas fluidas
float puntuacion=0;
delay(1);
casa();
char a;
while((a!='1')){
 scanf("%c" , &a );
 if(a=='2'){
    printf("estas seguro?                                                                   1:no,quiero entrar      2:si  \n");
    scanf(" %c" , &a );
    if(a=='2')return 0;
 }
}
puntuacion = puntuacion  + (50-ice_cave()*dificultad);
puntuacion = puntuacion  + (60-candado()*dificultad);
puntuacion = puntuacion  + (300-laberinto()*dificultad);
puntuacion = puntuacion  + (500-enigmas1()*dificultad);
puntuacion = puntuacion  + (100-habitacion()*dificultad);

printf("\n\n\n\nEscribe tu nombre\n\n\n");
scanf("%s",usuario);
highscore(usuario,dificultad*10,puntuacion);
    return 0 ;

}
```
- `int main()` : Esta es la función encargada de ejecutar todo el programa de principio a fin, en ella se encuentran las anteriormente nombradas funciones principales del programa. 
