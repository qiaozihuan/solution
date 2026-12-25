### 思路

可以说是模板题了，非常好。

首先转化问题。

每个点的贡献相当与一段前缀和。

那么我们直接对整个序列做前缀和。

那么所有修改操作也变成了区间加等差序列。

考虑如何维护。

发现这个东西使用基本的数据结构不太好维护。

使用分块。

我们将每个点的贡献记为 $a_i$。

那么对于所有在块 $p$ 内的点，可以维护 $k_p,b_p$。

每个点实际的贡献即为，$sum_i=a_i+k_p\times i+b_p$。

这个式子是什么意思呢。

由于等差数列可以看作一条一次函数，那么我们可以对于整块的修改转化成修改这两个标记。

修改现在已经比较优秀了。

如何查询？

发现这个每个点的贡献是一个形如一次函数的东西。

想到了什么。

斜率优化!

我们可以尝试将其与斜率优化进行一些联系。

考虑点 $i$ 什么时候比点 $j$ 优。

$$a_i+k_p\times i+b_p>a_j+k_p\times j+b_p$$

$$a_i+k_p\times i>a_j+k_p\times j$$

$$k_p\times (i-j)>a_j-a_i$$

$$k_p>\frac{a_j-a_i}{i-j}$$

$$-k_p<\frac{a_i-a_j}{i-j}$$

发现我们得到了一个与斜率优化很像的式子。

那么依据套路，我们只需要维护斜率单调下降的图像就可以了。

实际就是一个上凸壳。

所以查询的时候，因为上面的式子有斜率的单调性。

我们可以在凸包上二分斜率。

这样就从斜率优化的角度得到了和其他题解类似的方法。

所以感觉分块来维护凸包的本质还是与斜率优化有关，或者两者本来就出自同源，没有本质的区别。

这样复杂度就被优化到了 $O(\sqrt{n}\log n)$

当然三分也可以做，凸壳上每个点的贡献都不同，并且呈单峰函数。

不过二分常数更小。

### Code

目前（2023-12-29）是最优解。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define x first
#define y second
#define int long long
#define mp(x, y) make_pair(x, y)
#define eb(...) emplace_back(__VA_ARGS__)
#define fro(i, x, y) for(int i = (x); i <= (y); i++)
#define pre(i, x, y) for(int i = (x); i >= (y); i--)
inline void JYFILE19();

typedef int64_t i64;
typedef pair<int, int> PII;

bool ST;
const int N = 1e5 + 10;
const int B = 300;

int n, m, a[N], top[N], stk[N];
int b[N], k[N], L[N], R[N], pos[N];

inline void push(int p)
{
	fro(i, L[p], R[p])
		a[i] = a[i] + b[p] + i * k[p];
	b[p] = k[p] = 0;
}
inline int get(int i)
	{ return a[i] + k[pos[i]] * i + b[pos[i]]; }
inline int mul(int x1, int y1, int x2, int y2)
	{ return (x1 * y2 - x2 * y1); }
inline int mul(int x, int y, int z)
{
	int x1 = y - z, y1 = a[y] - a[z];
	int x2 = x - z, y2 = a[x] - a[z];
	return mul(x1, y1, x2, y2);
}
inline void rebuild(int p)
{
	top[p] = L[p];
	fro(i, L[p], R[p])
	{
		while(top[p] >= L[p] + 2 && mul(stk[top[p] - 1], stk[top[p] - 2], i) >= 0)
			top[p]--;
		stk[top[p]++] = i;
	}
}
inline void upd(int l, int r, int y)
{
	push(pos[l]);
	fro(i, l, R[pos[l]])
		a[i] += min(r - l + 1, i - l + 1) * y;
	fro(i, pos[l] + 1, pos[n])
		b[i] += (r - l + 1) * y;
	rebuild(pos[l]);
}
inline void change(int l, int r, int y)
{
	if(pos[l] == pos[r])
		return upd(l, r, y);
	upd(l, R[pos[l]], y); int len = 0;
	fro(i, pos[l] + 1, pos[r] - 1)
		k[i] += y, b[i] -= y * R[pos[l]], len += (R[i] - L[i] + 1);
	fro(i, pos[r], pos[n]) b[i] += len * y;
	upd(L[pos[r]], r, y);
}
inline int get(int l, int r)
{
	int res = -1e17;
	fro(i, l, r) res = max(res, get(i));
	return res;
}
inline int ask(int l, int r)
{
	if(pos[l] == pos[r]) return get(l, r);
	int res = max(get(l, R[pos[l]]), get(L[pos[r]], r));
	fro(i, pos[l] + 1, pos[r] - 1)
	{
		int r = top[i], cur = L[i];
		pre(j, 7, 0) if(cur + (1<<j) < r)
		{
			int nxt = cur + (1<<j);
			if(-k[i] * (stk[nxt] - stk[nxt - 1]) < a[stk[nxt]] - a[stk[nxt - 1]])
				cur = nxt;
		}
		res = max(res, get(stk[cur]));
	}
	return res;
}
signed main()
{
	JYFILE19();
	cin >> n;
	fro(i, 1, n) cin >> a[i];
	fro(i, 1, n) a[i] = a[i] + a[i - 1];
	fro(i, 1, n) pos[i] = (i - 1) / B + 1;
	fro(i, 1, n) R[pos[i]] = i;
	pre(i, n, 1) L[pos[i]] = i;
	fro(i, 1, pos[n]) rebuild(i);
	cin >> m;
	fro(i, 1, m)
	{
		int op, x, y, k;
		cin >> op >> x >> y;
		if(op == 0)
		{
			cin >> k;
			change(x, y, k);
		}
		if(op == 1)
		{
			cout << ask(x, y) << "\n";
		}
	}
	return 0;
}
bool ED;
inline void JYFILE19()
{
	// freopen("", "r", stdin);
	// freopen("", "w", stdout);
	ios::sync_with_stdio(0), cin.tie(0);
	double MIB = fabs((&ED-&ST)/1048576.), LIM = 125;
	cerr << "MEMORY: " << MIB << endl, assert(MIB<=LIM);
}
```
