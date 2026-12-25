首先我们要确定的是人的位置不变。

题目要求：质量 $\leq$ 磁力，距离 $\leq$ 吸引半径。

那么我们直接按照质量排序，可以吸走的磁铁是一个前缀（仅仅看质量）。但是距离就不一定了。于是考虑分块。

先看整体，按照质量排序。对于块内的磁铁，按照距离排序。这样来说：前 $i$ 个块的最大质量一定大于等于前 $i-1$ 个块的最大质量。即质量满足单调性，直接找到一个最靠右块 $j$，使得此块的最大质量小于等于拿的磁铁的磁力。

同时满足：

* 前 $j$ 段的所有磁石重量不大于拿的磁铁的磁力。
* 第 $j+1$ 段，有一些磁铁满足条件，暴力扫描。
* $j+1$ 段往后，没有磁石满足条件。

则前 $j$ 个块，我们都可以朴素扫描，把能吸引的磁石加入队尾，知道第一个不能被吸引的磁石（位置记为 $P$），然后，把该段的开头移动到 $P$，就保证不会重复扫描，均摊复杂度 $O(1)$。

对于第 $j+1$ 个块，我们暴力扫描此块，复杂度 $O(\sqrt n)$。

套一个 bfs 即可完成此过程。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)
#define int long long
const int N = 3e5 + 5, sq = 500 + 5;

int n, hd, tl, lx[N], rx[N], tot, vis[N], del[N], res, maxn[N];

struct edge {
	int x, y, m, p, r;	
}ed[N];

edge q[N];

int dis(int x, int y) {
	return (x - q[0].x) * (x - q[0].x) + (y - q[0].y) * (y - q[0].y);
}

signed main() {
	cin >> q[0].x >> q[0].y >> q[0].p >> q[0].r >> n;
	_for(i, 1, n) cin >> ed[i].x >> ed[i].y >> ed[i].m >> ed[i].p >> ed[i].r;
	sort(ed + 1, ed + n + 1, [](edge x, edge y) { return x.m < y.m; });
	_for(i, 1, n / sq) lx[i] = (i - 1) * sq + 1, rx[i] = i * sq, tot++;
	if (n % sq) tot++, lx[tot] = rx[tot - 1] + 1, rx[tot] = n;
	_for(i, 1, tot) _for(j, lx[i], rx[i]) maxn[i] = max(maxn[i], ed[j].m);
	_for(i, 1, tot) sort(ed + lx[i], ed + rx[i] + 1, [](edge x, edge y) {return dis(x.x, x.y) < dis(y.x, y.y);});
	while (hd <= tl) {
		auto u = q[hd]; hd++;
		int id = 0;
		_for(i, 1, tot) if (maxn[i] <= u.p) id = i;
		_for(i, 1, id) {
			int cnt = 0;
			_for(j, lx[i] + del[i], rx[i]) {
				if (dis(ed[j].x, ed[j].y) <= u.r * u.r) {
					if (!vis[j]) {
						vis[j] = 1;
						q[++tl] = ed[j];
						cnt++; res++;
					}
				}
				else break;
			}
			del[i] += cnt;
		}
		if (id + 1 <= tot) {
			_for(j, lx[id + 1], rx[id + 1]) {
				if (!vis[j] && dis(ed[j].x, ed[j].y) <= u.r * u.r && ed[j].m <= u.p) {
					vis[j] = 1;
					q[++tl] = ed[j]; res++;
				}
			}
		}
	}
	cout << res << endl;
}
```
