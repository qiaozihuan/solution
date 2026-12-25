在进入题解之前，我要先记 $f(n, k)$ 表示在 $n$ 个元素里选 $k$ 个位置（可以重复选）的方案数。

不难发现，其实对于 $S$ 和 $P$ 的选取是独立的，所以可以分开来考虑。

首先考虑总共有多少种合法情况（也就是求分母 $q$），假设现在只考虑 $S$。由于值域是 $[1, n]$，那么这个问题的答案显然为 $f(n, 4)$。因为 $S$ 和 $P$ 相互独立，而且值域相同，所以总情况数就是 $f^2(n, 4)$。

接下来考虑怎么计算总贡献。对于每个编号和对应的歌曲，能产生贡献的要求是，这个编号和歌曲在 $P_1$ **和** $S_1$ **均**被选到，在 $P_2$ **或** $S_2$ 中不被选到。

仔细读一下，感觉这个问题似乎可以用容斥原理。

假设任意两个编号对应的歌曲互不相同，那么有：

- 设 $A(i)$ 表示 $i$ 在 $P_1$ （或者 $S_1$）一定取到，在 $P_2$ （或者 $S_2$）**无所谓** 的方案数；
- 设 $B(i)$ 表示 $i$ 在 $P_1$ （或者 $S_1$）一定取到，在 $P_2$ （或者 $S_2$）**一定取不到** 的方案数。

这样对于每一组编号和歌曲 $(i, a_i)$，贡献就是 $A(i)B(a_i) + B(i)A(a_i) - B(i)B(a_i)$。

可惜这道题并不保证这个性质，也就是说不同的编号可能对应着相同的歌曲，那么这样计算答案就会偏大。

考虑实际的情况，也就是对于一个歌曲 $x$，可能有一大堆的编号 $i$，它们都满足 $a_i = x$。

单独考虑乐曲 $x$，那么 $A(x)$ 和 $B(x)$ 的定义是不变的。

对于满足 $a_i = x$ 的编号 $i$，我们假设它们构成一个集合 $T_x$，那么此时 $A(T_x)$ 和 $B(T_x)$ 的定义是：

- 设 $A(T_x)$ 表示 $\exist i \in T_x$，使得 $i$ 在 $P_1$ 一定取到，在 $P_2$ **无所谓** 的方案数；
- 设 $B(T_x)$ 表示 $\exist i \in T_x$，使得 $i$ 在 $P_1$ 一定取到，且**不存在任何 $i \in T_x$，使得 $i$ 在 $P_2$ 取得到** 的方案数。

那么对于任意一个歌曲 $x$，它的贡献就是：

$$
A(T_x)B(x) + B(T_x)A(x) - B(T_x)B(x)
$$

对于所有的歌曲 $x \in [1, n]$ 把这些贡献求和即可。

现在考虑对于歌曲 $x$，怎么计算 $A(x)$ 和 $B(x)$。

对于 $A(x)$：假设 $S_1 = [a, d], S_2 = [b, c]$，那么一定有 $x \in [a, b)$ 或 $x \in (c, d]$ 或 $x \in [b, c]$，分别计算可以得到：

$$
A(x) = xf(n-x, 3) + (n-x+1)f(x-1, 3) + f(x, 2)f(n-x+1, 2)
$$

对于 $B(x)$：其实也就是将 $A(x)$ 中，$x \in [b, c]$ 的情况去掉，那么有：

$$
B(x) = xf(n-x, 3) + (n-x+1)f(x-1, 3)
$$

然后考虑计算 $A(T_x)$ 和 $B(T_x)$。

对于 $A(T_x)$：感觉直接算有点难，那么正难则反，我们可以用总共的选取方案 $f(n, 4)$，减去 $S_1$ 取不到 $T_x$ 中元素的方案。

怎么求 $S_1$ 取不到 $T_x$ 中元素的方案？假设我们将 $0$ 和 $n+1$ 这两个端点放入 $T_x$，那么对于 $T_x$ 中任意两个相邻元素 $l$ 和 $r$，那么产生的贡献就是 $f(r-l-1, 4)$。（也就是端点不超过这个空区间的方案数）

于是有：

$$
A(T_x) = f(n, 4) - \sum \limits_{i=1}^{|T_x|-1}f({T_x}_{i+1} - {T_x}_i - 1, 4)
$$

其中 ${T_x}_i$ 表示集合 $T_x$ 中第 $i$ 大的元素。

  对于 $B(T_x)$：还是先考虑 $T_x$ 中两个相邻元素 $l, r$，那么一定有 $P_2 \in [l, r]$，并且 $P_1$ 中至少含有 $l$ 和 $r$ 的其中一个。不难想到这样计算一定不会重复。

  那么如何计算？分类讨论即可。对于 $l \in P_1, r \notin P_1$，方案为 $lf(r-l-1, 3)$（也就是把左端点放到 $l$ 左边去，右边三个端点在 $[l+1, r-1]$ 里任选）。
  
  对于 $r \in P_1, l \notin P_1$，方案为 $(n-r+1)f(r-l-1, 3)$（右端点放到 $r$ 右边去，左边三个端点在 $[l+1, r-1]$ 里任选）。

  对于 $l \in P_1$ 且 $r \in P_1$，方案为 $l(n-r+1)f(r-l-1, 2)$（左右端点分别放到 $l$ 左边和 $r$ 右边，然后中间两个端点在 $[l+1, r-1]$ 里任选）。

  于是有：
  
$$
B(T_x) = \sum \limits_{i=1}^{|T_x|-1} \left( {T_x}_i f({T_x}_{i+1} - {T_x}_i -1, 3) + (n-{T_x}_{i+1}+1)f({T_x}_{i+1}-{T_x}_i -1, 3) + {T_x}_i(n-{T_x}_{i+1}+1)f({T_x}_{i+1}-{T_x}_{i}-1, 2) \right)
$$

（虽然有点复杂，但是写成代码就会好很多）

最后一个问题，**如何求出 $f(n, k)$？**

考虑在 $n$ 个元素中这 $k$ 个元素占用了多少个真实的位置，假设占用 $i$ 个位置，那么方案就应该是 $\binom{n}{i} \binom{k-1}{i-1}$。

所以：

$$
f(n, k) = \sum \limits_{i=1}^{\min \{n, k\} } \binom{n}{i} \binom{k-1}{i-1}
$$

预处理出阶乘和阶乘逆元，总时空复杂度 $O(n)$。

```cpp
#include <iostream>
#include <cstdio>
using namespace std;
typedef long long ll;

const ll mod = 1e9 + 7;
const int maxn = 5e5 + 5;
const int maxm = 5e5;

inline int chk(ll x) { return x >= mod ? x-mod : x; }

int n, ans;
int jc[maxn], invjc[maxn], last[maxn], cntA[maxn], cntB[maxn];

int fpm(int a, int k = mod-2) {
	int res = 1;
	while(k) {
		if(k&1) res = 1ll*res*a % mod;
		a = 1ll*a*a % mod;
		k >>= 1;
	}
	return res;
}

void init(int n) {
	jc[0] = 1;
	for(int i = 1; i <= n; i++) jc[i] = 1ll * jc[i-1] * i % mod;
	invjc[n] = fpm(jc[n]);
	for(int i = n; i >= 1; i--) invjc[i-1] = 1ll * invjc[i] * i % mod;
}

inline ll C(int n, int k) { return 1ll * jc[n] * invjc[k] % mod * invjc[n-k] % mod; }

int f(int n, int k) {
	int res = 0;
	for(int i = 1; i <= min(n, k); i++) res = chk(res + C(n, i) * C(k-1, i-1) % mod);
	return res;
}

inline int A(int x) { return chk(chk(1ll*x*f(n-x, 3) % mod + 1ll*(n-x+1)*f(x-1, 3) % mod) + 1ll*f(x, 2)*f(n-x+1, 2) % mod); }

inline int B(int x) { return chk(1ll*x*f(n-x, 3) % mod + 1ll*(n-x+1)*f(x-1, 3) % mod); }

int main() {
	scanf("%d", &n);
	init(maxm);
	for(int i = 1, x; i <= n; i++) {
		scanf("%d", &x);
		int l = last[x], r = last[x] = i;
		cntA[x] = chk(cntA[x] + f(r-l-1, 4));
		cntB[x] = chk(chk(cntB[x] + 1ll*l*f(r-l-1, 3) % mod) + chk(1ll*(n-r+1)*f(r-l-1, 3) % mod + 1ll*l*(n-r+1) % mod *f(r-l-1, 2) % mod));
	}
	for(int x = 1; x <= n; x++) if(last[x]) {
		cntA[x] = chk(f(n, 4) + mod - chk(cntA[x] + f(n-last[x], 4)));
		cntB[x] = chk(cntB[x] + 1ll*last[x]*f(n-last[x], 3) % mod);
		ans = chk(ans + chk(chk(1ll*cntA[x]*B(x) % mod + 1ll*cntB[x]*A(x) % mod) + mod - 1ll*cntB[x]*B(x) % mod));
	}
	printf("%d\n", 1ll * ans * fpm(fpm(f(n, 4), 2)) % mod);
	return 0;
}
```
