Matrix-Tree 定理板子，但是没有那么板子的应用。

---

第一步：我是推式子大师，我会大力推式子！但是欧拉反演是什么我全忘了，我们用莫反推！！

$$
\begin{aligned}
&\sum_{(v,e)\in G,(v,e) \text{ is a tree}}\left(\sum\limits_{i=1}^{n-1} w_{e_i}\right) \times \gcd(w_{e_1},w_{e_2},\dots,w_{e_{n-1}}) \\
=&\sum_{d=1}^V d \sum_{(v,e)\in G,(v,e) \text{ is a tree}}\sum_{i=1}^{n-1}w_{e_i}\left[\gcd(w_{e_1},w_{e_2},\dots,w_{e_{n-1}})=d\right]
\end{aligned}
$$

定义 $G_d$ 为 $G$ 关于所有边权为 $d$ 倍数的边的导出子图，则原式化得

$$
\begin{aligned}
=&\sum_{d=1}^V d \sum_{(v,e)\in G_d,(v,e) \text{ is a tree}}\sum_{i=1}^{n-1}w_{e_i}\left[\gcd(\dfrac{ w_{e_1}}d,\dfrac{w_{e_2}}d,\dots,\dfrac{w_{e_{n-1}}}d)=1\right] \\

=&\sum_{d=1}^V d \sum_{(v,e)\in G_d,(v,e) \text{ is a tree}}\sum_{i=1}^{n-1}w_{e_i}\sum_{k\mid \frac{ w_{e_1}}d,\frac{w_{e_2}}d,\dots,\frac{w_{e_{n-1}}}d}\mu(k) \\

=&\sum_{d=1}^V d \sum_{(v,e)\in G_d,(v,e) \text{ is a tree}}\sum_{i=1}^{n-1}w_{e_i}\sum_{dk\mid w_{e_1},w_{e_2},\dots,w_{e_{n-1}}}\mu(k) \\

=&\sum_{d=1}^V d \sum_{k=1}^{\lfloor\frac Vd\rfloor}\mu(k)\sum_{(v,e)\in G_{dk},(v,e) \text{ is a tree}}\sum_{i=1}^{n-1}w_{e_i} \\

=&\sum_{T=1}^V \sum_{d\mid T}d\mu\left(\dfrac Vd\right)\sum_{(v,e)\in G_{T},(v,e) \text{ is a tree}}\sum_{i=1}^{n-1}w_{e_i} \\

=&\sum_{T=1}^V \varphi(T)\sum_{(v,e)\in G_{T},(v,e) \text{ is a tree}}\sum_{i=1}^{n-1}w_{e_i} \\
\end{aligned}
$$

这个时候我们去枚举前面的 $T$，对应计算 $G_T$ 中所有生成树的边权和之和。但是 Matrix-Tree 定理是计算边权积之和的，我们考虑如何去处理这个东西。

一个巧妙的 trick：将边权表示为 $1+w_ix$ 的少项式格式，这个时候我们有

$$\prod (1+w_ix)=1+\left(\sum w_i\right)x+\dots $$

那么我们就可以去维护一个一次少项式作为矩阵里面的元素进行运算计算出行列式，从而得到答案。让我们看看一次少项式的基本运算：

- 加法：$(a+bx)+(c+dx)=(a+c)+(b+d)x$
- 减法：$(a+bx)-(c+dx)=(a-c)+(b-d)x$
- 乘法：$(a+bx)\times (c+dx)=ac+(ad+bc)x+bdx^2\equiv ac+(ad+bc)x\pmod {x^2}$
- 除法：不妨设 $(a+bx)\div (c+dx)=e+fx$，则有 $(c+dx)\times (e+fx)\equiv a+bx\pmod {x^2}$；展开得到 $ce+(cf+de)x=a+bx$，所以 $e=\dfrac ac$，$cf+de=b$，代入并化简可以得到 $f=\dfrac{bc-ad}{c^2}$。所以，$(a+bx)\div (c+dx)=\dfrac ac+\dfrac{bc-ad}{c^2}x$。

这样我们用一个少项式矩阵就能计算出一张图所有生成树边权和之和了。同时注意到如果 $G_T$ 的边数 $\lt n-1$ 时其无法连通，也就不存在生成树，所以这样的情况可以直接不用算；剩下的 $T$ 的个数就只有 $n\cdot d(V)$ 个了（其中 $d(x)$ 表示因数个数）。于是总复杂度 $\Theta(n^4d(V)+V\log V)$，可以通过此题。

[Code](https://www.luogu.com.cn/paste/vzt43hog)。
