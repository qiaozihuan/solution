## 题解：P10591 BZOJ4671 异或图
### Tag
斯特林反演，线性基。
### Solution
设 $f_i$ 为**至少**有 $i$ 个联通块的方案，联通块内连边随意，联通块与联通块之间无连边。设 $g_i$ 为**恰好**有 $i$ 个联通块的方案，联通块内连边随意，联通块与联通块之间无连边。

显然有：

$$f_x=\sum\limits_{i=x}^{n}\begin{Bmatrix}i\\x\end{Bmatrix}g_i$$

根据斯特林反演得到：

$$g_x=\sum\limits_{i=x}^{n}(-1)^{i-x}\begin{bmatrix}i\\x\end{bmatrix}f_i$$

所以：

$$\begin{aligned}
g_1&=\sum\limits_{i=1}^{n}(-1)^{i-1}\begin{bmatrix}i\\1\end{bmatrix}f_i\\
&=\sum\limits_{i=1}^{n}(-1)^{i-1}\,(i-1)!\,f_i\\
\end{aligned}$$

接下来问题就转换为了如何求 $f_i$。

状压一下每个点所在的联通块状态，而我们则要选择图集使联通块之间无边。考虑枚举不在同一联通块的两点之间的连边，加到线性基里，设 $e$ 表示线性基中元素，这些元素是不可被选择的，故答案为 $2^{n-e}$。
