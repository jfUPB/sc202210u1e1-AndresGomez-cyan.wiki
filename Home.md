## REPRESENTACION SIMBOLICA DEL PROGRAMA
    int j;
    int value;
    int i;
    int *SCREEN;
    
    while(1){
        if( kbhit() ){
            int j = getch();

            if( j == 70 ){
                value = -1;
                i = 16384;

                while( i < 24576 ){
                    SCREEN[i] = value;
                    i = i + 1;
                }            
            }

            if( j == 67 ){
                value = 0;
                i = 16384;

                while( i < 24576 ){
                    SCREEN[i] = value;
                    i = i + 1;
                }            
            }
        }
    }

![image](https://user-images.githubusercontent.com/83442357/159837320-7ebc6c6c-1b9d-4ec2-a118-ea41a716989e.png)
![image](https://user-images.githubusercontent.com/83442357/159837401-c92d2717-484b-46fb-81fa-2906bf869062.png)
![image](https://user-images.githubusercontent.com/83442357/159837414-f0e95476-db7d-4c80-af68-b9cc43716a5e.png)
![image](https://user-images.githubusercontent.com/83442357/159837419-a15c7958-6468-4402-8491-0b747b254b75.png)
