- **DC Table 생성**


```c
int Sbox[16] = {0xE, 0x3, 0x0, 0x7, 0x2, 0xC, 0xF, 0xB, 0x5, 0xA, 0x6, 0x9, 0x8, 0x1, 0x4, 0xD}; 
//4bits -> 4bits
```

```C
unsigned char inputdiff, outputdiff,X,X_,Y,Y_,count[16]; // 순서대로 입력차분, 출력차분, 평문쌍, 암호문쌍, 출력차분
printf("    0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f\n");
	for (inputdiff = 0; inputdiff < 16; inputdiff++)
	{
		memset(count, 0, 16);
		for (X = 0; X < 16; X++)
		{
			X_ = X ^ inputdiff;
			Y = Sbox[X];
			Y_ = Sbox[X_];
			outputdiff = Y ^ Y_;
			count[outputdiff]++;
		}
		printf("%x ", inputdiff);
		if(inputdiff==0)
			for (i = 0; i < 16; i++)printf(" %d ", count[i]);
		else
			for (i = 0; i < 16; i++)printf("  %d", count[i]);
		printf("\n");
	}
```



<center>DC Table(4-bit -> 4-bit)</center>

<img src="C:\Users\user\AppData\Roaming\Typora\typora-user-images\image-20210505215438639.png" alt="image-20210505215438639" style="zoom:80%;" />

<center>출력 차분의 확률이 고르게 분포되어 있지 않음 => 확률이 높은 차분 경로 생성 가능</center>







- **Toy Cipher에서의 차분 경로 설정**

  - **차분 경로 설정시 고려해야 할 사항**

    1. 차분이 입력되고 확산하는 과정에서 차분의 해밍웨이트 값이  2이상인 차분이 많아질 경우 해당 경로로 이동할 확률이 계속해서 작아지므로, 가능하면 차분의 해밍웨이트 값이 1이거나 차분이  다수의 블록으로 퍼지지 않도록  설정한다. 
    2. 최초 입력차분을 선정할 당시에는 1번을 고려하여 확률이 높고 해밍웨이트 값이 1인 입력차분을 선정하도록 한다. (입력 차분에 따른 출력 차분은 확산과정을 거쳐 다음 Sbox로의 입력 차분이 되므로 출력 차분의 해밍웨이트 값도 고려해야한다. 1번의 내용과 비슷)
    3. 확률이 높은 입력차분을 선정하더라도 해당 입력차분에 대한 출력차분의 확률분포가 고르지 않으면서 특정한 출력차분에 대해서 높은 확률을 갖고있는 입력차분을 선택하여야 한다. 이를 고려한다면 1번 사항을 무시하는 경우가 발생할 수 있다.
    4. 1번을 고려하여 차분을 4개의 블록 중에 몇 번째 블록에 줄 것인지도 적절히 설정한다.

  
  
  
  - **입력 차분 및 차분 경로 설정 **
  
    - 해밍웨이트 값이 1인 입력 차분(<span style="color:red">출력 차분의 확률은 4/16으로 동일</span>)	 
  
      | 입력 차분 | 출력 차분 1 | 출력 차분 2 |
      | :-------: | :---------: | :---------: |
      |   0001    |    1001     |    1111     |
      |   0010    |    0011     |    1100     |
      |   0100    |    1100     |    1111     |
      |   1000    |    0110     |    1011     |
  
      입력 차분의 해밍웨이트 값은 1이지만 입력 차분에 대한 출력 차분들이 동일한 확률을 가지면서 2개 존재한다. 그러므로 (입력차분, 출력차분1)으로 차분경로를 설정하여도 똑같이 높은 확률로 (입력차분, 출력차분2)으로 차분이 흘러갈 수 있기 때문에 위의 입력 차분을 최초 입력 차분으로 쓰기에는 부적절하다. 하지만 차분이 퍼지는 중간과정에서는 위의 입력차분이 발생할 수 있는데, 이때는 해밍웨이트 값이 2를 가지는 출력차분으로 설정하는 것이 적절하다. 
  
      
  
    - 오직 1개의 높은 출력 차분의 확률을 가진 입력 차분(<span style="color:red">출력 차분의 확률은 4/16으로 동일</span>)
  
      |               입력 차분               |               출력 차분                |
      | :-----------------------------------: | :------------------------------------: |
      | <span style ="color:red">1001*</span> | <span style = "color:red">0100*</span> |
      |                 1010                  |                  1010                  |
      |                 1101                  |                  1101                  |
      |                 1110                  |                  1010                  |
  
      입력 차분의 해밍웨이트 값이 1은 아니지만 각각 높은 확률을 가진 입력차분이 오직 1개로 존재하므로 (입력차분, 출력차분)으로 차분이 전파될 확률이 높다. 그런데 출력 차분은 다음 Sbox의 입력 차분이 되기도 하므로 ( 1001, 0100 )이 최초 입력 차분으로 적당한 것 같다. 
  
      
  
    - 입력 차분 `1001` 이 들어갈 블록 설정(<span style="color:red">출력 차분의 확률은 4/16으로 동일</span>)
  
      - 1번째 블록에 차분 `1001` 입력 
  
        <span style = "color:red">암호키 추측에 필요한 출력 차분 : `0000 0000 0000 1100`, `1100 0000 0000 0000`</span>
  
        출력 차분의 확률이 모두 4/16으로 같으므로 차분이 Sbox를 거친 횟수만큼 거듭제곱하면  (4/16)^7=(1/4)^7이고, 확률의 역수에 8배를 곱하여 분석에 필요한 평문쌍의 개수를 결정한다.
  
        차분이 Sbox를 거친 횟수 : 6
  
        설정한 차분 경로로 차분이 전파될 확률 : (4/16)^6
      
        필요한 평문 쌍의 개수:   (4/16)^6 * 8 = 2^15 =32,768 
      
        <img src="C:\Users\user\AppData\Roaming\Typora\typora-user-images\image-20210506181100450.png" alt="00" style="zoom: 67%;" />
      
        <center>#path1</center>

        <img src="C:\Users\user\AppData\Roaming\Typora\typora-user-images\image-20210506170435706.png" alt="1번째 블록 차분" style="zoom: 67%;" />
      
        <center>#path2</center>
      
      - 2번째 블록에 차분 `1001` 입력
      
        <span style = "color:red">암호키 추측에 필요한 출력 차분: `0000 0000 1100 0000`</span>
      
        차분이 Sbox를 거친 횟수 : 6
      
        설정한 차분 경로로 차분이 전파될 확률 : (4/16)^6
      
        필요한 평문 쌍의 개수 : (4/16)^6 * 8 = 2^15 = 32,768
      
        <img src="C:\Users\user\AppData\Roaming\Typora\typora-user-images\image-20210507005408565.png" alt="image-20210507005408565" style="zoom:67%;" />
      
        <center>#path3</center>
      
      - 3번째 블록에 차분 `1001` 입력
      
        <span style = "color:red">암호키 추측에 필요한 출력 차분 : `0000 1100 1100 0000`</span>
      
        차분이 Sbox를 거친 횟수 : 6

        설정한 차분 경로로 차분이 전파될 확률 : (4/16)^6
      
        필요한 평문 쌍의 개수 : (4/16)^6 * 8 = 2^ 15= 32,768
      
        <img src="C:\Users\user\AppData\Roaming\Typora\typora-user-images\image-20210507004155939.png" alt="image-20210507004155939" style="zoom:67%;" />
      
        <center>#path4</center>
      
      - 4번째 블록에 차분 `1001` 입력
      
        <span style = "color:red">암호키 추측에 필요한 출력 차분 : `0000 1100 0000 0000`</span>
      
        차분이 Sbox를 거친 횟수 : 6
      
        설정한 차분 경로로 차분이 전파될 확률 : (4/16)^6
      
        필요한 평문 쌍의 개수 : (4/16)^6 * 8 = 2^ 15= 32,768
      
        <img src="C:\Users\user\AppData\Roaming\Typora\typora-user-images\image-20210507010203693.png" alt="image-20210507010203693" style="zoom:67%;" />

<center>#path5</center>

- **분석 방법**

  마지막 라운드 키를 블록 단위로 앞의 블록부터 4비트 씩 추측한다.

  분석에 사용한 평문 쌍은 16^4= 65,536쌍 모두를 사용했다.

  마지막 라운드 키를 추측하기 위해 필요한 경로는 순서대로 [path2](#path2), [path5](#path5), [path3](#path3), [path1](#path1) 이다.

  설정된 경로로 차분이 전파되지 않은 암호문 쌍을 제거하는 방법으로는 키를 추측하고자 하는 블록에 차분이 발생만 한다면 해당 암호문 쌍을 분석에 이용할 수 있다. 구체적인 차분 비트는 키 추측과정에서 구별할 수 있기 때문이다. 

  암호문을 C, C' 이라 하고, 추측한 라운드 키 4-bit를 key(0~15)라 한다면 invSbox[(C^RK)] ^ invSbox[(C'^RK)] 이 해당 path에서 **`암호키 추측에 필요한 출력 차분`** 과 같다면 추측한 키를 count하여 저장한다. 나머지 암호문쌍에 대해 같은 과정으로 키를 추측하여 count값이 유일하게 높은 RK가 마지막 라운드 키라고 추측할 수 있다.
  
  

- **분석 결과**

  <img src="C:\Users\user\AppData\Roaming\Typora\typora-user-images\image-20210509194924398.png" alt="image-20210509194924398" style="zoom: 67%;" /><img src="C:\Users\user\AppData\Roaming\Typora\typora-user-images\image-20210509195025036.png" alt="image-20210509195025036" style="zoom: 67%;" />
  
  키 추측 결과 2,3,4 번째 블록의 키는 count값이 유일하게 높아서 마지막 라운드 key임을 확인할 수 있지만, 1번째 블록의 key의 경우는 3개의 key의 count값이 근소한 차이를 보여 어느 것이 확실한 key인지를 확신할 수 없다. 1번째 블록의 키가 확실하지 않으므로 다른 차분 경로를 설정하여 다시 추측하도록 한다.
  
  경로를 다시 구성하는 과정은 위의 해밍웨이트 값이 1인 입력차분 비트 표에서 입력차분 4가지를 4번째 블록에서부터 앞에있는 1번째 블록까지 각각 한번씩 넣어 출력 차분이 1번째 블록에만 존재하는 경로를 찾는다. 찾은 결과 2번째 블록에서 입력차분이 `1000`일때  출력차분이 `1000`, 1번째 블록에서 입력차분이 `0010`일 때  출력차분이 `0110`또는`0010`인 차분경로가 유효했다. 각각의 경우에 대해서 순서대로 DC분석을 시행하면 다음과 같다.
  
  <img src="C:\Users\user\AppData\Roaming\Typora\typora-user-images\image-20210509211230869.png" alt="image-20210509211230869" style="zoom:50%;" /><img src="C:\Users\user\AppData\Roaming\Typora\typora-user-images\image-20210509211306772.png" alt="image-20210509211306772" style="zoom:50%;" /><img src="C:\Users\user\AppData\Roaming\Typora\typora-user-images\image-20210509211409901.png" alt="image-20210509211409901" style="zoom:50%;" />
  
  앞의 2가지 경로에 대한 분석결과는 상위 count값들이 근소한 차이를 갖고 있지만, 마지막 경로에 대한 분석결과는 a의 count값이 다른 key들의 count값에 비해 유난히 큼을 알 수 있고, 이 수치는 a가 옳은 키임을 알려준다. 
  
- **마지막 라운드 키**

  **0xaa71**



