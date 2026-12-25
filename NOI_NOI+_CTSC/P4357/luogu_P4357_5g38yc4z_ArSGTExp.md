有一个事实：对于 $k$ 远点对，我们每次跑一个最远点对，找出一对 $(a, b)$ 然后删掉这两个点，做 $2k$ 次，最后删掉的点的集合 $S$ 中一定包含 $k$ 远点对的一个端点。

证明：剩下点的最远距离至少比 $k$ 个距离小（$k$ 对被删除最远点对），所以不可能有以剩下点为两个端点的最远点对。

那么我们直接找出这 $2k$ 个点然后处理出 $O(nk)$ 个点对距离选出第 $k$ 大的即可。（由于上述证明，也可以得到这些距离中第 $k$ 大的就是总计第 $k$ 大的）

$nk$ 可以达到 $10^7$，可以只维护前 $k$ 个元素，不在前 $k$ 个的忽略，即可达到 $O(nk)$。

```cpp
#include <iostream>
#include <cstring>
#include <algorithm>
#include <iomanip>
#include <cmath>
#define int long long
#define double long double
using namespace std;
int n, N, k;
struct P {
	int x, y;
	int id;
}p[500010], pp[500010];
int cc(P a, P b) { return a.x * b.y - a.y * b.x; }
bool cmp(P a, P b) {
	if(a.x != b.x) return a.x < b.x;
	return a.y < b.y;
}
P mvec(P a, P b) { return {b.x - a.x, b.y - a.y, 0}; }
int dis(int px, int py) { return (p[px].x - p[py].x) * (p[px].x - p[py].x) + (p[px].y - p[py].y) * (p[px].y - p[py].y); }
int dist(int px, int py) { return (pp[px].x - pp[py].x) * (pp[px].x - pp[py].x) + (pp[px].y - pp[py].y) * (pp[px].y - pp[py].y); }
int stk[500010];
bool vis[500010];
P rot(int n) {
	sort(p + 1, p + n + 1, cmp);
	int h = 0;
	stk[++h] = 1;
	for(int i = 2; i <= n; i++) { // 下
		while(h > 1 && cc(mvec(p[stk[h - 1]], p[stk[h]]), mvec(p[stk[h]], p[i])) <= 0) vis[stk[h]] = 0, h--;
		vis[i] = 1;
		stk[++h] = i;
	}
	int sl = h;
	for(int i = n - 1; i >= 1; i--) {
		if(vis[i]) continue;
		while(h > sl && cc(mvec(p[stk[h - 1]], p[stk[h]]), mvec(p[stk[h]], p[i])) <= 0) vis[stk[h]] = 0, h--;
		vis[i] = 1;
		stk[++h] = i; // 多用一号点 check 一次来 pop 掉一些应该被 1 号点 pop 掉的点
	}
	h--;
	// rotating calipers
	if(h == 2) {
		int t1 = p[stk[1]].id, t2 = p[stk[2]].id;
        for(int i = 1; i <= N; i++) stk[i] = vis[i] = p[i].x = p[i].y = p[i].id = 0;
		return {t1, t2, 0};
	}
	int px = 3;
	int mx = dis(stk[1], stk[2]);
	int mxp1 = stk[1], mxp2 = stk[2];
	for(int i = 1; i <= h; i++) {
		while(abs(cc(mvec(p[stk[i]], p[stk[i % h + 1]]), mvec(p[stk[i % h + 1]], p[stk[px]]))) <= abs(cc(mvec(p[stk[i]], p[stk[i % h + 1]]), mvec(p[stk[i % h + 1]], p[stk[px % h + 1]]))))
			px = px % h + 1;
		mx = max(mx, max(dis(stk[i], stk[px]), dis(stk[i % h + 1], stk[px])));
		if(mx == dis(stk[i], stk[px])) mxp1 = stk[i], mxp2 = stk[px];
		else if(mx == dis(stk[i % h + 1], stk[px])) mxp1 = stk[i % h + 1], mxp2 = stk[px];
	}
	int t1 = p[mxp1].id, t2 = p[mxp2].id;
    for(int i = 1; i <= N; i++) stk[i] = vis[i] = p[i].x = p[i].y = p[i].id = 0;
    return {t1, t2, 0};
}
bool used[100010];
int ans[110];
void ins(int d) {
	if(d < ans[k]) return;
	for(int i = k; i >= 1; i--) {
		if(d < ans[i]) {
			for(int j = k + 1; j > i + 1; j--) ans[j] = ans[j - 1];
			ans[i + 1] = d;
			return; 
		}
	}
	for(int i = k + 1; i >= 1; i--) ans[i] = ans[i - 1];
	ans[1] = d;
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
	cin >> n >> k;
	N = n;
	for(int i = 1; i <= n; i++) cin >> pp[i].x >> pp[i].y, pp[i].id = i;
	int K = k;
	while(K-- && 2 * (k - K) < N - 1) {
		int cur = 0;
		for(int i = 1; i <= n; i++) {
			if(used[i]) continue;
			p[++cur].x = pp[i].x, p[cur].y = pp[i].y;
			p[cur].id = i;
		}
		P res = rot(cur);
		for(int i = 1; i <= n; i++) if(!used[i]) ins(dist(res.x, i))/*, cerr << res.x << ' ' << i << '\n'*/;
		used[(int)res.x] = 1;
		for(int i = 1; i <= n; i++) if(!used[i]) ins(dist(res.y, i))/*, cerr << res.y << ' ' << i << '\n'*/;
		used[(int)res.y] = 1;
	}
	cout << ans[k];
	return 0;
}
```
