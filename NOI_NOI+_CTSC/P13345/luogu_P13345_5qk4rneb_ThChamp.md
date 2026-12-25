模拟赛考了这题，赛时只想到 $k=1$，赛后想了一段时间想出来了。

是个比较套路的观察模型然后分析复杂度的 $dp$。

## 转化

先转化题意，取值范围是一个区间，考虑合法情况。不妨设 $i<j,[l_i, r_i],[l_j, r_j]$，分数为 $s_i, s_j$。那么两者若有 $>1$ 个交点，非法。若 $s_i< s_j$，那么不能有交点，否则两者取同分会导致 $i$ 排在前面。若 $s_i\ge s_j$，那么可以有一个交点，并且能且仅能在端点处（不能被包含），因为取到这里仍会让 $i$ 在前。

# $n=2$
考虑 $n = 2$。

值域 $km$ 很小，在值域上考虑所有人。

对每个人点亮一点分数去缩区间不好想，在点亮所有分数的情况下是一个点，所以考虑熄灭一些分数增长这个点为区间。

熄灭一个 $a$，那么这个区间会往左边 $a$，右边 $k-a$。

不妨设 $s_1<s_2$，此时 $1$ 只需要考虑向右走的限制，$2$ 只需要满足向左走的限制。分别按照 $a$ 降序和升序排序，可以处理出熄灭 $i$ 个分数时能到达的最近处，满足 $l < r$ 即可，枚举一下，然后枚举一下其中一个不点亮的方案。

对于 $s_1>s_2$，交换两者，然后满足 $l\le r$。

对于 $s_1 = s_2$， $2$ 只能向左延申，$1$ 只能向右延申，尽可能远即可。

## $k=1$
考虑 $k=1$。

此时一个点有两种操作，$0$ 向右 $1$，$1$ 向左 $1$。

对于一个分数有多个人，参考 $n=2$，只取这个位置的最大编号和最小编号，最大贡献向左，最小贡献向右，比较编号时也比较最大最小。

那么变成贪心的衍生问题，对于相邻的点，比较 $i$ 考虑是否能相交即可。

## 正解
考虑正解。

首先有个朴素的想法，就是 $\sum \Delta s = km$ 所以一些和 $km$ 相关复杂度的状态是能被全局卡进 $km$ 里而不用 $\times n$ 的。

考虑从一边开始做，逐步地推进边界，那么对一个点它要做的就是不超过这个边界时，确定一个新边界然后取最多的点。

观察到对一个人若取了 $t$ 个，有 $r_i = l_i+kt$。考虑处理一个背包 $f_{i, j, k}$ 表示人 $i$ 是否能做到用 $j$ 个，下界是 $k$。求一次是 $km^3$，然后总体求是 $\sum km^2\times \Delta s=km^3$。

考虑总体贡献从后往前算，总体算一个 $g_i$ 表示下界到 $i$ 的最大取值。那么若算完了人 $p$，考虑继续算 $p-1$，那么枚举这个人的所有 $j,k$ 做 $[p-1, p]$ 的 $g$ 到 $[p-2, p-1]$ 的转移。对于不同编号关系，需要比较两个点之间最大编号和最小编号，记录一下即可。每个人转移完之后把 $[p-1, p]$ 这部分的 $g$ 做一个后缀取 $\max$。

总体可以做到 $O(km^3)$。

考虑 `bitset` 优化这个背包，那么做到 $O(n\log n + nm+km + \frac{km^3}{w})$，非常好。

事实上，如果没有观察到 $r_i = l_i+kt$，也是可做的，把背包改成下界 $j$，取 $k$ 个的最小上界即可，不过不能 `bitset` 优化。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long LL;
#define DEBUG(x, y) (cerr << #x << ": " << (x) <<(y))

constexpr int MAXN = 2e4+10, MAXM = 2e2+10, MAXK = 1e2+10, MAXV = 1e4+10;
int n, m, K;
int a[MAXN][MAXM];
bitset<MAXM> f[MAXV]; // 每个人的背包
int g[MAXV]; // 全局的背包
vector<int> obj[MAXV];
int objmx[MAXV], objmn[MAXV];
int V[MAXN], vl;

int main() {
	ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
	cin >> n >> m >> K;
	for (int i = 1; i<=n; i++) {
		for (int j = 1; j<=m; j++) {
			cin >> a[i][j];
			a[i][0] += a[i][j];
		}
		V[++vl] = a[i][0];
	}
	sort(V+1, V+1+vl);
	vl = unique(V+1, V+1+vl)-(V+1);
	for (int i = 1; i<=n; i++) {
		int t = lower_bound(V+1, V+1+vl, a[i][0])-V;
		obj[t].push_back(i);
//		DEBUG(i, ' '); DEBUG(a[i][0], ' '); DEBUG(t, endl);
	}
	for (int i = 1; i<=vl; i++) { // 预处理出物品 
		int mx = obj[i][0], mn = obj[i][0];
		for (int p : obj[i])
			mx = max(mx, p),
			mn = min(mn, p);
		obj[i].clear();
		if (mx == mn) {
			for (int j = 1; j<=m; j++)
				obj[i].push_back(a[mx][j]);
		} else {
			for (int j = 1; j<=m; j++) {
				if (a[mx][j] == K) 
					obj[i].push_back(K);
				if (a[mn][j] == 0)
					obj[i].push_back(0);
			}
		}
		objmx[i] = mx;
		objmn[i] = mn;
	}
//	cerr << "can?" << endl;
	V[0] = -1;
	V[vl+1] = K*m+1;
	objmx[vl+1] = 0;
	objmn[0] = n+1;
	for (int i = vl; i>=1; i--) {
		int l = V[i-1]+1, r = V[i], cnt = obj[i].size();
		if (objmn[i-1] > objmx[i]) l--;
		for (int j = l; j<=r; j++)
			f[j] = 0;
		f[r][0] = 1;
		for (int p : obj[i])
			for (int j = l; j<=r-p; j++)
				f[j] |= f[j+p]<<1;
//				for (int k = cnt; k>=1; k--)
//						f[j][k] |= f[j+p][k-1];
		int flg = objmn[i] > objmx[i+1]; // 允许重合 
		for (int j = l; j<=r; j++) {
			for (int k = 0; k<=cnt; k++) {
				int r = j + k * K;
				if (f[j][k]) {
//					DEBUG(i, ' '); DEBUG(objmn[i], ' '); DEBUG(objmx[i+1], ' '); DEBUG(j, ' '); DEBUG(k, ' '); DEBUG(flg, ' '); DEBUG(r, endl);
					if (r+1 <= V[i+1])
						g[j] = max(g[j], g[r+1]+k);
					if (r <= V[i+1] && flg)
						g[j] = max(g[j], g[r]+k); // 允许重合的！ 
				}
			}
		}
		
		for (int j = r; j>=l; j--)
			g[j] = max(g[j], g[j+1]);
	}
	cout << n*m-g[0];
	return 0;
}

```
