### 题意
有 $3$ 个数 $x,y,z$，每次等概率选择其中一数，让 $x-1\gets x$ 或 $y-1\gets y$ 或 $z-1\gets z$，问当有其中一数 $<0$ 时，$(x+y+z+1)^k$ 的数学期望（$+1$ 是因为不会超格，$-1$ 按照 $0$ 算）。

### 题解

考虑不撞墙走到 $(x,y,z)$ 的概率：

$$
\frac{C_{a+b+c-x-y-z}^{a-x}C_{b+c-y-z}^{b-y}C_{c-z}^{c-z}}{3^{a+b+c-x-y-z}}
$$

撞每一面墙的公式可以直接推导，暴力公式不难：

$$
\sum\limits_{y=0}^b\sum_{z=0}^c\frac{C_{a+b+c-y-z}^aC_{b+c-y-z}^{b-y}}{3^{a+b+c-y-x}}(y+z)^k
$$

$$
\sum\limits_{x=0}^a\sum_{y=0}^b\frac{C_{a+b+c-x-y}^cC_{a+b-x-y}^{a-x}}{3^{a+b+c-x-y}}(x+y)^k
$$

这里有撞 $x,z$ 墙的公式，我们以 $z$ 墙为例：

发现很多时候 $x+y$ 是一起的，所以可以先枚举 $x+y$，再枚举 $x$，得出 $y$：

$$
\sum_{i=0}^{a+b}\frac{C_{a+b+c-t}^ci^k}{3^{a+b+c-i}}\sum_{x=0}^iC_{a+b-i}^{a-x}
$$

于是，时间复杂度从 $O(ab\log k)$ 变成了 $O((a+b)^2\log k)$。

前面的式子已无法化简，可以考虑后面的式子：

$$
\sum_{x=0}^iC_{a+b-i}^{a-x}
$$

拆开：

$$
\sum_{x=0}^iC_{a+b-i-1}^{a-x}+\sum_{x=0}^iC_{a+b-i-1}^{a-x-1}
$$

由数学归纳法可得：

$$
\sum_{x=0}^iC_{a+b-i}^{a-x}=2\sum_{x=0}^{i+1}C_{a+b-i}^{a-x}-\sum_{x=0}^iC_{a+b-i-1}^{a-x-1}-\sum_{x=0}^iC_{a+b-i-1}^{a}
$$

现在预处理就能过了。

```cpp
for(int t=1;t<=a+b;t++) f[t]=(2*f[t-1]%mod-C(t-1,t-b-1)+mod-C(t-1,a)+mod)%mod;
```

给出主要部分代码（其他两面墙同理）。
