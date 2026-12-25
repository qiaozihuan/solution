### 【鸣谢】

推式子的过程中发现思路并没有引导性，于是我询问了出题人，感谢出题人的耐心回答，好喜欢出题人呜呜呜。

### 【前言】

不会推式子？卡空间？卡时间？来一篇题解逐个击破！

### 【第一步 推式子】

推式子的要求是并不低的。本题要推好式子需要几个小技巧。

第一个小技巧是大胆设。先设出一个非常一般化的、对解决问题有极大帮助的状态，然后求出对于这个状态的方案数。

那么对于这个题目，我们怎么设状态呢？起始点固定，而最终走到的点是不固定的。若起始点为 $(x,y,z)$，不妨直接设 $f(x', y', z')$ 为我们能够走到 $(x',y',z')$ 的概率（为了变量名的统一，所以这里的名称会和题面有所不同）。

先算出走的步数，是 $x+y+z-x'-y'-z'$。那么，要从这些步数中选 $x-x'$ 步 $x\leftarrow x-1$、$y-y'$ 步 $y\leftarrow y-1$，$z-z'$ 步 $z\leftarrow z-1$。令 
$s=x+y+z-x'-y'-z'$，方案数就是 $\binom{s}{x-x'}\binom{s-(x-x')}{y-y'}\binom{s-(x-x')-(y-y')}{z-z'}$。

考虑算出总方案，因为每一步三选一，总方案自然就是 $3^{s}$。

这样我们就会算走到一个点的概率了。那么我们把撞到墙带进去。

假设撞到了 $x=0$ 的墙，期望曼哈顿距离的 $k$ 次方会是多少呢？

把原式带进去，然后乘以剩下两维对应的曼哈顿距离，加起来：

$$\displaystyle{\sum_{y'=1}^{y}\sum_{z'=1}^{z}\dfrac{\binom{x+y+z-y'-z'}{x}\binom{y+z-y'-z'}{y-y'}\binom{z-z'}{z-z'}(y'+z')^k}{3^{x+y+z-y'-z'}}}$$

$\binom{z-z'}{z-z'}$ 显然为 $1$，可以去了。

考虑如何进一步转化。可以发现 $y'+z'$ 和 $-y'-z'$ 非常多，不妨尝试枚举 $y'+z'$。外面当 $y'+z'$ 相同时同样的贡献就会是：

$$\displaystyle{\sum_{i=2}^{y+z}\dfrac{\binom{x+y+z-i}{x}i^k}{3^{x+y+z-i}}}$$

内层还需要再枚举一个 $y'$，式子整体成这样：

$$\displaystyle{\sum_{i=2}^{y+z}{\dfrac{\binom{x+y+z-i}{x}i^k}{3^{x+y+z-i}}}\sum_{y'=\max\{1,i-z\}}^{\min\{y,i-1\}}\binom{y+z-i}{y-y'}}$$

现在看看里面这堆东西能不能直接算。

这里推荐[一个题目](https://www.luogu.com.cn/problem/AT_abc235_g)作为前置。那道题的式子会较为简单，比起本题更适合用来熟悉这个套路。

实际上这个套路非常好理解，就是杨辉三角的递推式。不妨记 $g(i)=\displaystyle{\sum_{y'=\max\{1,i-z\}}^{\min\{y,i-1\}}\binom{y+z-i}{y-y'}}$，根据递推式可以推得 $g(i)=2g(i+1)-\binom{x+y-i-1}{x}-\binom{x+y-i-1}{y}$。

同理，$y=0$ 和 $z=0$ 的式子分别为：

$$\displaystyle{\sum_{i=2}^{x+z}{\dfrac{\binom{x+y+z-i}{y}i^k}{3^{x+y+z-i}}}\sum_{x'=\max\{1,i-z\}}^{\min\{x,i-1\}}\binom{x+z-i}{x-x'}}$$


$$\displaystyle{\sum_{i=2}^{y+x}{\dfrac{\binom{x+y+z-i}{z}i^k}{3^{x+y+z-i}}}\sum_{y'=\max\{1,i-x\}}^{\min\{y,i-1\}}\binom{y+x-i}{y-y'}}$$

也可以用完全相同的方法进行递推，此处不再赘述。

### 【第二步 卡时间】

式子推完了，但是我们发现 $A+B+C$ 是巨大的 $1.5 \times 10^7$……

既然这样，我们需要改掉一些不好的习惯。

下面记 $n=A+B+C$，$p=998244353$。

#### 一、阶乘逆元

首先是阶乘的问题。阶乘逆元不能够再无脑 $O(\log p)$ 快速幂了，$O(n \log p)$ 很可能会炸掉。我们可以这样：

```cpp
  fac[0] = 1;
	for (int i = 1; i <= mxn; i++)
		fac[i] = fac[i - 1] * i % mod;
	ifac[mxn] = qpow(fac[mxn], mod - 2);
	for (int i = mxn - 1; ~i; i--)
		ifac[i] = ifac[i + 1] * (i + 1) % mod;
```

倒着推阶乘逆元，就只需要一次求逆了。这里用到了逆元的定义，即 $x$ 乘以 $x$ 模 $p$ 下的逆元模 $p$ 余 $1$。

#### 二、$i^k$

处理这个似乎有点棘手。但是我们会发现，$f(i)=i^k$ 是一个**完全积性函数**。

那既然是完全积性函数，暴力算质数的幂，剩下的用埃筛筛出来不就行了吗？

分析复杂度：

+ 质数个数是 $O(\dfrac{n}{\log n})$ 的，乘上 $\log p$ 的快速幂复杂度完全可以接受。

+ 埃筛的复杂度是 $O(n \log \log n)$，足够胜任 $1.5 \times 10^7$ 的量级。

这样就愉快的解决了。埃筛的代码：

```cpp
for (int i = 1; i <= mxn; i++)
		pw[i] = 1;
	for (int i = 2; i <= mxn; i++){
		if (!vis[i]) 
			pw[i] = qpow(i, k);
		else
			continue;
		for (int j = i + i; j <= mxn; j += i){
			pw[j] = 1ll * pw[j / i] * pw[i] % mod;
			vis[j] = 1;
		}
	}
```

代码并没有判断 $\dfrac{j}{i}$ 是否已经被求过。因为可以证明，最后一次更新 `pw[j]` 的时候，`pw[j / i]` 一定已经有值。感性理解不难。至于具体证明，简单进行分类讨论即可，留给读者自证。

### 【第三步 卡空间】

时间是卡进去了，空间怎么办？

`#define int long long` 苦空间久矣！

如果你把 $x=0$、$y=0$、$z=0$ 三种情况对应的 $g$（见上文）全部算出来存在一个数组里，就会发现 MLE 了两个 Subtask。

但是！

这三个完全可以存在同一个数组里，分开来算并更新答案！

这样子直接少了两个 $1.5 \times 10^7$ 大小的 `long long` 数组。然而还是 MLE，怎么进一步优化？

可以发现我们超的并不多，所以把上文的 `pw` 数组改成 `int` 就过了……

虽然是贴着边，但是过了不是吗。实测 $494\text{MB}$，有惊无险。

完整代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod = 998244353, msu = 15000005;
int a, b, c, k, fac[msu], ifac[msu], F[msu], ip3[msu], inv3;
signed pw[msu];
bool vis[msu];
int res;
int qpow(int x, int k){
	int ans = 1;
	while (k){
		if (k & 1)
			ans = ans * x % mod;
		x = x * x % mod;
		k >>= 1;
	}
	return ans;
}
void ini(int mxn){
	fac[0] = ip3[0] = 1;
	for (int i = 1; i <= mxn; i++)
		fac[i] = fac[i - 1] * i % mod;
	inv3 = qpow(3, mod - 2);
	for (int i = 1; i <= mxn; i++)
		ip3[i] = ip3[i - 1] * inv3 % mod;
	ifac[mxn] = qpow(fac[mxn], mod - 2);
	for (int i = mxn - 1; ~i; i--)
		ifac[i] = ifac[i + 1] * (i + 1) % mod;
	for (int i = 1; i <= mxn; i++)
		pw[i] = 1;
	for (int i = 2; i <= mxn; i++){
		if (!vis[i]) 
			pw[i] = qpow(i, k);
		else
			continue;
		for (int j = i + i; j <= mxn; j += i){
			pw[j] = 1ll * pw[j / i] * pw[i] % mod;
			vis[j] = 1;
		}
	}
}
int C(int n, int m){
	if (m < 0 || m > n)
		return 0;
	return fac[n] * ifac[m] % mod * ifac[n - m] % mod;
}
int nm(int x){
	return (x % mod + mod) % mod; 
}
void calC(){
	F[b + c] = 1;
	for (int i = b + c - 1; i; i--)
		F[i] = nm(2 * F[i + 1] - C(b + c - i - 1, b) - C(b + c - i - 1, c));
	for (int t = 1; t <= b + c; t++){
		int xs = pw[t] * ip3[a + b + c - t] % mod * C(a + b + c - t, a) % mod;
		res = (res + xs * F[t] % mod) % mod;
	}
	F[a + c] = 1;
	for (int i = a + c - 1; i; i--)
		F[i] = nm(2 * F[i + 1] - C(a + c - i - 1, a) - C(a + c - i - 1, c));
	for (int t = 1; t <= a + c; t++){
		int xs = pw[t] * ip3[a + b + c - t] % mod * C(a + b + c - t, b) % mod;
		res = (res + xs * F[t] % mod) % mod;
	}
	F[a + b] = 1;
	for (int i = a + b - 1; i; i--)
		F[i] = nm(2 * F[i + 1] - C(b + a - i - 1, b) - C(b + a - i - 1, a));
	for (int t = 1; t <= a + b; t++){
		int xs = pw[t] * ip3[a + b + c - t] % mod * C(a + b + c - t, c) % mod;
		res = (res + xs * F[t] % mod) % mod;
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> a >> b >> c >> k;
	ini(a + b + c);
	calC();
	cout << res * inv3 % mod;
	return 0;
}
```

### 【后记】

别怕未来的模样/辜负曾经的凝望。CSP2025 RP++！

如有笔误等，敬请指出。
