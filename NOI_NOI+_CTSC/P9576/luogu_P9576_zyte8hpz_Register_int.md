用 $S(l,r)$ 来表示 $S$ 左端点为 $l$，右端点为 $r$ 的子串。先来观察 $l'$ 和 $r'$ 能选在什么地方。

先来计算 $T$ 直接出现在 $S$ 中的情况。合法的删去子串的方案只有两类：均在 $T$ 左侧或均在 $T$ 右侧，可以直接计算。

其余情况不难发现满足三个要求：

- $r'-l'\ge m$。
- $S(l',r')$ 与 $T$ 的最长公共前、后缀长度之和 $\ge m$。

分别对 $S$ 的正反串跑一遍扩展 KMP，即可得到 $S$ 所有子串与 $T$ 的最长公共前、后缀长度。下文设 $x_i=\text{LCP}(S(i,n), T)$，$y_i=\text{LCS}(S(1,i), T)$。

先来计算方案数。假设我们已经选定了 $l',r'$，那么我们需要选定一段区间 $l,r$ 来满足删除后该串与 $T$ 相等。由于区间 $[l,r]$ 的长度固定，我们只需要考虑 $l$ 在 $x_i$ 上删去的后缀长度。根据前后缀长度的限制，可以得到方案数为：

$$\min(m,x_{l'}+1)-\max(1,m-y_{r'})$$

很明显，前半部分只跟 $x$ 有关，后半部分只跟 $y$ 有关，可以拆开考虑。现在能造成贡献的 $l',r'$ 满足：

- $l'\le r'-m$
- $m-x_{l'}\le y_{r'}$

显然是一个二维偏序关系，使用树状数组统计答案。时间复杂度 $O(n+m+n\log m)$。

~~鲜花：凭啥开 2s，我最大点就跑了 23ms。~~

# AC 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 4e5 + 10;

int z[MAXN];

inline 
void getz(char *s, int n) {
	z[1] = n;
	for (int i = 2, l = 0, r = 0; i <= n; i++) {
		z[i] = i <= r ? min(z[i - l + 1], r - i + 1) : 0;
		while (i + z[i] <= n && s[i + z[i]] == s[z[i] + 1]) z[i]++;
		if (i + z[i] - 1 > r) l = i, r = i + z[i] - 1;
	}
}

inline 
void exkmp(char *s, char *t, int n, int *p) {
	for (int i = 1, l = 0, r = 0; i <= n; i++) {
		if (i <= r) p[i] = min(z[i - l + 1], r - i + 1);
		while (i + p[i] <= n && s[i + p[i]] == t[p[i] + 1]) p[i]++;
		if (i + p[i] - 1 > r) l = i, r = i + p[i] - 1;
	}
}

ll c[MAXN], d[MAXN]; int n, m;

inline 
void add(int k, int x) {
	for (int i = ++k; i <= m + 1; i += i & -i) c[i]++, d[i] += x;
}

inline 
ll ask(int k) {
	ll res = 0;
	for (int i = ++k; i; i &= i - 1) res += c[i];
	return res;
}

inline 
ll query(int k) {
	ll res = 0;
	for (int i = ++k; i; i &= i - 1) res += d[i];
	return res;
}

inline 
ll s2(ll n) {
	return (n + 1) * n / 2;
}

int x[MAXN], y[MAXN]; ll ans;

char s[MAXN], t[MAXN];

int main() {
	scanf("%s%s", s + 1, t + 1);
	n = strlen(s + 1), m = strlen(t + 1);
	getz(t, m), exkmp(s, t, n, x);
	reverse(s + 1, s + n + 1), reverse(t + 1, t + m + 1);
	getz(t, m), exkmp(s, t, n, y), reverse(y + 1, y + n + 1);
	for (int i = 1; i <= n; i++) if (y[i] == m) ans += s2(i - m) + s2(n - i);
	for (int i = m + 1; i <= n; i++) {
		add(m - x[i - m], min(m, x[i - m] + 1));
		ans += query(y[i]) - max(1, m - y[i]) * ask(y[i]);
	}
	printf("%lld", ans);
}
```
