### Solution
考虑在每次操作实时维护 $f(t)$。发现 $k$ 很小，且字符串合并分裂只涉及到 $k^2$ 级别的字符串，于是可以在分裂合并时暴力遍历计算答案。

直接用字符串哈希维护即可。区间合并和分裂怎么维护？~~FHQ!~~ 最开始想到平衡树合并，后来发现只用链表就可以了。 

由于哈希值很大，于是外面的桶要手写哈希，`map` 带 $\log$ 会超时。查询时不能 $k \lvert S \rvert$，所以直接维护 $[1:i-k]$ 和 $[1:i]$ 的哈希减一下即可。由于 $c \le 1000$，如果只有一段，那么子串只有 $nk$ 个，所以合并总复杂度若不重复遍历则为 $O(nk)$。分裂是 $O(ck^2)$ 的，所以总时间复杂度 $O(nk+ck^2+\sum \lvert S \rvert)$，空间复杂度 $O(n +\lvert S \rvert)$，可以通过。但其实我的代码是 $O(nk^2+\sum \lvert S \rvert )$ 的，做到 $O(nk)$ 只要预处理下前 $k$ 个和后 $k$ 个的哈希接起来即可。~~但也 AC 了。~~
### Code
```cpp
#include <bits/stdc++.h>

using namespace std;

using LL = long long;
using PII = pair<int, int>;
using PLL = pair<LL, LL>;
using ULL = unsigned long long;

#define ppc(x) __builtin_popcount(x)
#define clz(x) __builtin_clz(x)

bool Mbe;

//template above

const int N = 2e5 + 10, M = 1e7 + 10, Size = 1e6 + 3, mod = 998244353;

inline void read(int &s)
{
	s = 0; char c = getchar();
	while (c < 48 || c > 57) c = getchar();
	while (c >= 48 && c <= 57) s = (s << 3) + (s << 1) + (c ^ 48), c = getchar(); 	
}

int n, m;
char s[M];
int l[N], r[N];
int a[N];

struct Hash
{
	struct Edge { ULL v; int w, nxt; } e[N * 55];
	int h[Size + 10], idx;
	int &operator [] (ULL v)
	{
		for (int i = h[v % Size]; i; i = e[i].nxt)
			if (e[i].v == v) return e[i].w;
		e[ ++ idx] = {v, 0, h[v % Size]}; h[v % Size] = idx;
		return e[idx].w;
	}
} S;

void solve()
{
	read(n), read(m);
	for (int i = 1; i <= n; i ++ ) read(a[i]);
	for (int i = 1; i <= n; i ++ ) l[i] = r[i] = -1, S[a[i]] ++ ;
	while (m -- )
	{
		int op, x, y; scanf("%d", &op);
		if (op == 1)
		{
			scanf("%d%d", &x, &y);
			r[x] = y, l[y] = x; 
			int w = x;
			for (int _ = 1; _ < 50; _ ++ ) if (~l[w]) w = l[w];
			while (w != y) // 暴力循环维护 f(t)
			{
				int len = 0, nw = w; ULL v = 0;
				bool f = 0;
				while (~nw)
				{
					v = v * 10 + a[nw]; len ++ ;
					if (len > 50) break ;
					if (nw == y) f = 1;
					if (f) S[v] ++ ; nw = r[nw];
				}
				w = r[w];
			}
		}
		else if (op == 2)
		{
			scanf("%d", &x); y = r[x];
			int w = x;
			for (int _ = 1; _ < 50; _ ++ ) if (~l[w]) w = l[w];
			while (w != y)
			{
				int len = 0, nw = w; ULL v = 0;
				bool f = 0;
				while (~nw)
				{
					v = v * 10 + a[nw]; len ++ ;
					if (len > 50) break ;
					if (nw == y) f = 1;
					if (f) S[v] -- ; nw = r[nw]; // 分裂减去贡献
				}
				w = r[w];
			}
			r[x] = -1, l[y] = -1;
		}
		else
		{
			int k; scanf("%s%d", s + 1, &k); int len = strlen(s + 1);
			int res = 1; ULL p = 1; for (int _ = 1; _ <= k; _ ++ ) p *= 10;
			ULL hl = 0, hr = 0;
			for (int i = 1; i <= k; i ++ ) hr = hr * 10 + (s[i] - '0');
			for (int i = k; i <= len; i ++ )
			{
				res = (LL)res * S[hr - hl * p] % mod;
				if (i < len) hr = hr * 10 + (s[i + 1] - '0');
				hl = hl * 10 + (s[i - k + 1] - '0'); // 前后滚动 Hash 计算答案
			}
			printf("%d\n", res);
		}
	}
}
 
bool Med;
int main()
{
	fprintf(stderr, "%.3lf MB\n", (&Mbe - &Med) / 1048576.0);
	#ifdef xuyiyang
		freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	#endif

	int T = 1;
	while (T -- ) solve();

	fprintf(stderr, "%.3lf ms\n", 1e3 * clock() / CLOCKS_PER_SEC);
	return 0;
}
```
