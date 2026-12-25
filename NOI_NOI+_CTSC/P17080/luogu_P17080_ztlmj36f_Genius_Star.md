喜欢出奶龙题。

### 思路：

考虑 GF。

因为 $f_i = pf_{i - 1} + qf_{i - 2}$，那么 $f_i$ 的生成函数 $F(x)$ 满足：

$$F(x) = pxF(x) + qx^2F(x) - pax + a + bx$$

即：

$$(1 - px - qx^2) F(x) = (b - pa)x + a$$

于是：

$$F(x) = \frac{a + (b - pa)x}{(1 - px - qx^2)}$$

考虑：

$$g_t = \sum_{i + j = t} f_i f_j$$

那么 $g_t$ 的生成函数显然是 $F(x)^2$，而答案是：

$$\sum_{i = 0}^n g_t$$

相当于取前缀和，在生成函数上对应是乘上 $\frac{1}{1 - x}$；于是答案的生成函数是：

$$\frac{F(x)^2}{1 - x} = \frac{a^2 + 2ax(b - pa) + (b - pa)^2 x^2}{(1 - x)(1 - px - ax^2)^2}$$

相当于求 $[x^n]\frac{A(x)}{B(x)}$，下面五次，上面两次，经典 Bostan Mori 直接做即可；时间复杂度为 $O(T \log n)$。
