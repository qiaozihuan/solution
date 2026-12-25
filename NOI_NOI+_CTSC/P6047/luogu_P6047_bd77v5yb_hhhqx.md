这题怎么还能交题解？无耻求赞 QwQ


---



对于 $u_1 \ge u_2$ 且 $v_2 \ge v_1$ 则把 $1$ 删除。

剩余的所有弦，满足 $u$ 越大 $v$ 越大。

把弦按照 $u$ 从小到大。$f_i$ 表示把前 $i$ 个剪短的最小代价。有 $f_i = \min(f_j + (\min\limits_{x=v_i+1}^{n}{b_x}) \times (\min\limits_{x=1}^{u_{j+1} - 1}{a_x}))$。

考虑斜率优化，对标 $b = y - k \times x$。这里把 $(-\min\limits_{x=1}^{u_{j+1} - 1}{a_x},f_j)$ 看作 $(x,y)$，那么 $k=\min\limits_{x=v_i+1}^{n}{b_x},b=f_i$。

显然 $k$ 递增，$y$ 递增，$x$ 递增。直接做就行了。

注意：求两点斜率时，需要特判 $x_1=x_2$。

```cpp
#include <bits/stdc++.h>

using namespace std;
using LL = long long;
using PLL = pair<LL, LL>;

const int MAXN = 3e5 + 3;
const int inf = 1e9;

int n, m, v[MAXN];
int a[MAXN], b[MAXN];
int dq[MAXN], h = 1, t = 0;
PLL vis[MAXN];

double Slope(int i, int j){
  if(vis[j].first == vis[i].first) return 1e18; 
	return double(vis[j].second - vis[i].second) / double(vis[j].first - vis[i].first);
}

int main(){
	ios::sync_with_stdio(0), cin.tie(0);
	//freopen("P6047_10.in", "r", stdin);
	cin >> n >> m;
	for(int i = 1; i <= n; i++) cin >> a[i];
	for(int i = 1; i <= n; i++) cin >> b[i];
	a[0] = inf;
	for(int i = 1; i <= n; i++) a[i] = min(a[i - 1], a[i]);
	b[n + 1] = inf;
	for(int i = n; i >= 1; i--) b[i] = min(b[i + 1], b[i]);
	
	for(int i = 1; i <= n; i++) v[i] = 0;
	for(int i = 1, U, V; i <= m; i++){
		cin >> U >> V, v[U] = max(v[U], V);
	}
	for(int i = 1, mx = 0; i <= n; i++){
		if(mx >= v[i]) v[i] = 0;
		mx = max(mx, v[i]);
	}
	for(int i = n, la = 0; i >= 0; i--){
		if(v[i] == 0 && i > 0) continue;
		vis[i].first = - la, la = a[i - 1];
	}
	
	LL ans = 0;
	vis[0].second = 0;
	dq[++t] = 0;
  for(int i = 1; i <= n; i++){
		if(v[i] == 0) continue;
		LL k = b[v[i] + 1], f = 0;
		while(h < t && Slope(dq[h], dq[h + 1]) <= k) h++;
		ans = f = vis[dq[h]].second - k * vis[dq[h]].first;
		vis[i].second = f;
		while(h < t && Slope(dq[t], i) <= Slope(dq[t - 1], dq[t])) t--;
		dq[++t] = i;
	}
	cout << ans;
	return 0;
}
/*
6 6
9 1 3 9 3 9 
9 9 8 1 5 3 
6 5
5 3
4 2
2 3
3 3
4 5


12
*/
```
