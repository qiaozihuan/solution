一道大模拟，打了两个小时。。。

这道题是模拟赛的题，但是模拟赛上那道题还需要输出如何消得最多的方案。相当于是这题得小加强版吧。这里就先按照模拟赛上的讲，因为除了输出方案，其他的地方都是一样的，洛谷上也过了。


### 主要思路

我们可以一步一步的解决这道题。

首先考虑第一部分：这个人能够消掉多少棋子。

者部分就直接用 `set` 维护行和列的信息，小分讨一下，判下边界，过于简单，不细讲了。

具体代码如下（有些臭长，这里为了方便，用 `pair` 表示坐标）：

```cpp
  cin >> R >> C;
  cin >> n;
  For(i, 1, n) cin >> a[i] >> b[i] >> c[i] >> d[i];
  For(i, 1, n) {
      st[a[i]].insert(mp(b[i], i));
      st1[b[i]].insert(mp(a[i], i));
      st[c[i]].insert(mp(d[i], i));
      st1[d[i]].insert(mp(c[i], i));
      hv.insert(mp(a[i], b[i]));
      hv.insert(mp(c[i], d[i]));
  }
  cin >> m;
  For(i, 1, m) cin >> x[i] >> y[i] >> op1[i] >> op2[i];
  int cnt = 0;
  For(i, 1, m) {
      if (op1[i] == op2[i]) continue;
      if (hv.find(mp(x[i], y[i])) != hv.end()) continue;
      set<pair<int, int> >::iterator it, it1;
      if (op1[i] == 'U') {
          it = st1[y[i]].lower_bound(mp(x[i], 0));
          if (it == st1[y[i]].begin()) continue;
          it--;
      }
      if (op1[i] == 'D') {
          it = st1[y[i]].upper_bound(mp(x[i], 0));
          if (it == st1[y[i]].end()) continue; 
      }
      if (op1[i] == 'L') {
          it = st[x[i]].lower_bound(mp(y[i], 0));
          if (it == st[x[i]].begin()) continue;
          it--;
      }
      if (op1[i] == 'R') {
          it = st[x[i]].upper_bound(mp(y[i], 0));
          if (it == st[x[i]].end()) continue;
      }
      if (op2[i] == 'U') {
          it1 = st1[y[i]].lower_bound(mp(x[i], 0));
          if (it1 == st1[y[i]].begin()) continue;
          it1--;
      }
      if (op2[i] == 'D') {
          it1 = st1[y[i]].upper_bound(mp(x[i], 0));
          if (it1 == st1[y[i]].end()) continue; 
      }
      if (op2[i] == 'L') {
          it1 = st[x[i]].lower_bound(mp(y[i], 0));
          if (it1 == st[x[i]].begin()) continue;
          it1--;
      }
      if (op2[i] == 'R') {
          it1 = st[x[i]].upper_bound(mp(y[i], 0));
          if (it1 == st[x[i]].end()) continue;
      }
      if ((*it).y == (*it1).y) {
          cnt += 2;
          auto d = *it, d1 = *it1;
          if (op1[i] == 'U' || op1[i] == 'D') {
              st1[y[i]].erase(d);
              st[d.x].erase(mp(y[i], d.y));
              hv.erase(mp(d.x, y[i]));
          }
          if (op1[i] == 'L' || op1[i] == 'R') {
              st[x[i]].erase(d);
              st1[d.x].erase(mp(x[i], d.y));
              hv.erase(mp(x[i], d.x));
          }
          if (op2[i] == 'U' || op2[i] == 'D') {
              st1[y[i]].erase(d1);
              st[d1.x].erase(mp(y[i], d1.y));
              hv.erase(mp(d1.x, y[i]));
          }
          if (op2[i] == 'L' || op2[i] == 'R') {
              st[x[i]].erase(d1);
              st1[d1.x].erase(mp(x[i], d1.y));
              hv.erase(mp(x[i], d1.x));
          }
      }
   }
   cout << cnt / 2 << ' ';
```

那么这题重点就在于如何求最多消多少棋子。

首先，暴力的想，我们每一轮都从 $1$ 到 $n$ 枚举一下 $i$，看看 $i$ 这个颜色的棋子能不能消。直到消没了，就退出。

直觉上想，这样肯定是会 $T$ 的。那么我们再优化一下。

我们先从 $1$ 到 $n$ 枚举当前颜色 $i$，如果可消，就消，并且看一看前面那些颜色 $j\left(j<i\right)$，现在又是否可消了，但这个消是一个连环过程，我们每一次都扫一遍这个时间复杂度是很高的，那么我们就考虑如何每一次看到某个颜色可以消，就尽量一次性消掉较多的棋子呢？

我们考虑这么一种情况，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/dvbzfnm9.png)

红色节点表示我们现在要消的棋子，绿色表示的两个棋子之间无棋子阻碍的可相互到达的路径。

那么很容易就能想到的是，受影响的，可能有这几个蓝点。因为红点消完后，绿点与红点都是空的，并且按照前面规定，这些蓝点一定是不能在之前消光的，那么现在就有可能了。所以我们就只需要 `dfs` 遍历并重复上述过程。

但是这样并不能一次性消完当前所有能消的，因为如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/0oeghqwt.png)

当红点消完后，我们发现紫点也可以消（因为蓝点代表的格子上不一定有棋子），但我们就只看了蓝点代表的格子，但是因为这个题是 $5$ 秒时限，所以可以卡时枚举一下，具体看代码（当然如果想看最正规的解法的话，可以说，我会尽力而为的）。

### AC Code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define x first
#define y second
#define mp(Tx, Ty) make_pair(Tx, Ty)
#define For(Ti, Ta, Tb) for(auto Ti = (Ta); Ti <= (Tb); Ti++)
#define Dec(Ti, Ta, Tb) for(auto Ti = (Ta); Ti >= (Tb); Ti--)
#define debug(...) fprintf(stderr, __VA_ARGS__)
#define range(Tx) begin(Tx),end(Tx)
const int N = 1e5 + 5;
int R, C;
int n, m;
int a[N], b[N], c[N], d[N];
int x[N], y[N];
char op1[N], op2[N];
set<pair<int, int> > st[N];
set<pair<int, int> > st1[N];
set<pair<int, int> > hv;
set<int> h[N];
set<int> l[N];
map<pair<int, int>, pair<int, int> > mp;
map<pair<int, int>, int> mp1;
vector<pair<int, pair<int, pair<char, char> > > > ans;
bool check(int x, int y, int x_1, int y_1, int x_2, int y_2) {
	set<int>::iterator it;
	bool f = 1;
	if (y_1 < y_2) {
		if (y == y_1) {
			it = h[x].lower_bound(y);
			if ((*it) != y_2) f = 0;
			it = l[y].upper_bound(x);
			it--;
			if ((*it) != x_1) f = 0;
		}
		if (x == x_1) {
			it = l[y].lower_bound(x);
			if ((*it) != x_2) f = 0;
			it = h[x].upper_bound(y);
			it--;
			if ((*it) != y_1) f = 0;
		}
	} else {
		if (x == x_1) {
			it = h[x].lower_bound(y);
			if ((*it) != y_1) f = 0;
			it = l[y].lower_bound(x);
			if ((*it) != x_2) f = 0;
		} else {
			it = h[x].upper_bound(y);
			it--;
			if ((*it) != y_2) f = 0;
			it = l[y].upper_bound(x);
			it--;
			if ((*it) != x_1) f = 0;
		}
	}
	return f;
}
void draw(int x_1, int y_1, int x_2, int y_2, int tot) {
	if (x_1 > x_2) {
		swap(x_1, x_2);
		swap(y_1, y_2);
	}
	int jx1 = x_1, jy1 = y_2, jx2 = x_2, jy2 = y_1;
	char opx1, opy1, opx2, opy2;
	if (y_2 > y_1) opx1 = 'L', opy1 = 'D', opx2 = 'U', opy2 = 'R';
	if (y_2 < y_1) opx1 = 'D', opy1 = 'R', opx2 = 'U', opy2 = 'L';
	set<int>::iterator it;
	set<pair<int, int> > G;
	if (x_1 == x_2) {
		if (abs(y_1 - y_2) == 1) return;
		it = h[x_1].lower_bound(y_2);
		auto it1 = it;
		auto it2 = it;
		it1++;
		it2--;
		bool f = 0;
		if (it1 != h[x_1].end() && (*it1) == y_1) f = 1;
		if (it != h[x_1].begin() && (*it2) == y_1) f = 1;
		if (!f) return;
		if (f) {
			hv.erase(mp(x_1, y_1));
			hv.erase(mp(x_2, y_2));
			ans.push_back(mp(x_1, mp(min(y_1, y_2) + 1, mp('L', 'R'))));
		}
		G.insert(mp(x_1 - 1, y_1));
		G.insert(mp(x_1, y_1 - 1));
		G.insert(mp(x_1 + 1, y_1));
		G.insert(mp(x_2 - 1, y_2));
		G.insert(mp(x_2, y_2 + 1));
		G.insert(mp(x_2 + 1, y_2)); 
	} else if (y_1 == y_2) {
		if (abs(x_1 - x_2) == 1) return;
		it = l[y_1].lower_bound(x_2);
		auto it1 = it;
		auto it2 = it;
		it1++;
		it2--;
		bool f = 0;
		if (it1 != l[y_1].end() && (*it1) == x_1) f = 1;
		if (it != l[y_1].begin() && (*it2) == x_1) f = 1;
		if (!f) return;
		if (f) {
			hv.erase(mp(x_1, y_1));
			hv.erase(mp(x_2, y_2));
			ans.push_back(mp(min(x_1, x_2) + 1, mp(y_1, mp('U', 'D'))));
		}
		G.insert(mp(x_1, y_1 - 1));
		G.insert(mp(x_1, y_1 + 1));
		G.insert(mp(x_1 - 1, y_1));
		G.insert(mp(x_2, y_2 - 1));
		G.insert(mp(x_2, y_2 + 1));
		G.insert(mp(x_2 + 1, y_2));
	} else {
		int f = 0;
		if (check(jx1, jy1, x_1, y_1, x_2, y_2)) {
			if (y_1 < y_2) {
				G.insert(mp(x_1, y_1 - 1));
				G.insert(mp(x_1 - 1, y_1));
				G.insert(mp(x_1 + 1, y_1));
				G.insert(mp(x_2, y_2 - 1));
				G.insert(mp(x_2, y_2 + 1));
				G.insert(mp(x_2 + 1, y_2));
			} else {
				G.insert(mp(x_1, y_1 + 1));
				G.insert(mp(x_1 - 1, y_1));
				G.insert(mp(x_1 + 1, y_1));
				G.insert(mp(x_2, y_2 - 1));
				G.insert(mp(x_2, y_2 + 1));
				G.insert(mp(x_2 + 1, y_2));
			}
			f = 1;
		}
		if (check(jx2, jy2, x_1, y_1, x_2, y_2)) {
			if (y_1 < y_2) {
				G.insert(mp(x_1 - 1, y_1));
				G.insert(mp(x_1, y_1 - 1));
				G.insert(mp(x_1, y_1 + 1));
				G.insert(mp(x_2, y_2 + 1));
				G.insert(mp(x_2 + 1, y_2));
				G.insert(mp(x_2 - 1, y_2));
			} else {
				G.insert(mp(x_1, y_1 - 1));
				G.insert(mp(x_1, y_1 + 1));
				G.insert(mp(x_1 - 1, y_1));
				G.insert(mp(x_2, y_2 - 1));
				G.insert(mp(x_2 + 1, y_2));
				G.insert(mp(x_2 - 1, y_2));
			}
			f = 2;
		}
		if (f == 1) ans.push_back(mp(jx1, mp(jy1, mp(opx1, opy1))));
		if (f == 2) ans.push_back(mp(jx2, mp(jy2, mp(opx2, opy2))));
		if (!f) return; 
		hv.erase(mp(x_1, y_1));
		hv.erase(mp(x_2, y_2));
	}
	h[x_1].erase(y_1);
	h[x_2].erase(y_2);
	l[y_1].erase(x_1);
	l[y_2].erase(x_2);
	for (auto i : G) {
		if (hv.find(mp(i.x, i.y)) != hv.end() && mp1[mp(i.x, i.y)] < tot) {
			auto d = mp[mp(i.x, i.y)];
			//cout << i.x << ' ' << i.y << '\n';
			draw(i.x, i.y, d.x, d.y, tot);
		}
	}
}
int main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	//assert(freopen("eliminate.in", "r", stdin));
	//assert(freopen("eliminate.out", "w", stdout));
	int n, m;
	cin >> R >> C;
	cin >> n;
	For(i, 1, n) cin >> a[i] >> b[i] >> c[i] >> d[i];
	For(i, 1, n) {
		st[a[i]].insert(mp(b[i], i));
		st1[b[i]].insert(mp(a[i], i));
		st[c[i]].insert(mp(d[i], i));
		st1[d[i]].insert(mp(c[i], i));
		hv.insert(mp(a[i], b[i]));
		hv.insert(mp(c[i], d[i]));
	}
	cin >> m;
	For(i, 1, m) cin >> x[i] >> y[i] >> op1[i] >> op2[i];
	int cnt = 0;
	For(i, 1, m) {
		if (op1[i] == op2[i]) continue;
		if (hv.find(mp(x[i], y[i])) != hv.end()) continue;
		set<pair<int, int> >::iterator it, it1;
		if (op1[i] == 'U') {
			it = st1[y[i]].lower_bound(mp(x[i], 0));
			if (it == st1[y[i]].begin()) continue;
			it--;
		}
		if (op1[i] == 'D') {
			it = st1[y[i]].upper_bound(mp(x[i], 0));
			if (it == st1[y[i]].end()) continue; 
		}
		if (op1[i] == 'L') {
			it = st[x[i]].lower_bound(mp(y[i], 0));
			if (it == st[x[i]].begin()) continue;
			it--;
		}
		if (op1[i] == 'R') {
			it = st[x[i]].upper_bound(mp(y[i], 0));
			if (it == st[x[i]].end()) continue;
		}
		if (op2[i] == 'U') {
			it1 = st1[y[i]].lower_bound(mp(x[i], 0));
			if (it1 == st1[y[i]].begin()) continue;
			it1--;
		}
		if (op2[i] == 'D') {
			it1 = st1[y[i]].upper_bound(mp(x[i], 0));
			if (it1 == st1[y[i]].end()) continue; 
		}
		if (op2[i] == 'L') {
			it1 = st[x[i]].lower_bound(mp(y[i], 0));
			if (it1 == st[x[i]].begin()) continue;
			it1--;
		}
		if (op2[i] == 'R') {
			it1 = st[x[i]].upper_bound(mp(y[i], 0));
			if (it1 == st[x[i]].end()) continue;
		}
		if ((*it).y == (*it1).y) {
			cnt += 2;
			auto d = *it, d1 = *it1;
			if (op1[i] == 'U' || op1[i] == 'D') {
				st1[y[i]].erase(d);
				st[d.x].erase(mp(y[i], d.y));
				hv.erase(mp(d.x, y[i]));
			}
			if (op1[i] == 'L' || op1[i] == 'R') {
				st[x[i]].erase(d);
				st1[d.x].erase(mp(x[i], d.y));
				hv.erase(mp(x[i], d.x));
			}
			if (op2[i] == 'U' || op2[i] == 'D') {
				st1[y[i]].erase(d1);
				st[d1.x].erase(mp(y[i], d1.y));
				hv.erase(mp(d1.x, y[i]));
			}
			if (op2[i] == 'L' || op2[i] == 'R') {
				st[x[i]].erase(d1);
				st1[d1.x].erase(mp(x[i], d1.y));
				hv.erase(mp(x[i], d1.x));
			}
		}
	}
	cout << cnt / 2 << ' ';
	hv.clear();
	for (int i = 1; i <= n; i++) {
		h[a[i]].insert(b[i]);
		h[c[i]].insert(d[i]);
		l[b[i]].insert(a[i]);
		l[d[i]].insert(c[i]);
		mp[mp(a[i], b[i])] = mp(c[i], d[i]);
		mp[mp(c[i], d[i])] = mp(a[i], b[i]);
		mp1[mp(a[i], b[i])] = mp1[mp(c[i], d[i])] = i;
		hv.insert(mp(a[i], b[i])), hv.insert(mp(c[i], d[i]));
	}
	while ((double)clock() / CLOCKS_PER_SEC <= 4.6) {
		for (int i = 1; i <= n; i++) {
			if (hv.find(mp(a[i], b[i])) != hv.end()) {
				draw(a[i], b[i], c[i], d[i], i);
			}
		}
	}
	cout << ans.size() << '\n';
//	for (auto i : ans) { // 这里是输出方案 ~~恶心的模拟赛~~ 
//		cout << i.x << ' ' << i.y.x << ' ' << i.y.y.x << ' ' << i.y.y.y << '\n';
//	}
	return 0;
}

```

### 谢谢观看
