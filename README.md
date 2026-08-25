# 传感器作业

## 1.坐标系变换作业 

![alt text](./images/image.png)

![alt text](./images/image-1.png)

**应用题初始立方块坐标以图片所示的立方块底面中心为准**

![alt text](./images/image-2.png)

![alt text](./images/image-3.png)

![alt text](./images/image-4.png)

### 以雷神电脑为战车中心
PS：SolidWorks测量出的delta是在全局坐标系下的，所以要注意正负
![alt text](./images/image-11.png)

![alt text](./images/image-12.png)

因此平移向量为

$$
\boxed{
p=
\begin{bmatrix}
307.28\\
-470.94\\
336.03
\end{bmatrix}\text{ mm}}
$$

截图中的姿态角为：

$$
\boxed{\Phi=75.25^\circ,\qquad
\Theta=161.75^\circ,\qquad
\Psi=104.08^\circ}
$$

采用

$$
R=R_z(\Psi)R_y(\Theta)R_x(\Phi)
$$

其中

$$
R_x(\Phi)=
\begin{bmatrix}
1&0&0\\
0&\cos\Phi&-\sin\Phi\\
0&\sin\Phi&\cos\Phi
\end{bmatrix},
$$

$$
R_y(\Theta)=
\begin{bmatrix}
\cos\Theta&0&\sin\Theta\\
0&1&0\\
-\sin\Theta&0&\cos\Theta
\end{bmatrix},
$$

$$
R_z(\Psi)=
\begin{bmatrix}
\cos\Psi&-\sin\Psi&0\\
\sin\Psi&\cos\Psi&0\\
0&0&1
\end{bmatrix}.
$$

代入角度后：

$$
R_x(75.25^\circ)=
\begin{bmatrix}
1&0&0\\
0&0.2549&-0.9670\\
0&0.9670&0.2549
\end{bmatrix},
$$

$$
R_y(161.75^\circ)=
\begin{bmatrix}
-0.9494&0&0.3141\\
0&1&0\\
-0.3141&0&-0.9494
\end{bmatrix},
$$

$$
R_z(104.08^\circ)=
\begin{bmatrix}
-0.2435&-0.9699&0\\
0.9699&-0.2435&0\\
0&0&1
\end{bmatrix}.
$$

相乘得到

$$
\boxed{
R\approx
\begin{bmatrix}
0.231039&-0.320628&0.918596\\
-0.921167&0.231807&0.312596\\
-0.313164&-0.918403&-0.241795
\end{bmatrix}}
$$

所以完整齐次变换矩阵为

$$
\boxed{
T\approx
\begin{bmatrix}
0.231039&-0.320628&0.918596&307.28\\
-0.921167&0.231807&0.312596&-470.94\\
-0.313164&-0.918403&-0.241795&336.03\\
0&0&0&1
\end{bmatrix}}
$$