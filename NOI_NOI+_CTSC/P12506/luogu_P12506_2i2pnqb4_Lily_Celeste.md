# 题意
有 $n$ 个点，你可以从 $i$ 跳到 $j$，当且仅当这两个点的欧几里得距离不超过 $r$，每移动一次就会把状态反转，问一个位置能不能通过若干次跳动回到该节点并且状态和原来不同。$n\le 10^5,r\le 10^9$。
# 思路
考虑将其分成多个块，每个块的边长为 $\frac{r}{2}$，每个块都是正方形，那么对于任何一个块，内部的节点都可以互相可达，对于一个块，只有一个包含他的 $5\times 5$ 的方格内的点可以到达他内部的节点，所以我们将块分为两种，如果一个块内部点超过了 $3$ 个，就是一个大块，反之是小块，对于小块，我们对于所有可以连到的节点都连边，对于大块，我们就不连边，因为内部一定存在一个满足条件的路径所以直接将内部的结点的扩展域并查集连到一起，那么就可以做到线性的做法了。
# 代码
```cpp
#include <algorithm>
#include <iostream>
#include <cstring>
#include <climits>
#include <stdio.h>
#include <vector>
#include <cmath>
#include <map>
#define ll long long
#define endl '\n'
#define fi first
#define se second
#define pb push_back
#define P pair <ll, ll>

using namespace std;
const int N = 1e5 + 9;
ll n, r, fa[N << 1], siz[N << 1], ans[N];
struct node{ll id, x, y;} a[N];
map <P, vector<node> > mp;

inline ll pf(ll x) {return x * x;}
inline ll dist(P x, P y) {return pf(x.fi - y.fi) + pf(x.se - y.se);}
inline int Find(int x) {return (fa[x] == x ? x : fa[x] = Find(fa[x]));}
inline void merge(int x, int y) {
	x = Find(x); y = Find(y);
	if (x == y) return void();
	if (siz[x] > siz[y]) swap(x, y);
	fa[x] = y; siz[y] += siz[x];
}

int main() {
	
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	
	cin >> n >> r;
	ll k = r / 2;
	for (int i = 1; i <= n; i ++) {
		int x, y;
		cin >> x >> y;
		mp[{x / k, y / k}].pb({i, x, y});
	}
	for (int i = 1; i <= (n << 1); i ++)
		siz[i] = 1, fa[i] = i;
	
	for (auto nowmp: mp) {
		P now = nowmp.fi;
		if (nowmp.se.size() >= 3) {
			for (auto i: nowmp.se)
				merge(i.id, i.id + n);
		}else {
			for (int i = max(0ll, now.fi - 2); i <= now.fi + 2; i ++)
				for (int j = max(0ll, now.se - 2); j <= now.se + 2; j ++)
					if (mp.count({i, j})) {
						for (auto x: mp[{i, j}])
							for (auto y: nowmp.se) {
								ll tmp = dist({x.x, x.y}, {y.x, y.y});
								if (tmp > r * r || tmp == 0)
									continue;
//								cout << "merge " << x.id << ' ' << y.id << endl;
								merge(x.id, y.id + n);
								merge(x.id + n, y.id);
							}
					}
		}
	}
	for (auto nowmp: mp) {
		for (auto i: nowmp.se)
			if (Find(i.id) == Find(i.id + n))
				ans[i.id] = 1;
	}
	for (int i = 1; i <= n; i ++)
		cout << ans[i];
	
	return 0;
}
```
