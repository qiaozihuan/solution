补充一个比较奇异搞笑的做法（

前面的部分请参考出题人题解。

对于最小权值是 $1$ 并且 $a_1\neq a_2$ 的情形，可以考虑容斥：钦定后面 $a_1$ 和 $a_2$ 又连着出现了 $i$ 次，相当于 $a_1$ 个数变为 $c_{a_1}-1-i$，$a_2$ 个数变为 $c_{a_2}-1-i$（$-1$ 是因为前两个位置已经放了一组 $a_1a_2$ 了），同时多出了 $i$ 个 $a_1a_2$。此时方案数为：

$$
\frac{(n-2-i)!}{(c_{a_1}-i-1)!(c_{a_2}-i-1)!i!\prod_{t\neq a_1\wedge t\neq a_2}c_t!}
$$

令 $T=\prod_tc_t!$，那么原式等于：

$$
\frac{(n-2-i)!c_{a_1}!c_{a_2}!}{(c_{a_1}-i-1)!(c_{a_2}-i-1)!i!T}
$$

所以 $a_1,a_2$ 确定后的方案数即：

$$
\sum_{i=0}^{\min(c_{a_1},c_{a_2})-1}(-1)^i\frac{(n-2-i)!c_{a_1}!c_{a_2}!}{(c_{a_1}-i-1)!(c_{a_2}-i-1)!i!T}
$$

枚举 $a_1,a_2$ 为 $x,y$，总方案数为：

$$
\sum_{x\neq y}\sum_{i=0}^{\min(c_{x},c_{y})-1}(-1)^i\frac{(n-2-i)!c_{x}!c_{y}!}{(c_{x}-i-1)!(c_{y}-i-1)!i!T}
$$

糖糖的我并没有想到组合意义就可以做后面这个东西，也不知道这一坨式子怎么化。但是我试着交换了求和顺序，把 $i$ 提到前面枚举：

$$
\frac{1}{T}\sum_{i=0}^{n-2}(-1)^i\frac{(n-2-i)!}{i!}\sum_{x\neq y\wedge c_x\geq i+1\wedge c_y\geq i+1}\frac{c_{x}!c_{y}!}{(c_{x}-i-1)!(c_{y}-i-1)!}
$$

令 $S_i=\{x|c_x\geq i+1\},val_x=\frac{c_x!}{(c_x-i-1)!}$，原式即可写成：

$$
\frac{1}{T}\sum_{i=0}^{n-2}(-1)^i\frac{(n-2-i)!}{i!}\sum_{x\neq y\wedge x\in S \wedge y\in S}val_xval_y
$$

不难注意到 

$$
\sum_{x\neq y\wedge x\in S_i \wedge y\in S_i}val_xval_y=\left(\sum_{x\in S_i} val_x\right)^2-\sum_{x\in S_i} val_x^2
$$

是可以 $O(|S_i|)$ 求出的。

那么总计算次数即：

$$
\sum_{i=0}^{n-2}|S_i|=\sum_{i=0}^{n-2}\sum_{j=1}^k[c_j\geq i+1]=\sum_{j=1}^k\sum_{i=1}^{n-1}[i\leq c_j]=\sum_{j=1}^kc_j
$$

是可以接受的。

另外，$a_1=a_2$ 的情形，可以考虑先放除了 $a_1$ 以外的，再放 $a_1$，这样就是一个简单的组合数，不过和出题人题解的做法没有什么本质区别，就不详细写了。

总复杂度同样是 $O(T\sum c)$。
