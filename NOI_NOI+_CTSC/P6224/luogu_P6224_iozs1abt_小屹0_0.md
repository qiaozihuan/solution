## 前言

题解去怎么全是 `KD-Tree`，这不是 `cdq` 分治的板子吗。虽然理论时间复杂度优秀，但是实践……实践被爆踩。

`KD-Tree` 的时间复杂度疑似 $O(n \sqrt{q})$（本人并不是很了解，看了一眼第一篇题解），而我们的 `CDQ` 分治时间复杂度 $O(n \log^2 n)$，理论复杂度远超 `KD-Tree`。

遗憾的是最慢点跑了 605 毫秒。

## 思路

切入正题，首先可以做一下 [理论弱化版](https://www.luogu.com.cn/problem/P4169)。其实那个题需要卡一卡常，所以是理论。

那么这个题中，你考虑只维护四个方向重一个方向的点，其他方向均可以通过对称的手段得到。

具体的，对于一个询问 $(x_i, y_i)$，我们只考虑 $x \leq x_i, y \leq y_i$ 的插入对于答案的印象。

对于 $x \ge x_i, y \leq y_i$，可以通过 $x \leftarrow -x$ 的变换与上面得到一样的式子。

同理，对于 $x \leq x_i, y \ge y_i$，则 $y \leftarrow -y$，对于 $x \ge x_i, y \ge y_i$，则 $x \leftarrow -x, y \leftarrow -y$。

然后我们推一下式子（以最小值为例），发现 $x_j \leq x_i, y_j \le y_i$，则 $dist(i, j) = (x_i + y_i) - (x_j + y_j)$，对于我们询问的 $(x_i, y_i)$，发现 $x_i + y_i$ 固定。

于是我们有这样一个式子：在 $tim_j \leq tim_i, x_j \leq x_i, y_j \leq y_i$ 的点中，求一个 $x_j + y_j$ 的最大值。

发现条件变成了三维偏序。这是一个非常常用的 `cdq` 分治的技巧：动态的二维变为静态的三维。

接下来详细说一下 `cdq` 的过程（注：此处默认 $y$ 已经离散化，原值为 $y$，新的值为 $ry$）：

- `cdq(l, r)` 开始。
- 递归左右半边。
- 按照 $x$ 排序。
- 把左半边的插入和右半边的查询拎出来（注：此处拎出来按照 $x$ 排序的顺序拎）。
- 对于右半边的每一个询问，用一个指针维护左半边的修改操作，将 $x$ 不小于当前询问的 $x$ 的全部按照 $(ry, x + y)$ 插入树状数组。
- 查询 $ry \leq ry_i$ 的最大或最小的 $x + y$ 并更新答案（注：此处的最大最小恰恰与底模要求的最大最小相反，因为系数是 $-1$，具体可以看上面的推式子环节）。

以及此处使用了一个除了离散化不用 `sort` 的方法，具体可以看 [这个帖子](https://www.luogu.com.cn/discuss/1281960)，是一个不错的卡常方法。

## code

代码不长，不信的话我开了行数显示。

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;

#define int long long
#define pii pair<int, int>
#define piii pair<pii, int>
#define fi first
#define se second
const int N = 2e5 + 5, K = 4e5 + 5, M = 1e9 + 5, inf = 1e18;

namespace ARIS0_0{
	int n, q, m;
	struct node{
		int op, x, y, ry, id, ans;
	} a[N], b[N], c[N], d[N], tmp[N];
	struct BIT{
		int mn[K], mx[K];
		void modify(int pos, int x){
			while (pos <= m){
				mn[pos] = min(mn[pos], x);
				mx[pos] = max(mx[pos], x);
				pos += pos & (-pos);
			}
		}
		int query_mx(int pos){
			int mxx = -inf;
			while (pos){
				mxx = max(mx[pos], mxx);
				pos -= pos & (-pos);
			}
			return mxx;
		}
		int query_mn(int pos){
			int mnn = inf;
			while (pos){
				mnn = min(mn[pos], mnn);
				pos -= pos & (-pos);
			}
			return mnn;
		}
		void clear(int pos){
			while (pos <= m){
				mn[pos] = inf;
				mx[pos] = -inf;
				pos += pos & (-pos);
			}
		}
	} bit;
	
	void init(){
	}
	void calc(int l, int r, node a[]){
		if (l == r) return ;
		int mid = (l + r) >> 1;
		calc(l, mid, a), calc(mid + 1, r, a);
		
		vector <node> lt, rt;
		for (int i = l; i <= mid; i ++ ) if (!a[i].op) lt.push_back(a[i]);
		for (int i = mid + 1; i <= r; i ++ ) if (a[i].op) rt.push_back(a[i]);
		int i = 0;
		for (int j = 0; j < rt.size(); j ++ ){
			while (i < lt.size() && lt[i].x <= rt[j].x) bit.modify(lt[i].ry, lt[i].x + lt[i].y), i ++ ;
			if (rt[j].op == 1) rt[j].ans = min(rt[j].ans, rt[j].x + rt[j].y - bit.query_mx(rt[j].ry));
			else rt[j].ans = max(rt[j].ans, rt[j].x + rt[j].y - bit.query_mn(rt[j].ry));
		}
		for (int j = 0; j < i; j ++ ) bit.clear(lt[j].ry);
		i = 0;
		for (int j = mid + 1; j <= r; j ++ ) if (a[j].op) a[j] = rt[i ++ ];
		
		int le = l, ri = mid + 1;
		for (int i = l; i <= r; i ++ ){
			if (ri > r || (le <= mid && a[le].x <= a[ri].x)) tmp[i] = a[le ++];
			else tmp[i] = a[ri ++];
		}
		for (int i = l; i <= r; i ++ ) a[i] = tmp[i];
	}
	
	void solve(){
		vector <int> vec;
		
		cin >> n;
		for (int i = 1; i <= n; i ++ ){
			int x, y; cin >> x >> y;
			x ++, y ++;
			a[i] = {0, x, y, 0, i};
			b[i] = {0, x, -y, 0, i};
			c[i] = {0, -x, y, 0, i};
			d[i] = {0, -x, -y, 0, i};
			vec.push_back(y), vec.push_back(-y);
		}
		cin >> q;
		for (int i = n + 1; i <= n + q; i ++ ){
			int op, x, y; cin >> op >> x >> y;
			if (op == 0){
				x ++, y ++;
				a[i] = {0, x, y, 0, i};
				b[i] = {0, x, -y, 0, i};
				c[i] = {0, -x, y, 0, i};
				d[i] = {0, -x, -y, 0, i};
				vec.push_back(y), vec.push_back(-y);
			}
			else if (op == 1){
				x ++, y ++;
				a[i] = {1, x, y, 0, i, inf};
				b[i] = {1, x, -y, 0, i, inf};
				c[i] = {1, -x, y, 0, i, inf};
				d[i] = {1, -x, -y, 0, i, inf};
				vec.push_back(y), vec.push_back(-y);
			}
			else if (op == 2){
				x ++, y ++;
				a[i] = {2, x, y, 0, i, -inf};
				b[i] = {2, x, -y, 0, i, -inf};
				c[i] = {2, -x, y, 0, i, -inf};
				d[i] = {2, -x, -y, 0, i, -inf};
				vec.push_back(y), vec.push_back(-y);
			}
		}
		
		sort(vec.begin(), vec.end());
		vec.erase(unique(vec.begin(), vec.end()), vec.end());
		m = vec.size();
		
		for (int i = 1; i <= n + q; i ++ ){
			a[i].ry = c[i].ry = lower_bound(vec.begin(), vec.end(), a[i].y) - vec.begin() + 1;
			b[i].ry = d[i].ry = lower_bound(vec.begin(), vec.end(), b[i].y) - vec.begin() + 1;
		}
		for (int i = 0; i <= m; i ++ ) bit.mn[i] = inf, bit.mx[i] = -inf;
		
		calc(1, n + q, a), calc(1, n + q, b), calc(1, n + q, c), calc(1, n + q, d);
		
		for (int i = 1; i <= n + q; i ++ ) tmp[a[i].id] = a[i];
		for (int i = 1; i <= n + q; i ++ ) a[i] = tmp[i];
		for (int i = 1; i <= n + q; i ++ ) tmp[b[i].id] = b[i];
		for (int i = 1; i <= n + q; i ++ ) b[i] = tmp[i];
		for (int i = 1; i <= n + q; i ++ ) tmp[c[i].id] = c[i];
		for (int i = 1; i <= n + q; i ++ ) c[i] = tmp[i];
		for (int i = 1; i <= n + q; i ++ ) tmp[d[i].id] = d[i];
		for (int i = 1; i <= n + q; i ++ ) d[i] = tmp[i];
		
		for (int i = n + 1; i <= n + q; i ++ ){
			if (a[i].op == 1) cout << min({a[i].ans, b[i].ans, c[i].ans, d[i].ans}) << "\n";
			else if (a[i].op == 2) cout << max({a[i].ans, b[i].ans, c[i].ans, d[i].ans}) << "\n";
		}
	}
	void single(){ init(), solve(); }
	void multi(){ init(); int T; cin >> T; while (T -- ) solve(); }
	void idmulti(){ init(); int id, T; cin >> id >> T; while (T -- ) solve(); }
};

signed main(){
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	ARIS0_0::single();
}
// 无论是 OI 还是 whk，你还是你，我们永远在你身旁，我们一起，砥砺前行。也许有一天，我们终将走散，但这幅躯体，将永垂不朽。
// ARIS0_0 - 10
```
