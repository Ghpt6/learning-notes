## 神经网络的向量表示

![nn](image-2.png)

### 多样本
![alt text](image-4.png)


## 反向传播
假设其中隐藏层的激活函数 $g^{[1]}$ 是 tanh: 如果 $a = g^{[1]}(z)$ 则为 $g^{[1]'}(z) = 1-a^2$

对于\[
z_2=\sum_j w_j a_{1j}+b_2.
\]

| 沿哪条路往回走 | 这一步的局部导数 | 
|---|---|
| 到权重 \(w_j\) | \(\partial z_2/\partial w_j=a_{1j}\) |
| 到偏置 \(b_2\) | \(\partial z_2/\partial b_2=1\) |
| 继续往前，到隐藏层输出 \(a_{1j}\) | \(\partial z_2/\partial a_{1j}=w_j\) |

![backpropagate](image-3.png)

```mermaid
flowchart RL
    A2["$$\frac{\partial \mathcal{L}}{\partial a^{[2]}}$$"]
    A2 -->|"$$\times\, a^{[2]}(1-a^{[2]})$$"| Z2["$$\frac{\partial \mathcal{L}}{\partial z^{[2]}} = a^{[2]}-y$$"]

    Z2 -->|"$$\times\, a^{[1]}$$"| W2["$$dW^{[2]}$$"]
    Z2 -->|"$$\times\, 1$$"| B2["$$db^{[2]}$$"]
    Z2 -->|"$$\times\, W^{[2]}$$"| A1["$$\frac{\partial \mathcal{L}}{\partial a^{[1]}}$$"]

    A1 -->|"$$\times\, \left(1-\left(a^{[1]}\right)^2\right)$$"| Z1["$$\frac{\partial \mathcal{L}}{\partial z^{[1]}}$$"]
    Z1 -->|"$$\times\, x$$"| W1["$$dW^{[1]}$$"]
    Z1 -->|"$$\times\, 1$$"| B1["$$db^{[1]}$$"]
```

**单样本**的二元交叉熵是
\[
\mathcal{L}
= -y\log a^{[2]} - (1-y)\log\bigl(1-a^{[2]}\bigr).
\]
对 \(a^{[2]}\) 求导。第二项中，\(1-a^{[2]}\) 的导数是 \(-1\)，与这一项前面的负号相消，因此
\[
\frac{\partial\mathcal{L}}{\partial a^{[2]}}
= -\frac{y}{a^{[2]}} + \frac{1-y}{1-a^{[2]}}
= \frac{a^{[2]}-y}{a^{[2]}\bigl(1-a^{[2]}\bigr)}.
\]
接着对输出层的 sigmoid 函数求导。因为 \(a^{[2]} = \bigl(1+e^{-z^{[2]}}\bigr)^{-1}\)，所以
\[
\frac{\partial a^{[2]}}{\partial z^{[2]}}
= \frac{e^{-z^{[2]}}}{\bigl(1+e^{-z^{[2]}}\bigr)^2}
= a^{[2]}\bigl(1-a^{[2]}\bigr).
\]
按链式法则将两个导数相乘，分母中的 \(a^{[2]}(1-a^{[2]})\) 恰好约掉，得到
\[
\boxed{
\frac{\partial\mathcal{L}}{\partial z^{[2]}}
= \frac{\partial\mathcal{L}}{\partial a^{[2]}}
  \frac{\partial a^{[2]}}{\partial z^{[2]}}
= \frac{a^{[2]}-y}{a^{[2]}(1-a^{[2]})}
  \,a^{[2]}(1-a^{[2]})
= a^{[2]}-y
}.
\]
把每个样本的结果按列排在一起，记输出层的预测值为 \(A^{[2]}\)，对应的真实标签为 \(Y\)，就得到
\[
\boxed{\mathrm{d}Z^{[2]} = A^{[2]} - Y}.
\]