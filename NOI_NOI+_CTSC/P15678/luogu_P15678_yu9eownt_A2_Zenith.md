此题与 CF2045K 是同一道题。

欲求 $t_d$ 为 $\gcd(S_1)=\gcd(S_2)=d$ 的方案数。

考虑容斥。不妨设 $g_{x,y}$ 为 $x \mid \gcd(S_1),y \mid \gcd(S_2)$ 的方案数。注意到，$t_d=\sum\limits_{d \mid i}\sum\limits_{d \mid j}\mu(\dfrac{i}{d})\mu(\dfrac{j}{d})g_{i,j}$。

考虑 $g_{i,j}$ 的求解。

设 $cnt_x$ 为 $\sum\limits_{i=1}^n[x \mid a_i]$。发现问题被我们规约成：有 $cnt_{i}-cnt_{{\rm lcm}(i,j)}$ 个数只能 $S_1$ 取，$cnt_{j}-cnt_{{\rm lcm}(i,j)}$ 个数只能 $S_2$ 取，$cnt_{{\rm lcm}(i,j)}$ 个数 $S_1,S_2$ 都能取，$S_1,S_2$ 非空，求方案数。

这一步也可以容斥。考虑让全集减去钦定 $S_1$ 为空与 $S_2$ 为空加上 $S_1,S_2$ 同时为空的方案数。发现应该是 $2^{cnt_{i}+cnt_{j}-2cnt_{{\rm lcm}(i,j)}}3^{cnt_{{\rm lcm}(i,j)}}-2^{cnt_{id}}-2^{cnt_{j}}+1$。为什么是 $3$ 呢？这是因为同时为 $i,j$ 的倍数的数有三种去向：划入第一 / 二个集合或不选。



那么答案就是 $\sum\limits_{d=1}^nd\sum\limits_{d \mid x,y}\mu(\dfrac{x}{d})\mu(\dfrac{y}{d})(2^{cnt_x}2^{cnt_y}(\dfrac{3}{4})^{cnt_{{\rm lcm}(x,y)}}-2^{cnt_x}-2^{cnt_y}+1)$。

拆成两部分，一部分是 $\sum\limits_{d=1}^nd\sum\limits_{d \mid x,y}\mu(\dfrac{x}{d})\mu(\dfrac{y}{d})(2^{cnt_x}-1)(2^{cnt_y}-1)$，另一部分是 $\sum\limits_{d=1}^nd\sum\limits_{d \mid x,y}\mu(\dfrac{x}{d})\mu(\dfrac{y}{d})((\dfrac{3}{4})^{cnt_{{\rm lcm}(x,y)}}-1)2^{cnt_x}2^{cnt_y}$。第一部分是可以快速计算的，因为这实质上是在求 $\sum\limits_{d=1}^nd(\sum\limits_{d \mid x}\mu(\dfrac{x}{d})(2^{cnt_x}-1))^2$。

对于第二部分，可以先枚举 $d$，然后注意到我们实际上是在求一个形如 $\sum\limits_{x,y}a_xa_yb_{{\rm lcm}(x,y)}$ 的式子，这个可以用类似 or-FWT 的思想做 Dirchlet 后缀和，将点值平方再差分回去（分别对应着 FWT，点乘与 IFWT 的过程）。

第一部分的计算是 $\mathcal{O}(n \log n)$，第二部分是 $\mathcal{O}(\sum\limits_{i=1}^n\frac{n}{d}\ln \ln \frac{n}{d}) = \mathcal{O}(n\ln n \ln \ln n)$。这便是总复杂度了。
