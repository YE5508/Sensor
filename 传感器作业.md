# 传感器作业

## 1.坐标系变换作业 

![alt text](./images/image.png)

![alt text](./images/image-1.png)

**应用题初始立方块坐标以图片所示的立方块底面中心为准**

![alt text](./images/image-2.png)

![alt text](./images/image-3.png)

![alt text](./images/image-4.png)



## 2.Solidworks相机外参
### 1.以底盘为中心

![alt text](./images/image-5.png)

![alt text](./images/image-6.png)

![alt text](./images/image-7.png)

![alt text](./images/image-8.png)



\[ \Delta X=368.30\text{ mm},\quad \Delta Y=-682.24\text{ mm},\quad \Delta Z=39.26\text{ mm} \]

因此平移向量为

\[ p= \begin{bmatrix} 368.30\\ -682.24\\ 39.26 \end{bmatrix}\text{ mm}, \]



\[ R_x(72.30^\circ)= \begin{bmatrix} 1&0&0\\ 0&\cos72.30^\circ&-\sin72.30^\circ\\ 0&\sin72.30^\circ&\cos72.30^\circ \end{bmatrix}, \]

\[ R_y(77.40^\circ)= \begin{bmatrix} \cos77.40^\circ&0&\sin77.40^\circ\\ 0&1&0\\ -\sin77.40^\circ&0&\cos77.40^\circ \end{bmatrix}, \]

\[ R_z(104.08^\circ)= \begin{bmatrix} \cos104.08^\circ&-\sin104.08^\circ&0\\ \sin104.08^\circ&\cos104.08^\circ&0\\ 0&0&1 \end{bmatrix}. \]



完整齐次变换矩阵的形式为

\[ \boxed{ T= \begin{bmatrix} R_z(104.08^\circ)R_y(77.40^\circ)R_x(72.30^\circ)& \begin{matrix}368.30\\-682.24\\39.26\end{matrix}\\ 0\quad0\quad0&1 \end{bmatrix}} \]


### 以雷神电脑顶部为中心

![alt text](./images/image-10.png)

![alt text](./images/image-9.png)


\[ \Delta X=307.28\text{ mm},\quad \Delta Y=-470.94\text{ mm},\quad \Delta Z=336.03\text{ mm} \]

因此平移向量为

\[ p= \begin{bmatrix} 307.28\\ -470.94\\ 336.03 \end{bmatrix}\text{ mm}, \]



\[ R_x(72.30^\circ)= \begin{bmatrix} 1&0&0\\ 0&\cos72.30^\circ&-\sin72.30^\circ\\ 0&\sin72.30^\circ&\cos72.30^\circ \end{bmatrix}, \]

\[ R_y(77.40^\circ)= \begin{bmatrix} \cos77.40^\circ&0&\sin77.40^\circ\\ 0&1&0\\ -\sin77.40^\circ&0&\cos77.40^\circ \end{bmatrix}, \]

\[ R_z(104.08^\circ)= \begin{bmatrix} \cos104.08^\circ&-\sin104.08^\circ&0\\ \sin104.08^\circ&\cos104.08^\circ&0\\ 0&0&1 \end{bmatrix}. \]



完整齐次变换矩阵的形式为

\[ \boxed{ T= \begin{bmatrix} R_z(104.08^\circ)R_y(77.40^\circ)R_x(72.30^\circ)& \begin{matrix}307.28\\-470.94\\336.03\end{matrix}\\ 0\quad0\quad0&1 \end{bmatrix}} \]

PS：SolidWorks测量出的delta是在全局坐标系下的，所以要注意正负