### [P4971 断罪者](https://www.luogu.com.cn/problem/P4971)题解。
### 前言：
~~这神秘题解区怎么全都是左偏树啊？！~~，可我不会啊！

那我只好自己写一篇**并查集 + 启发式合并 + pb_ds tree** 的题解了喵。
### 题目大意：
你需要维护下列操作：
1. 合并两个堆。
2. 将堆中的某个元素变为 0。
3. 查找堆中的最大值并将其减少 $b$。
4. 求出所有堆的最大值之和。
### 做法：
考虑对于每个点开一个 pb_ds tree，用于维护值。

接下来考虑操作：
- $\verb!2 A!$：直接到 $A$ 所在堆里删除原值加入新值即可。
- $\verb!3 A B!$：和上面一样。
- $\verb!3 A B!$：启发式合并 + 并查集即可。

于是就有了代码，然后交了上去，快乐的 [MLE](https://www.luogu.com.cn/record/304889091) 了，同时没开 long long。（~~糖完了~~）

为什么 MLE 了呢？？

于是我问了 AI:

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/eng7q4lj.webp)

原来是 pb_ds 的问题啊……

**pb_ds 树的内存特性**：pb_ds 的红黑树对象即使是空树，也会预分配大量内部节点指针和树结构元数据，直接开 $2 \times 10^6$ 个全局树数组会直接超出内存限制，动态开点就是为了避免大量空树占用无效内存。

::::error[MLE Code]
```
#include <bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
#define rep(i, a, b) for (int i = (a); i <= (b); i++)
#define lop(i, a, b) for (int i = (a); i < (b); i++)
#define dwn(i, a, b) for (int i = (a); i >= (b); i--)
#define mp(a, b) make_pair(a, b)
#define pr pair<int, int>
#define fir first
#define sec second
#define pb push_back
#define iosfst ios::sync_with_stdio(false);cin.tie(0), cout.tie(0)
using namespace std;
using namespace __gnu_pbds;
const int N = 2e6 + 10;
int T, W, K, n, m, a[N], fa[N];
struct node{
	int a, b;
};
bool operator > (node x, node y) {
	if (x.a != y.a) return x.a > y.a;
	return x.b < y.b;
}
tree<node, null_type, greater<node>, rb_tree_tag, tree_order_statistics_node_update> tr[N];
int find(int x) {
	if (x == fa[x]) return x;
	return fa[x] = find(fa[x]);
}
void merge(int x, int y) {
	if (tr[find(x)].size() > tr[find(y)].size()) swap(x, y);
	for (auto f : tr[find(x)]) tr[find(y)].insert(f);
	tr[find(x)].clear();
	fa[find(x)] = find(y);
	return;
}
signed main() {
	cin >> T >> W >> K;
    while (T--) {
    	cin >> n >> m;
    	rep (i, 1, n) cin >> a[i], fa[i] = i, tr[i].insert({a[i], i});
    	rep (i, 1, m) {
    		int op; cin >> op;
    		if (op == 2) {
    			int x; cin >> x;
    			tr[find(x)].erase({a[x], x});
    			a[x] = 0;
    			tr[find(x)].insert({a[x], x});
			}
			else if (op == 3) {
				int x, k; cin >> x >> k;
				auto t = tr[find(x)].find_by_order(0);
				int res = t -> a, what =  t -> b;
				if (res < k) a[what] -= res; 
				else a[what] -= k;
				tr[find(x)].erase(t);
				tr[find(x)].insert({a[what], what});
//				t = tr[find(x)].find_by_order(0);
//				cout << t-> a << '\n';
			}
			else {
				int x, y; cin >> x >> y;
				if (find(x) != find(y)) merge(x, y);
			}
		}
		int mx = 0, res = 0, ans; 
		rep (i, 1, n) {
			if (!tr[find(i)].size()) continue;
			auto t = tr[find(i)].find_by_order(0);
			mx = max(mx, t -> a), res += t -> a, tr[find(i)].clear();
		}
		if (W == 1) ans = res;
		else if (W == 2) ans = res - mx;
		else ans = res + mx;
		if (ans == 0) cout << "Gensokyo 0\n"; 
		else cout << (ans > K ? "Hell" : "Heaven") << ' ' << ans << '\n';
	}
	return 0;
}

```
::::
### 动态开点 pb_ds（？）
观察一下，我们注意到会有很多节点没有使用。

于是我们借鉴动态开点线段树的写法，对于每一个点先不使用 pb_ds，而是：
- $\verb!2 A!$：如果 $A$ 此前没有被执行过操作 4，则只修改 $a[A]$；否则按之前一样合并即可。
- $\verb!3 A B!$：和上面一样。
- $\verb!3 A B!$：如果 $A$ 没有执行过操作 4，则合并到 $B$ 上，反之将 $B$ 合并到 $A$ 上。

::::success[AC Code]
```
#include <bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
#define rep(i, a, b) for (int i = (a); i <= (b); i++)
#define lop(i, a, b) for (int i = (a); i < (b); i++)
#define dwn(i, a, b) for (int i = (a); i >= (b); i--)
#define mp(a, b) make_pair(a, b)
#define pr pair<int, int>
#define fir first
#define sec second
#define pb push_back
#define iosfst ios::sync_with_stdio(false);cin.tie(0), cout.tie(0)
using namespace std;
using namespace __gnu_pbds;
const int N = 2e6 + 10, MX = 10000;
int T, W, n, m, fa[N], tot, mp[N];
long long a[N], K;
struct node{
	long long a;
	int b;
};
bool operator > (node x, node y) {
	if (x.a != y.a) return x.a > y.a;
	return x.b < y.b;
}
tree<node, null_type, greater<node>, rb_tree_tag, tree_order_statistics_node_update> tr[N >> 1];
int find(int x) {
	if (x == fa[x]) return x;
	return fa[x] = find(fa[x]);
}
void merge(int x, int y) {
	if (!mp[x] && !mp[y]) {
		mp[x] = ++tot, mp[y] = ++tot;
		tr[mp[y]].insert({a[x], x});
		tr[mp[y]].insert({a[y], y});
		fa[find(mp[x])] = find(mp[y]);
		return;
	}
	if (!mp[x]) {
		mp[x] = ++tot;
		tr[find(mp[y])].insert({a[x], x});
		fa[find(mp[x])] = find(mp[y]);
		return;
	}
	if (!mp[y]) {
		mp[y] = ++tot;
		tr[find(mp[x])].insert({a[y], y});
		fa[find(mp[y])] = find(mp[x]);
		return;
	}
	if (tr[find(mp[x])].size() > tr[find(mp[y])].size()) swap(x, y);
	while (tr[find(mp[x])].size()) {
		auto f = tr[find(mp[x])].find_by_order(0);
		tr[find(mp[y])].insert({f -> a, f -> b});
		tr[find(mp[x])].erase(f);
	}
	fa[find(mp[x])] = find(mp[y]);
	return;
}
signed main() {
	iosfst;
	cin >> T >> W >> K;
    while (T--) {
		tot = 0;
    	cin >> n >> m;
    	rep (i, 1, n) cin >> a[i], fa[i] = i, mp[i] = 0;
    	rep (i, 1, m) {
    		int op; cin >> op;
    		if (op == 2) {
    			int x; cin >> x;
    			if (!mp[x]) a[x] = 0;
    			else tr[find(mp[x])].erase({a[x], x});
			}
			else if (op == 3) {
				int x, k; cin >> x >> k;
				if (!mp[x]) {
					if (a[x] < k) a[x] = 0;
					else a[x] -= k;
					continue;
				}
				auto t = tr[find(mp[x])].find_by_order(0);
				int res = t -> a, what =  t -> b;
				if (res < k) a[what] -= res;
				else a[what] -= k;
				tr[find(mp[x])].erase(t);
				if (a[what]) tr[find(mp[x])].insert({a[what], what});
			}
			else {
				int x, y; cin >> x >> y;
				if (!mp[x] || !mp[y] || find(mp[x]) != find(mp[y])) merge(x, y);
			}
		}
//		if (tot > N >> 1) return -1;
		long long mx = 0, res = 0, ans;
		rep (i, 1, n) {
			if (!mp[i]) {
				mx = max(mx, a[i]);
				res += a[i];
				continue;
			}
			if (!tr[find(mp[i])].size()) continue;
			auto t = tr[find(mp[i])].find_by_order(0);
			mx = max(mx, t -> a), res += t -> a, tr[find(mp[i])].clear();
		}
		if (W == 1) ans = res;
		else if (W == 2) ans = res - mx;
		else ans = res + mx;
		if (ans == 0) cout << "Gensokyo 0\n"; 
		else cout << (ans > K ? "Hell" : "Heaven") << ' ' << ans << '\n';
	}
	return 0;
}

```

::::

### 时间复杂度：
本题可以使用路径压缩并查集，时间复杂度 $O(\alpha(n))$，其中 $\alpha$ 是阿克曼函数的反函数，对于 $n \le 2 \times 10^6$ 数值极小。

启发式合并均摊 $O(n \log n)$。

pb_ds tree 单次操作时间复杂度为 $O(\log n)$。

综合三部分的开销，整个算法的最终均摊时间复杂度为 $O(n \log^2 n + m \alpha(n))$，可以通过。

### 闲话：
我卡了 3 hours 空间才结束此题喵。

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/5t7hb0bg.webp)
