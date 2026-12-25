**注意此题中的速度单位为 $\operatorname{s / km}$。**

首先可以模拟题意 $O(nm \log n)$ 预处理出不考虑备用车的 $t_{i, j}$。

注意到我们事实上不关心一辆车被备用车拖住——因为此时这辆车不会在拖慢影响备用车。于是我们只关心速度小于 $x \operatorname{s / km}$ 但发车时间 $< y$ 的车。

考虑一个暴力：

- 设到达车站 $i$ 时备用车用时为 $j$。
- 所有可能可以在车站 $i + 1$ 拖慢备用车的车满足此时其速度小于 $x \operatorname{s / km}$ 但时间 $< j$ 的车。
- 设这些满足条件的车有 $cnt$ 个，若它会被其中某辆车拖住，则 $j + x(s_{i + 1} - s_i) \geq t'_{i + 1, cnt}$，其中 $t'_{i, j}$ 表示到达车站 $i$ 时满足条件的车 $p$ 中 $t_{i, p}$ 的第 $j$ 小值。
- 于是我们递归下去即可。时间复杂度为 $O(nm \log n + qm)$。

考虑来优化这个过程。

注意到“备用车最早在车站 $i'$ 被拖慢”中的 $i'$ 是可以二分的，则我们对其二分找出第一个 $i'$，则至多递归一次后当前的 $j$ 就变成了某个 $t_{i, p}$。

记忆化搜索即可。时间复杂度为 $O(nm \log n + q(\log n + \log m))$。

代码：
```cpp
#include <algorithm>
#include <vector>
#include "overtaking.h"

using namespace std;

typedef long long ll;

using namespace std;

int m, x, cur;
int w[1007], s[1007], p[1007][1007], cnt[1007];
ll t[1007][1007], max_val[1007][1007], e[1007][1007], save[1007][1007];
bool vis[1007][1007];

bool cmp(const int a, const int b){
	return t[cur][a] < t[cur][b];
}

inline void sort(int n, int k, int x){
	cur = k;
	for (register int i = 1; i <= n; i++){
		p[k][i] = i;
	}
	sort(p[k] + 1, p[k] + n + 1, cmp);
	for (register int i = 1; i <= n; i++){
		if (w[p[k][i]] > x) max_val[k][++cnt[k]] = t[k][p[k][i]];
	}
}

void init(int L, int N, vector<ll> T, vector<int> W, int X, int M, vector<int> S){
	int n = N;
	m = M;
	x = X;
	for (register int i = 1; i <= n; i++){
		w[i] = W[i - 1];
	}
	for (register int i = 1; i <= m; i++){
		s[i] = S[i - 1];
	}
	for (register int i = 1; i <= n; i++){
		t[1][i] = T[i - 1];
	}
	for (register int i = 2; i <= m; i++){
		int delta = s[i] - s[i - 1];
		ll pre = 0;
		sort(n, i - 1, x);
		for (register int j = 1; j <= n; j++){
			e[i][j] = t[i - 1][j] + (ll)delta * w[j];
		}
		for (register int j = 1; j <= n; ){
			int pos = j;
			while (pos < n && t[i - 1][p[i - 1][j]] == t[i - 1][p[i - 1][pos + 1]]) pos++;
			for (register int k = j; k <= pos; k++){
				t[i][p[i - 1][k]] = max(e[i][p[i - 1][k]], pre);
			}
			for (register int k = j; k <= pos; k++){
				pre = max(pre, e[i][p[i - 1][k]]);
			}
			j = pos + 1;
		}
	}
	sort(n, m, x);
}

inline ll query(int a, ll b){
	if (a == m) return b;
	int smaller = lower_bound(max_val[a] + 1, max_val[a] + cnt[a] + 1, b) - max_val[a];
	if (max_val[a][smaller] == b && vis[a][smaller]) return save[a][smaller];
	int l = a + 1, r = m, pos = -1;
	ll ans;
	while (l <= r){
		int mid = (l + r) >> 1;
		if (max_val[mid][smaller - 1] >= b + (ll)x * (s[mid] - s[a])){
			r = mid - 1;
			pos = mid;
		} else {
			l = mid + 1;
		}
	}
	if (pos == -1){
		ans = b + (ll)x * (s[m] - s[a]);
	} else {
		ans = query(pos, max_val[pos][smaller - 1]);
	}
	if (max_val[a][smaller] == b){
		vis[a][smaller] = true;
		save[a][smaller] = ans;
	}
	return ans;
}

ll arrival_time(ll Y){
	return query(1, Y);
}
```
