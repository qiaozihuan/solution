# [P14146 朝花](https://www.luogu.com.cn/problem/P14146) 题解

# 思路
~~很显然，本题是一题构造题~~

首先，如果存在两条边 $(u, v)$ 和 $(u, w)$，则可以选择 $x = 3$，并选择点集 $(u, v, w)$ 这样可以减少至少一条边，这部分代价不超过 $9 \times m$。

之后就只剩下若干没有公共点的边了，考虑其中两条边 $(a, b)$ 和 $(c, d)$，依次执行 $(a, b, c)$， $(a, b, d)$， $(a, b, c, d)$ 即可把这两条边都删掉，这样做代价是 $34$。这样的操作不会超过 $\displaystyle \frac{n}{4}$ 次，因此这部分代价不超过 $8.5 \times n$。

部分情况下它还会剩下一条边，不妨设它为 $(u, v)$。
注意到题目的数据范围是 $6 \le n$，于是设除了 $u$，$v$ 两个点以外，还有 $a$，$b$，$c$，$d$ 四个点，我们按 $(u, v, a, b, c, d)$，$(a, b, c, d)$，$(u, v, a)$，$(u, v, b)$，$(u, v, c)$，$(u, v, d)$ 的顺序操作，即可删除这一条边，这部分代价是 $88$。

由此可得，总代价不会超过 $8.5 \times n + 9 \times m + 88$，符合题意。

当然，构造方法不唯一，有兴趣的读者可自行尝试。

# 代码
本人写的有些繁琐，请读者见谅。
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N = 1e5 + 5, M = 1e6 + 5;
set <ll> e[N];
queue <ll> q;
vector <ll> ans[M];
vector <ll> tmp;
ll a[10];
ll cnt = 0;
bool vis[N];
int main() {
    memset(vis, true, sizeof(vis));
	ll n, m;
	cin >> n >> m;
	for(ll i = 1; i <= m; i++) {
		ll x, y;
		cin >> x >> y;
		e[x].insert(y);
		e[y].insert(x);
	}
	for(ll i = 1; i <= n; i++) {
		if(e[i].size() >= 2) q.push(i);
	}
	while(!q.empty()) {
		ll u = q.front();
		q.pop();
		if(e[u].size() < 2) continue;
		ll v = *e[u].begin(), w = *next(e[u].begin());
		ans[++cnt].push_back(u), ans[cnt].push_back(v), ans[cnt].push_back(w);
		if(e[u].count(v)) {
			e[u].erase(v);
			e[v].erase(u);
		}
		else {
			e[u].insert(v);
			e[v].insert(u);
		}
		if(e[u].count(w)) {
			e[u].erase(w);
			e[w].erase(u);
		}
		else {
			e[u].insert(w);
			e[w].insert(u);
		}
		if(e[w].count(v)) {
			e[w].erase(v);
			e[v].erase(w);
		}
		else {
			e[w].insert(v);
			e[v].insert(w);
		}
		if(e[u].size() >= 2) q.push(u);
		if(e[v].size() >= 2) q.push(v);
		if(e[w].size() >= 2) q.push(w);
	}
	for(ll i = 1; i <= n; i++) {
		if(e[i].size() && vis[i]) {
            tmp.push_back(i);
            vis[i] = false;
            vis[*e[i].begin()] = false;
        }
	}
	for(ll i = 0; i + 1 < tmp.size(); i += 2) {
		ll ua = tmp[i], va = *e[tmp[i]].begin();
		ll ub = tmp[i + 1], vb = *e[tmp[i + 1]].begin();
		ans[++cnt].push_back(ua), ans[cnt].push_back(va), ans[cnt].push_back(ub);
		ans[++cnt].push_back(ua), ans[cnt].push_back(va), ans[cnt].push_back(vb);
		ans[++cnt].push_back(ua), ans[cnt].push_back(va), ans[cnt].push_back(ub), ans[cnt].push_back(vb);
	}
	if(tmp.size() % 2 == 1) {
		ll u = tmp[tmp.size() - 1], v = *e[tmp[tmp.size() - 1]].begin();
		ll len = 0;
		for(ll i = 1; i <= n; i++) {
			if(i != u && i != v) {
				a[++len] = i;
				if(len == 4) break;
			}
		}
		ans[++cnt].push_back(u), ans[cnt].push_back(v);
		ans[cnt].push_back(a[1]), ans[cnt].push_back(a[2]);
		ans[cnt].push_back(a[3]), ans[cnt].push_back(a[4]);
		ans[++cnt].push_back(a[1]), ans[cnt].push_back(a[2]);
		ans[cnt].push_back(a[3]), ans[cnt].push_back(a[4]);
		ans[++cnt].push_back(u), ans[cnt].push_back(v), ans[cnt].push_back(a[1]);
		ans[++cnt].push_back(u), ans[cnt].push_back(v), ans[cnt].push_back(a[2]);
		ans[++cnt].push_back(u), ans[cnt].push_back(v), ans[cnt].push_back(a[3]);
		ans[++cnt].push_back(u), ans[cnt].push_back(v), ans[cnt].push_back(a[4]);
	}
	cout << cnt << endl;
	for(ll i = 1; i <= cnt; i++) {
		cout << ans[i].size() << " ";
		for(ll j = 0; j < ans[i].size(); j++) {
			cout << ans[i][j] << " ";
		}
		cout << endl;
	}
	return 0;
}
```
代码细节很多，请大家注意。
### 后记
求管理员通过，管理员辛苦了。

如果这篇题解对你有帮助，不妨点个赞再走吧。
