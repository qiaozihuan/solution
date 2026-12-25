考虑 $\mathrm{DP}$，题目给出了很强的转移限制，设第 $i$ 个成就的总疲劳度为 $sumw_i$，$S_i$ 为第 $i$ 个成就包含的关卡集合，则 $i$ 能转移到 $j$ 当且仅当：


- $i < j$
- $sumw_i+w \ge sumw_j$
- $S_i \subseteq S_j$


前两个条件显然是一个偏序，启发我们使用 $\mathrm{CDQ}$ 分治辅助转移。


至于最后一个限制，由于 $n \le 18$，我们可以立即想到使用一个辅助数组 $tmp$，将当前左半边能选的点直接把贡献扔到 $tmp_{S_i}$ 里面，然后查询的时候枚举当前 $S$ 的所有子集。这样是 $O(2^n m \log^2 m)$ 的，并不能通过。


考虑优化，我们发现前面的 $2^n$ 似乎比后面的 $m \log^2 m$ 更好优化。我们想到使用折半搜索的思路，如果不只是在查询的时候枚举子集，而是在加入贡献的时候也枚举超集，是不是会快！


我们给出如下策略：添加贡献时，枚举当前 $S$ **高** $9$ 位的超集，将当前贡献加到所有这些位置上；而查询时只枚举**低** $9$ 位的子集，将所有贡献转移到当前位置。


这样类似折半地，我们将复杂度降到了 $O(2^{\frac{n}{2}} m \log^2 m)$，交一发直接过了。


::::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
int n, m, w;
const int N = 1e5 + 10, M = (1ll << 18) + 10, inf = 1e18;
int f[N];
int b[25];
int v[N];
int msk[N], tir[N];
struct node {
	int id, sumw, msk;
	bool operator < (const node &W) const {
		return sumw > W.sumw;
	}
} a[N];
int tmp[M];
void cdq(int l, int r) {
	if(l >= r) return ;
	int mid = l + r >> 1;
	cdq(l, mid);
	sort(a + l, a + mid + 1);
	sort(a + mid + 1, a + r + 1);
	int pos = l - 1;
	for (int i = mid + 1; i <= r; i ++) {
		while (pos + 1 <= mid && a[pos + 1].sumw + w >= a[i].sumw) {
			pos ++;
			int hi9 = (a[pos].msk >> 9), lo9 = a[pos].msk - (hi9 << 9);
			for (int j = hi9; j < (1ll << max(0ll, n - 9)); j = ((j + 1) | hi9)) {
				int to = (j << 9) + lo9;
				tmp[to] = max(tmp[to], f[a[pos].id]);
			}
		}
		int hi9 = (a[i].msk >> 9), lo9 = a[i].msk - (hi9 << 9);
		hi9 <<= 9;
		for (int j = lo9; ; j = ((j - 1) & lo9)) {
			int to = hi9 + j;
			f[a[i].id] = max(f[a[i].id], tmp[to] + v[a[i].id]);
			if(!j) break ; //注意这里的条件，因为 j = 0 时也可以转移，所以要转移完再 break.
		}
	}
	for (int i = l; i <= pos; i ++) {
		int hi9 = (a[i].msk >> 9), lo9 = a[i].msk - (hi9 << 9);
		for (int j = hi9; j < (1ll << (max(0ll, n - 9))); j = ((j + 1) | hi9)) {
			int to = (j << 9) + lo9;
			tmp[to] = 0;
		}
	}
	for (int i = mid + 1; i <= r; i ++) {
		a[i] = {i, tir[i], msk[i]};
	}
	cdq(mid + 1, r);
}
   int ans = 0;
signed main(void) {
    ios :: sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m >> w;
    for (int i = 1; i <= n; i ++) cin >> b[i];
    for (int i = 1; i <= m; i ++) {
    	cin >> v[i];
    	f[i] = v[i];
    	int sum;
    	cin >> sum;
    	for (int j = 1; j <= sum; j ++) {
    		int x;
    		cin >> x;
    		tir[i] += b[x];
    		msk[i] += (1ll << (x - 1));
    	}
    	a[i] = {i, tir[i], msk[i]};
    }
    cdq(1, m);
    for (int i = 1; i <= m; i ++) ans = max(ans, f[i]);
    cout << ans << endl;
    return 0;
}
```
::::
