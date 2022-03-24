## REPRESENTACION SIMBOLICA DEL PROGRAMA
       int teclaf = 70;
    int teclac = 67;

    while(1){
        if( kbhit() ){
            int tecla = getch();
            int *SCREEN;
            int i = 16384;
            int linea = -1;
            
            if( tecla == teclaf ){
                while( i < 24576 ){
                    SCREEN[i] = linea;
                    i = i + 1;
                }            
            }

            if( tecla == 67 ){
                linea = 0;
                while( i < 24576 ){
                    SCREEN[i] = linea;
                    i = i + 1;
                }            
            }
        }
    }

![image](https://user-images.githubusercontent.com/83442357/159855477-6ff92b21-6a6d-4e74-a106-ecbd2768113e.png)
![image](https://user-images.githubusercontent.com/83442357/159855515-f01c22ae-cd24-49f1-aed8-40126b6437c3.png)
![image](https://user-images.githubusercontent.com/83442357/159855558-96d7cdde-fb35-4c7e-a43a-f9efdc5b55c3.png)
![image](https://user-images.githubusercontent.com/83442357/159855579-79776cf0-d857-43b4-a7ec-421487fd2873.png)


