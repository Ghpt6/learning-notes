## 神经网络的向量表示

![nn](image-2.png)

### 多样本
$$
\begin{array}{cccc}
\begin{bmatrix}
— & \omega_1^{[1]T} & — \\
— & \omega_2^{[1]T} & — \\
— & \omega_3^{[1]T} & — \\
— & \omega_4^{[1]T} & —
\end{bmatrix}
&
\begin{bmatrix}
{\color{purple}\vert} &
{\color{green}\vert} &
{\color{orange}\vert} & \\
{\color{purple}x^{(1)}} &
{\color{green}x^{(2)}} &
{\color{orange}x^{(3)}} & \cdots \\
{\color{purple}\vert} &
{\color{green}\vert} &
{\color{orange}\vert} &
\end{bmatrix}
&
=
&
\begin{bmatrix}
{\color{purple}\vert} &
{\color{green}\vert} &
{\color{orange}\vert} & \\
{\color{purple}z^{[1](1)}} &
{\color{green}z^{[1](2)}} &
{\color{orange}z^{[1](3)}} &
{\color{orange}\cdots} \\
{\color{purple}\vert} &
{\color{green}\vert} &
{\color{orange}\vert} &
\end{bmatrix}
\\[-1em]
& & &
\begin{array}{cccc}
\underset{{\color{red}\substack{\uparrow\\+b^{[1]}}}}
          {\phantom{z^{[1](1)}}} &
\underset{{\color{red}\substack{\uparrow\\+b^{[1]}}}}
          {\phantom{z^{[1](2)}}} &
\underset{{\color{red}\substack{\uparrow\\+b^{[1]}}}}
          {\phantom{z^{[1](3)}}} &
\phantom{\cdots}
\end{array}
\end{array}
$$