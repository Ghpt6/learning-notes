## 深层神经网络
![alt text](image-5.png)


## 前向和反向传播
![alt text](image-6.png)

![alt text](image-8.png)

![alt text](image-7.png)
$$
dW^{[l]} = \frac{\partial \mathcal{J} }{\partial W^{[l]}} = \frac{1}{m} dZ^{[l]} A^{[l-1] T} 
$$

$$
db^{[l]} = \frac{\partial \mathcal{J} }{\partial b^{[l]}} = \frac{1}{m} \sum_{i = 1}^{m} dZ^{[l](i)}
$$

$$
dA^{[l-1]} = \frac{\partial \mathcal{L} }{\partial A^{[l-1]}} = W^{[l] T} dZ^{[l]} 
$$
### 扩展：为什么转置
一、先把前向传播拆成多项式
假设上一层有 2 个神经元，当前层也有 2 个神经元，暂时只考虑一个样本。

为了方便，先忽略偏置 \(b\)。

\[
W=
\begin{bmatrix}
w_{11}&w_{12}\\
w_{21}&w_{22}
\end{bmatrix}
\qquad
A_{prev}=
\begin{bmatrix}
a_1\\
a_2
\end{bmatrix}
\]

前向传播为

\[
\begin{bmatrix}
z_1\\
z_2
\end{bmatrix}
=
\begin{bmatrix}
w_{11}&w_{12}\\
w_{21}&w_{22}
\end{bmatrix}
\begin{bmatrix}
a_1\\
a_2
\end{bmatrix}
\]
拆成多项式就是

\[
\boxed{
\begin{aligned}
z_1 &= w_{11}a_1+w_{12}a_2\\
z_2 &= w_{21}a_1+w_{22}a_2
\end{aligned}
}
\]
接下来所有的反向传播公式，都可以从这两行推导出来。

假设后面的网络已经传回了梯度

\[
dZ=
\begin{bmatrix}
dz_1\\
dz_2
\end{bmatrix}
=
\begin{bmatrix}
\frac{\partial L}{\partial z_1}\\
\frac{\partial L}{\partial z_2}
\end{bmatrix}
\]
二、为什么计算 dA_prev 要转置 W？
`dA_prev = np.dot(W.T, dZ)`
第一步，对 a₁ 求导
重新观察前向传播的多项式，重点看 \(a_1\)。

\[
\begin{aligned}
z_1 &= \color{red}{w_{11}a_1}+w_{12}a_2\\
z_2 &= \color{red}{w_{21}a_1}+w_{22}a_2
\end{aligned}
\]
可以看到，\(a_1\) 同时影响了 \(z_1\) 和 \(z_2\)。

因此根据链式法则，两条路径的梯度都需要加起来。

\[
\frac{\partial L}{\partial a_1}
=
\frac{\partial L}{\partial z_1}
\frac{\partial z_1}{\partial a_1}
+
\frac{\partial L}{\partial z_2}
\frac{\partial z_2}{\partial a_1}
\]
而普通多项式求导可得

\[
\frac{\partial z_1}{\partial a_1}=w_{11}
\qquad
\frac{\partial z_2}{\partial a_1}=w_{21}
\]
代入得到

\[
\boxed{da_1=w_{11}dz_1+w_{21}dz_2}
\]

第二步，对 a₂ 求导
同理，观察 \(a_2\)。

\[
\begin{aligned}
z_1 &= w_{11}a_1+\color{blue}{w_{12}a_2}\\
z_2 &= w_{21}a_1+\color{blue}{w_{22}a_2}
\end{aligned}
\]
得到

\[
\boxed{da_2=w_{12}dz_1+w_{22}dz_2}
\]
第三步，重新组合成矩阵
把刚才的两个求导结果放在一起。

\[
\begin{aligned}
da_1&=\color{red}{w_{11}}dz_1+\color{red}{w_{21}}dz_2\\
da_2&=\color{blue}{w_{12}}dz_1+\color{blue}{w_{22}}dz_2
\end{aligned}
\]
写成矩阵乘法就是

\[
\begin{bmatrix}
da_1\\
da_2
\end{bmatrix}
=
\begin{bmatrix}
\color{red}{w_{11}}&\color{red}{w_{21}}\\
\color{blue}{w_{12}}&\color{blue}{w_{22}}
\end{bmatrix}
\begin{bmatrix}
dz_1\\
dz_2
\end{bmatrix}
\]
注意看中间这个矩阵！
\[
W=
\begin{bmatrix}
\color{red}{w_{11}}&\color{blue}{w_{12}}\\
\color{red}{w_{21}}&\color{blue}{w_{22}}
\end{bmatrix}
\quad\xrightarrow{\text{转置}}\quad
W^T=
\begin{bmatrix}
\color{red}{w_{11}}&\color{red}{w_{21}}\\
\color{blue}{w_{12}}&\color{blue}{w_{22}}
\end{bmatrix}
\]
所以自然得到
\[
\boxed{dA_{prev}=W^T dZ}
\]
为什么要转置？
- 前向传播计算 \(z_1\)，需要取 W 的第一行。
- 反向传播计算 \(da_1\)，需要取 W 的第一列。
矩阵乘法是左矩阵的行乘右矩阵的列，所以必须把 W 原来的列转成行。