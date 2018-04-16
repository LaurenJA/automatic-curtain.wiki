The main program of this project is based on c++, you can find the code through this link:[Code](https://github.com/LaurenJA/automatic-curtain/tree/develop/code) 
The tests of sensors and communication with GUI are separately,you can find the code through here:[Test](https://github.com/LaurenJA/automatic-curtain/tree/develop/code/test). Proximity sensor:[APDS9960](https://github.com/LaurenJA/automatic-curtain/tree/develop/code/test/APDS9960).Motor controller:[L293D](https://github.com/LaurenJA/automatic-curtain/tree/develop/code/test/L293D).Light sensor:[OPT3001](https://github.com/LaurenJA/automatic-curtain/tree/develop/code/test/opt3001).UDP:[UDP](https://github.com/LaurenJA/automatic-curtain/tree/develop/code/test/udp).

The required software is provided within the code folder. This can be compiled and executed on the Raspberry pi by using the command:   
```
make    
```
```
./server
```

The proximity sensor test video is here[Proximity sensor](https://www.youtube.com/watch?v=Cixf-AEmVxM)

The light sensot test video is here[Light sensor OPT3001](https://www.youtube.com/watch?v=mEhcnu6SsQE)

The motor test video is here, although this video only show this motor run in one way,the code can achieve forward and reverse at the same time.[motor test](https://www.youtube.com/watch?v=dMZYlgib1I4)