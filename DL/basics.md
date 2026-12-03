简单复习之前机器学习中提到的内容。

# Notation
训练样本X，每一列都是一个样本，总共 m 个样本：
![train_X](image.png)


# 神经网络
下面是一个单层神经网络（只有输入层 -> 输出层）
这个神经元虽然只有一个，却接收 12288 个输入特征，并**拥有 12288 个可学习的权重**：
\[
a=\sigma\left(w_0x_0+w_1x_1+\cdots+w_{12287}x_{12287}+b\right)
\]
![network](image-1.png)

## 前向传播与反向传播
前向传播:
- 你拥有 X
- 你计算 $A = \sigma(w^T X + b) = (a^{(1)}, a^{(2)}, ..., a^{(m-1)}, a^{(m)})$
- 你计算出代价函数：$J = -\frac{1}{m}\sum_{i=1}^{m}(y^{(i)}\log(a^{(i)})+(1-y^{(i)})\log(1-a^{(i)}))$

反向传播：
$$
\frac{\partial J}{\partial w} = \frac{1}{m}X(A-Y)^T
$$

$$
\frac{\partial J}{\partial b} = \frac{1}{m} \sum_{i=1}^m (a^{(i)}-y^{(i)})
$$

```python
def propagate(w, b, X, Y):
    """
    实现代价函数及其梯度以进行上述传播

    参数：
    w -- 权重，大小为 (num_px * num_px * 3, 1) 的 NumPy 数组
    b -- 偏置，标量
    X -- 大小数据（num_px * num_px * 3，示例数量）
    Y -- 真实的 "label" 向量（如果非猫则包含 0，如果猫则包含 1），大小为（1，示例数）

    返回：
    grads -- 包含权重和偏置梯度的字典
            (dw -- 损失相对于 w 的梯度，形状与 w 相同)
            (db -- 损失相对于 b 的梯度，形状与 b 相同)
    cost -- 逻辑回归的负对数似然代价
    
    Tips:
    - 逐步编写传播代码。 np.log()、np.dot()
    """
    
    m = X.shape[1]
    
    # 前向传播（从 X 到代价）
    # 计算激活值
    # A = ...
    # 使用 np.dot 执行乘法来计算代价。 
    # 并且不要使用循环求和。
    # cost = ...                                
    # YOUR CODE STARTS HERE
    A = sigmoid(np.dot(w.T, X) + b)
    cost =  np.sum(Y*np.log(A) + (1-Y)*np.log(1-A)) * (-1/m)
    # YOUR CODE ENDS HERE

    # 反向传播（计算梯度）
    # dw = ...
    # db = ...
    # YOUR CODE STARTS HERE
    dw = np.dot(X, (A-Y).T) / m    
    db = np.sum(A-Y)/m    
    # YOUR CODE ENDS HERE
    cost = np.squeeze(np.array(cost))

    
    grads = {"dw": dw,
             "db": db}
    
    return grads, cost
```