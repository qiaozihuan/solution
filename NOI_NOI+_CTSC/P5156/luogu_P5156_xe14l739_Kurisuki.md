没看懂其他几篇题解在写什么（处理方法），所以写点自己的理解。前面的充要条件都是一样的。

求第 $K$ 大，并且 $K$ 相当大，猜测一下这个操作是有很好的计数性质的。看一看怎么判定一个集合是否合法。

经过手摸，能感受出来两个性质：（设 $S$ 是钦定的子序列，$T$ 是没有钦定的子序列）

- 经过操作后 $T$ 内的元素相对位置不变。
  
- 经过操作后 $S$ 内部不存在逆序对。
  

第一条性质容易理解。从而引申出来一个性质：$T$ 必然是一个递增子序列。

进一步推导发现，不存在 $x\in S, y\in T,x<y,a_x>a_y$，也就是两子序列间没有逆序对。证明并不难，由于 $T$ 中元素递增，所以最容易和 $x$ 左右最近的 $T$ 中元素。而根据题中操作这种情况不可能出现。

可以注意到，对于 $S$ 中相邻两元素 $x,y$，若初始 $a_x>a_y$ 则经过操作可以消除这个逆序对。

上面说了很多，总结出来就是，$S$ 合法的充要条件是 $T$ 是递增子序列。所以第一问就是 $n - \mathrm{len(LIS)}$。

考虑第二问。$S$ 很牛魔，比较好利用上的是 $T$。根据题中的“字典序”比较方法，我们发现第 $K$ 小的 $S$ 对应第 $K$ 大的 $T$。这里的证明可以考虑画两条数轴，分别从上面扣几个数就能感受出来。

终于来到了处理。对于限制长度为 LIS 的问题，我们把原序列中元素按 $f$ 分层（$f_i$ 表示 $a_i$ 结尾的 LIS 长度）后，在层与层之间转移。

如果我们知道 $i$ 开头的 LIS 数量 $g_i$ 就可以得出答案。按层枚举，层内 $a$ 降序排序，若 $g_i<K$ 则 $K\gets K-g_i$，否则记录 $i$ 的位置然后继续往高层扫。

如何处理 $g_i$？限制是 $f_j=f_i+1,j>i,a_j>a_i$。因为我们层内按 $a$ 降序排序，所以分别用分层转移，树状数组，双指针维护即可。时间复杂度 $\mathcal O(n\log n)$。

感觉很鬼畜啊，太菜了理解不了正常的写法呃。注意 $g$ 可能会爆 `long long` 所以运算过程中不断和一个大整数 check min。

```cpp
#include <bits/stdc++.h>
#define pb emplace_back
#define fir first
#define sec second

using i64 = long long;
using pii = std::pair<int, int>;

constexpr int maxn = 1e5 + 5, MAXN = 3e6;
constexpr i64 inf = 2e18;
int n, a[maxn], g[maxn], cnt, h[maxn];
std::vector<int> G[maxn];
i64 f[maxn], k;
bool vis[maxn];

void chkmax(i64& x, i64 y) { if (y > x) x = y; return ; }
void chkmin(i64& x, i64 y) { if (y < x) x = y; return ; }

struct Fenwick {
	i64 c[maxn];
	int stk[MAXN], tp;
	Fenwick() { memset(c, 0, sizeof(c)); }
	void clr() { for (int i = 1; i <= tp; ++i) for (int x = stk[i]; x; x -= x & -x) c[x] = 0; return void(tp = 0); }
	void add(int x, i64 y) {
		for (stk[++tp] = x; x; x -= x & -x)
			chkmin(c[x] += y, inf);
		return ;
	}
	i64 query(int x) {
		i64 ans = 0;
		for (; x <= n; x += x & -x)
			chkmin(ans += c[x], inf);
		return ans;
	}
} tr;

int main() {
	scanf("%d %lld", &n, &k); g[cnt = 0] = 0;
	for (int i = 1; i <= n; ++i) {
		scanf("%d", &a[i]);
		if (a[i] > g[cnt]) {
			g[++cnt] = a[i];
			G[h[i] = cnt].pb(i);
		} else {
			int x = std::upper_bound(g + 1, g + 1 + cnt, a[i]) - g;
			g[x] = a[i]; G[h[i] = x].pb(i);
		}
	}
	printf("%d\n", n - cnt);
	for (int i = cnt; i >= 1; --i) {
		std::sort(G[i].begin(), G[i].end(), [&](const int& lhs, const int& rhs) {
			return a[lhs] > a[rhs];
		});
		if (i == cnt) {
			for (auto& v : G[i])
				f[v] = 1;
			continue ;
		}
		tr.clr();
		int y = 0;
		for (int x = 0; x < G[i].size(); ++x) {
			for (; y < G[i + 1].size() && a[G[i][x]] < a[G[i + 1][y]]; ++y) tr.add(G[i + 1][y], f[G[i + 1][y]]);
			f[G[i][x]] = tr.query(G[i][x]);
		}
	}
	int now = 0;
	for (int i = 1; i <= cnt; ++i) {
		for (auto& v : G[i]) {
			if (v < now) continue ;
			if (k > f[v]) { 
				k -= f[v];
			} else {
				vis[a[v]] = true;
				now = v; break ;
			}
		}
	}
	for (int i = 1; i <= n; ++i)
		if (!vis[i]) printf("%d\n", i);
	return 0;
}
```
