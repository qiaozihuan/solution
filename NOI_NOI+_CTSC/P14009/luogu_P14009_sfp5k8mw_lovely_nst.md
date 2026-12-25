给出一个 $\mathcal{O}(n\sqrt V)$ 的做法。该做法实测效率极高，目前全站次优解。

考虑最大公约数容斥，设 $f_v$ 表示满足 $v|\gcd(b_1,b_2,\dots,b_{r-l},b_{r-l+1})$ 的区间个数。显然，对于一个位置 $i$，$b_i$ 有 $\lfloor\frac{a_i}v\rfloor$ 种选择方案（$b_i$ 是 $v$ 的倍数）。于是可以得到：

$$
f_v=\sum_{l=1}^n\sum_{r=l}^n\prod_{i=l}^r \lfloor\frac{a_i}v\rfloor
$$

考虑对每个 $a_i$ 进行整除分块，可以得到每一位最多改变 $\mathcal{O}(\sqrt a_i)$ 次。于是可以枚举 $v$ 然后用线段树维护单点修改，查询所有区间的乘积和。这个可以通过左侧和右侧的答案以及跨过中点的区间贡献之和算出，具体就是维护区间答案、区间乘积、区间前后缀乘积和即可。时间复杂度 $\mathcal{O}(n\sqrt V\log n)$。

科技登场，不难想到一种均摊的维护方式。设 $x=\lfloor\frac{a_i}v\rfloor$ 对于每一位再多维护一个值 $b_i$ 表示最大满足 $\lfloor\frac{a_i}{b_i}\rfloor>x$ 的 $b_i$，区间维护 $b_i$ 最大值。

于是，当每一次上限收缩时，只需判断区间最大值决定是否向下递归即可。时间复杂度 $\mathcal{O}(n\sqrt V\log n)$。吗？

直觉就是当每次修改都很分散时 $\log$ 就会卡满。我们可以对 $v$ 分讨。

- $v\le \sqrt V$

  此时所有数都被限制在 $\sqrt V$ 以下，钦定所有位置每次都要改变，也就是枚举整棵线段树，单次时间复杂度 $\mathcal{O}(n)$。而最多操作 $\sqrt V$ 次，这一块的时间复杂度显然是 $\mathcal{O}(n\sqrt V)$ 的。

- $v>\sqrt V$

  设 $v$ 收缩时有 $k_v$ 个叶子要修改。根据经典结论，此时**斯坦纳树**的大小是 $\mathcal{O}(k_x\log \frac{n}{k_x})$，证明比较复杂。

  然后考虑分块处理。设 $X=2^k\sqrt V$，$v\in[X,2X)$。这时每个元素改变的次数至多 $\mathcal{O}(\frac VX)$，总共改变的次数至多为 $\mathcal{O}(\frac {nV}X)$。带入斯坦纳树大小也就是，

$$
\sum_{i=X}^{2X-1} k_i\le \mathcal{O}(\frac {nV}X)
$$
$$
\sum_{i=X}^{2X-1} k_i\log \frac{n}{k_i}
$$

然后求以上式子的最大值。由于 $f(x)=x\log \frac nx$ 是凸的（求二阶导可得到 $f''(x)= -\frac 1x$，原函数的定义域为 $(0,+\infty)$，因此当 $x>0$ 时 $-\frac 1x<0$，也就是原函数上凸），根据 Jensen 不等式可以得出 $k_i=\frac {nV}{X^2}$ 时最优，带入可得：

$$
\sum_{i=X}^{2X-1} k_i\log \frac{n}{k_i}\le \frac{nV}X\log \frac{X^2}V=\frac{n\sqrt V}{2^k}\cdot k=n\sqrt V\cdot \frac{k}{2^k}
$$

现在只需要证明 $\sum_{k=0}^{+\infty} \frac k{2^k}$ 是收敛的就完备了。直接积分：

$$
\int_{1}^{+\infty} \frac x{2^x}\text{dx} = \frac{\ln\left(2\right)+1}{2\ln^{2}\left(2\right)}
$$

离散情况下求和的值为 $S$，连续情况下积分后的值为 $S'$，其满足 $S<S'<2S$，也就是说离散情况下求和也是收敛的，最终的值接近 $2$。

最后得出，这部分时间复杂度为 $\mathcal{O}(n\sqrt V)$。上述全部过程总时间复杂度 $\mathcal{O}(n\sqrt V)$。

:::success[AC Code]
```cpp
#include <bits/stdc++.h>
#define ll long long
#define lc (p << 1)
#define rc (p << 1 | 1)
using namespace std;
const int N = 7e4 + 5 , mod = 998244353;
int n;
int a[N];
int tr[N << 2] , sl[N << 2] , sr[N << 2] , sum[N << 2] , mx[N << 2];
inline void push_up (int p)
{
	mx[p] = max (mx[lc] , mx[rc]);
	tr[p] = (tr[lc] + tr[rc] + 1ll * sr[lc] * sl[rc]) % mod;
	sl[p] = (1ll * sl[rc] * sum[lc] + sl[lc]) % mod;
	sr[p] = (1ll * sr[lc] * sum[rc] + sr[rc]) % mod;
	sum[p] = 1ll * sum[lc] * sum[rc] % mod;
}
void build (int p = 1 , int s = 1 , int t = n)
{
	if (s == t)
	{
		mx[p] = a[s];
		return ;
	}
	int mid = s + t >> 1;
	build (lc , s , mid);
	build (rc , mid + 1 , t);
	mx[p] = max (mx[lc] , mx[rc]);
}
void upd (int x , int p = 1 , int s = 1 , int t = n)
{
	if (mx[p] < x) return ;
	if (s == t)
	{
		int w = a[s] / mx[p];
		tr[p] = sum[p] = sl[p] = sr[p] = w;
		mx[p] = a[s] / (w + 1);
		return ;
	}
	int mid = s + t >> 1;
	upd (x , lc , s , mid);
	upd (x , rc , mid + 1 , t);
	push_up (p);
}
int f[N];
signed main ()
{
	ios::sync_with_stdio (0);
	cin.tie (0) , cout.tie (0);
	cin >> n;
	int V = 0;
	for (int i = 1;i <= n;i ++) cin >> a[i] , V = max (V , a[i]);
	build ();
	for (int i = V;i >= 1;i --)
	{
		ll w = 0;
		for (int j = i + i;j <= V;j += i) w += f[j];
		upd (i);
		f[i] = (tr[1] - w % mod);
	}
	f[1] %= mod;
	if (f[1] < 0) f[1] += mod;
	cout << f[1];
	return 0;
}
```
:::
