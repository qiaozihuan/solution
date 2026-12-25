题意：把序列划分成 $r,q$ 两个序列，使得 $r$ 中的前缀最小值个数与 $q$ 中前缀最大值个数之和最大。

我们枚举 $r$ 和 $q$ 最后一次不交叉的分界点 $i$，并设 $M,m$ 分别为 $r$ 和 $q$ 中的最小值、最大值。显然，$M,m$ 中有一个为 $p_i$，而另一个我们可以用 `set` 简单求出。我们枚举 $p_i$ 是 $M$ 还是 $m$，那么 $[1,i]$ 的答案是容易递推求出的。

而对于 $(i,n]$，我们可以注意到 $r$ 和 $q$ 可以分别取到后缀的 LDS 和 LIS。我们设交叉后 $r,q$ 的第一个值分别为 $a,b$。我们有四种情况：$b>M>a>m,b>M>m>a,M>b>m>a,M>b>a>m$。但是仔细观察可以发现不可能有 $M>b>a>m$ 的情况，因为这样我们交换 $a,b$ 所在序列肯定不劣。

注意到剩下的情况要么有 $b>M>a$ 要么有 $a<m<b$，即会对 LIS 和 LDS 的开头有相同的阈值限制，直接树状数组维护即可。所以写的时候枚举分界点是峰还是反峰，然后再枚举后缀的开头阈值是 $M$ 还是 $m$ 即可。

时间复杂度 $\mathcal O(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2e5 + 5;
inline int lowbit(int x) { return x & (-x); }
int T, n, p[N], mn[N], mx[N], f[N], g[N], rk[N];
struct BIT1 {
	int tr[N];
	inline void Add(int x, int d) { for(; x; x -= lowbit(x)) tr[x] = max(tr[x], d); }
	inline int Q(int x) { int ret = 0; x = max(x, 1); for(; x <= n; x += lowbit(x)) ret = max(ret, tr[x]); return ret; }
} t1;
struct BIT2 {
	int tr[N];
	inline void Add(int x, int d) { for(; x <= n; x += lowbit(x)) tr[x] = max(tr[x], d); }
	inline int Q(int x) { int ret = 0; x = min(x, n); for(; x; x -= lowbit(x)) ret = max(ret, tr[x]); return ret; }
} t2;
int main() {
	scanf("%d", &T);
	while(T--) {
		scanf("%d", &n); for(int i = 1; i <= n; i++) scanf("%d", &p[i]), rk[p[i]] = i;
		rk[0] = 0, rk[n+1] = 0, p[n+1] = 0; set <int> s; s.insert(0); s.insert(n + 1);
		for(int i = 1; i <= n; i++) {
			auto it = s.lower_bound(p[i]);
			int L = rk[*prev(it)], R = rk[*it];
			f[i] = f[L] + 1, g[i] = g[R] + 1, mn[i] = R, mx[i] = L; s.insert(p[i]);
		}
		memset(t1.tr, 0, sizeof(t1.tr)); memset(t2.tr, 0, sizeof(t2.tr));
		int ans = 0;
		for(int i = n; i >= 1; i--) {
			ans = max(ans, f[i] + g[mn[i]] + t1.Q(p[i]) + t2.Q(p[i]));
			ans = max(ans, f[i] + g[mn[i]] + t1.Q(mn[i] ? p[mn[i]] : p[i]) + t2.Q(mn[i] ? p[mn[i]] : p[i]));
			ans = max(ans, g[i] + f[mx[i]] + t1.Q(p[i]) + t2.Q(p[i]));
			ans = max(ans, g[i] + f[mx[i]] + t1.Q(mx[i] ? p[mx[i]] : p[i]) + t2.Q(mx[i] ? p[mx[i]] : p[i]));
			t1.Add(p[i], t1.Q(p[i]) + 1), t2.Add(p[i], t2.Q(p[i]) + 1);
		}
		printf("%d\n", ans);
	}
	return 0;
}
```
