### [洛谷 P6130](https://www.luogu.com.cn/problem/P6130)

给定下列代码：

```cpp
a[0]=0,a[n]=1
for i=1 to n-1 do{
    a[i]=rand()
}
sort(a)
for i=1 to n do{
    b[i]=a[i]-a[i-1]
}
```

其中 `rand()` 函数可以等概率返回 $(0,1)$ 之间的某个实数，`sort()` 函数可以对数组进行升序排序。

一共 $T(\le2\times10^5)$ 组询问，每组询问给定两个参数 $n,k(\le10^7)$，求数组 $\{b_n\}$ 中第 $k$ 小元素的期望。

### 思路分析

不妨设 $n$ 个人时第 $k$ 小红包的期望为 $dp(n,k)$。

先看 $k=1$ 的情况：

设 $\mathbf f(x)$ 表示最小红包价值大于 $x$ 的概率，其中 $x\in\left[0,\dfrac{1}{n}\right]$

由此可知

$$dp(n,1)=\int_0^{1/n} \mathbf{f}(x)\mathrm dx$$

其中对于第 $2\sim n$ 个红包，每个红包大于 $x$ 的概率为：$\dfrac{1-nx}{1}$，则 $n-1$ 个红包全部大于 $x$ 的概率为：

$$\mathbf f(x)=(1-nx)^{n-1}$$

接着利用换元积分法，令 $u=1-nx$，则 $\mathrm du=-n\mathrm dx$

$$\begin{aligned}
\int_0^{1/n}(1-nx)^{n-1}\mathrm dx
&=-\dfrac{1}{n}\int_1^0u^{n-1}\mathrm du\\
&=-\dfrac{1}{n^2}\left[u^n\right]_1^0\\
&=\dfrac{1}{n^2}
\end{aligned}$$

综上：

$$dp(n,1)=\dfrac{1}{n^2}$$

对于 $k>1$ 的情况，不妨假设 $a_1=dp(n,1)$ 即第一个人拿走 $a_1$ 元钱，剩余 $1-a_1$ 元。

对于剩下的 $n-1$ 个人，**分配 $1-a_1$ 元且每人不少于 $a_1$ 元** 等价于 **分配 $1-n\times a_1$ 元且每人不少于 $0$ 元**，这句话的意思是说，可以假装给了第 1 个人 $n\times a_1$ 元（但最后他要把其中的 $n-1$ 份 $a_1$ 平均分到其余 $n-1$ 个人手中），此后剩余的 $n-1$ 个人应该平均分配剩余的 $1-n\times a_1$ 元。

对于剩下的 $n-1$ 个人，**分配 $1-n\times a_1$ 元第 $k$ 小为 $x$ 的概率** 等价于 **分配 $1$ 元第 $k$ 小为 $\dfrac{1-n\times a_1}{x}$ 的概率**，这句话的意思是说，假设将每一个价值为 $x$ 的红包扩大为 $\dfrac{1-n\times a_1}{x}$ 的红包，此时红包的总价值便成为 $1$（与 $dp_{n,k}$ 的设法相对应）

此时 $n$ 个人分配中的第 $k$ 小，便是这 $n-1$ 个人分配中的第 $k-1$ 小（把最小的人排除在外，类似于选择排序法）

据此：

$$dp_{n,k}=a_1+(1-n\times a_1)dp_{n-1,k-1}$$

注：令这里的 $dp_{n-1,k-1}$ 就是上面的 **分配 $1-n\times a_1$ 元第 $k$ 小为 $x$** 中的变量 $x$ 即可理解。

尝试化简：

$$\begin{aligned}
dp_{n,k}&=\dfrac{1}{n^2}+\dfrac{n-1}{n}dp_{n-1,k-1}\\
\end{aligned}$$

综上：

$$dp_{n,k}=\begin{cases}\dfrac{1}{n^2}~~(k=1)\\~\\\dfrac{1}{n^2}+\dfrac{n-1}{n}dp_{n-1,k-1}~~(k>1)\end{cases}$$

但是这个东西还是只能单次 $O(n)$ 呀，怎么做到一次性预处理 $T=2\times10^5$ 组询问呢？

这就需要亿点眼力了……

$$\begin{aligned}
dp_{n,2}&=\dfrac{1}{n^2}+\dfrac{n-1}{n}\times\dfrac{1}{(n-1)^2}\\
&=\dfrac{1}{n^2}+\dfrac{1}{n(n-1)}\\
&=\dfrac{1}{n}\left(\dfrac{1}{n}+\dfrac{1}{n-1}\right)
\end{aligned}$$

$$\begin{aligned}
dp_{n,3}&=\dfrac{1}{n^2}+\dfrac{n-1}{n}\times\left[\dfrac{1}{n-1}\left(\dfrac{1}{n-1}+\dfrac{1}{n-2}\right)\right]\\
&=\dfrac{1}{n}\left(\dfrac{1}{n}+\dfrac{1}{n-1}+\dfrac{1}{n-2}\right)
\end{aligned}$$

其实原理就是因为，每一个 $dp_{n,k}$ 所调用的 $dp_{n-1,k-1}$ 中，分母上总会有一个 $\dfrac{1}{\red{n-1}}$ 的存在，正好与 $\dfrac{\red{n-1}}{n}dp_{n-1,k-1}$ 能够消去。

然后前后正好同时拥有 $\dfrac{1}{n}$ 项系数，同时提取公因数，就得到了最终的 **通项公式**：

$$dp_{n,k}=\dfrac{1}{n}\times\sum_{i=1}^{k}\dfrac{1}{n-i+1}$$

最后这个东西用线性求逆元预处理一下就可以 $O(1)$ 处理每次询问了。

### 参考代码

```cpp
// init() / print() 表示快速读入和快速输出
const int N = (int) 1e7 + 5, Mod = 998244353;
int quick_mod(int x, int y){
	int s = 1;
	while (y) {
		if (y & 1) s = s * x % Mod;
		x = x * x % Mod; y >>= 1;
	}
	return s;
}
int fac[N], facinv[N], sum[N];
int s(int l, int r){
	return (sum[r] - sum[l-1] + Mod) % Mod;
}
signed main(){
	fac[0] = 1;
	for (int i = 1; i < N; ++i)
		fac[i] = fac[i-1] * i % Mod;
	facinv[N - 1] = quick_mod(fac[N - 1], Mod - 2);
	for (int i = N - 2; i >= 0; --i)
		facinv[i] = facinv[i+1] * (i+1) % Mod;
	for (int i = 1; i < N; ++i)
		sum[i] = (sum[i-1] + facinv[i] * fac[i-1] % Mod) % Mod;
	int T = init(), ans = 0;
	while (T--) {
		int n = init(), k = init();
		ans ^= s(n, n) * s(n-k+1, n) % Mod;
	}
	print(ans), putchar('\n');
}
```
