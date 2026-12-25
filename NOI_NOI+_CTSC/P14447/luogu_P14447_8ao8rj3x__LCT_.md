模拟赛 T3。

我们首先注意到，假如某个动物的防御力大于等于所有动物攻击力的最大值，那么那些动物都不可能被击败，它们的数量记为 $x$，那么答案也至少为 $x$。

其余的动物都是可能被击败的，但是我们需要选择一个攻击力最大的动物来击败这些动物，所以攻击力最大的动物可能会剩下来。但是它的防御力可能比较差，也就是防御力大于其攻击力的动物可能会击败它。

记攻击力最大的动物的攻击力为 $a_p$，防御力为 $b_p$。

那么只需要满足如下条件，我们就可以淘汰到攻击力最大的动物，答案就是最优的 $x$ 了：

$$\max_{1\leq i\leq n\land b_i>a_p}a_i\geq b_p$$

如果不满足，那么是否一定是 $x+1$ 呢？答案是否定的。我们可以通过“预留”的思想，来达到更加优秀的效果。

假如防御力小于 $a_p$ 的动物的（记为动物 $x$）有 $b_x>a_p$，那么我们就可以让攻击力最大的动物在干掉一些动物的时候，先不干掉动物 $x$，等他干完了，然后再用动物 $x$ 干掉它，假如 $b_x<b_p$，那么动物 $x$ 就更容易干掉，显然是更加优秀的。

稍微拓展一下上面的构造方法，我们可以给出动物 $x_1, x_2, \ldots x_k$，首先用 $p$ 这只动物干掉所有除 $x_i$ 的动物，然后 $x_k$ 干掉 $p$，$x_{k-1}$ 干掉 $x_k$，以此类推。可以发现，干掉的关系形成一个链的形态。

接着就是这道题最厉害的一部分了，数形结合。我们把一个动物 $\{a_i, b_i\}$（其中 $a_i>b_i$）看做平面上一条线段 $[b_i,a_i]$。这样有什么好处呢？

我们发现，假如线段 $[b_i, a_i]$ 覆盖了另一段区间 $[x, b_j]$，那么我们可以将区间 $[x,b_j]$ 给拓展为区间 $[b_i,b_j]$，因为 $j$ 号动物可以把别的动物全部干掉了，然后被 $i$ 号动物干掉。

我们希望防御力大于 $a_p$ 的动物能够**间接**干掉 $p$ 号动物，这样答案就可以取到 $x$，否则是 $x+1$。首先我们取 $a_m=\max_{1\leq i\leq n\land b_i>a_p}a_i$。有可能 $a_i<b_p$，但这不要紧， 我们只需要使用上述的一些线段给拓展过来就可以了。

发现其实 $x_1,x_2,\ldots,x_k$ 的线段形成了一个链的形式，其中 $x_1$ 的左端点和右端点最小，$x_1$ 到 $x_k$ 这些点的一个线段的并构成了一条长线段，覆盖了 $[b_{x_1},b_p]$。那么，我们要是可以将 $p$ 号动物干掉，$[a_m,b_p]$ 这条线段就必须被覆盖。

---

现在大体的思路已经说完了，说一下实现细节以及分类讨论。注意这里值域很大，所以果断离散化，后面讨论的都是离散化过后的值。

首先，我们需要支持快速单点修改，并且查询 $x$ 和 $a_m$。这个东西一棵权值线段树就可以做，每一次添加一个节点 $\{a_p,b_p\}$ 的时候，我们直接对于 $b_p$ 这个位置的动物数加一，最大攻击和 $a_p$ 取 max 就可以了。

但是有单点修改，所以直接取 max，后面被删了的话没法维护。可以使用可删堆或 multiset 来维护插入删除求最大值。注意 multiset 不要直接 `s.erase(x)`，这样会把所有的相等的值都删掉，要用 `s.erase(s.lower_bound(x))`，这样可以删掉单个迭代器指向的值。

然后是维护区间 $[x,y]$ 能否被线段的一个并给覆盖。首先不难发现，假如所有线段的并可以完全覆盖这个区间，那么肯定是可以挑选出一个满足要求的并的。不然，肯定无法挑选出满足要求的并。

所以我们需要维护的就是插入一个线段，删除一个线段，查询一个线段是否完全被覆盖。其实这个和扫描线非常像，很常见的一个 Trick，就是在线段树的每一个节点 $i$ 上维护 $[i-1,i]$ 这个线段，那么我们插入一条线段 $[l,r]$ 的时候就是对于线段树 $(l,r]$ 区间加一，删除的时候就是对于线段树 $(l,r]$ 区间减一，查询的时候就是查询 $(l,r]$ 的最小值是否为 $0$（为 $0$ 说明有地方没有被覆盖到，不合法）。

维护清楚了，下面是查询的时候如何分类讨论（此时的 $x$ 记为所有 $b_i>a_p$ 的个数，但是**不能**包括动物 $p$）：

- 假如 $b_p>a_p$，那么肯定是无法干掉 $p$ 了，返回，答案是 $x+1$。
- 假如 $a_m>b_p$，那么肯定可以干掉 $p$，返回答案 $x$。
- 否则假如 $[a_m,b_p]$ 可以被线段给完全覆盖，那么也可以间接的干掉 $p$，返回答案 $x$。
- 不然我们就无法干掉 $p$ 了，返回 $x+1$。

我具体实现的时候写的比较奇怪，可能是思路也不是特别清晰，写出来的 $cnt$ 变量的意义不是 $x$，是满足 $b_i\leq a_p$ 并且不是 $p$ 的动物个数，最后用 $n$ 减去求出来的这个值来算出答案。所以其实我代码的参考价值不高（？）但还是贴一下我~~丑陋~~的代码吧：

```cpp
#include <bits/stdc++.h>
#define rep(i, l, r) for(int i = l; i <= r; i ++ )
#define endl '\n'
using namespace std;

const int N = 4e5 + 5;
const int INF = 0x3f3f3f3f;
int n, q, a[N], b[N], v[N], x[N], y[N], temp[N << 2], tot, c;
multiset<pair<int, int> > st;
multiset<int> lst[N << 2];

namespace SGT1 { //区间加，区间min 
	#define lc(x) x << 1
	#define rc(x) x << 1 | 1
	int cov[N << 4], mi[N << 4];
	void pushup(int x) { mi[x] = min(mi[lc(x)], mi[rc(x)]); }
	
	void addtag(int x, int v) { mi[x] += v, cov[x] += v; }
	void push_down(int x) {
		if(!cov[x]) return;
		addtag(lc(x), cov[x]), addtag(rc(x), cov[x]);
		cov[x] = 0;
	}
	
	void update(int l, int r, int x, int ul, int ur, int v) {
		if(ul <= l && r <= ur) {
			addtag(x, v);
			return;
		}
		if(l > ur || ul > r) return;
		push_down(x);
		update(l, l + r >> 1, lc(x), ul, ur, v);
		update((l + r >> 1) + 1, r, rc(x), ul, ur, v);
		pushup(x);
	}
	
	int query(int l, int r, int x, int ql, int qr) {
		if(ql <= l && r <= qr) return mi[x];
		if(l > qr || ql > r) return INF;
		push_down(x);
		return min(query(l, l + r >> 1, lc(x), ql, qr),
			query((l + r >> 1) + 1, r, rc(x), ql, qr));
	}
}

namespace SGT2 {
	#define lc(x) x << 1
	#define rc(x) x << 1 | 1
	int mx[N << 4], sum[N << 4];
	void pushup(int x) {
		mx[x] = max(mx[lc(x)], mx[rc(x)]);
		sum[x] = sum[lc(x)] + sum[rc(x)];
	}
	
	void upd_sum(int l, int r, int x, int pos, int v) {
		if(l == r) {
			sum[x] += v;
			return;
		}
		int mid = l + r >> 1;
		if(pos <= mid) upd_sum(l, mid, lc(x), pos, v);
		else upd_sum(mid + 1, r, rc(x), pos, v);
		pushup(x);
	}
	
	void upd_mx(int l, int r, int x, int pos, int v) {
		if(l == r) {
			mx[x] = v;
			return;
		}
		int mid = l + r >> 1;
		if(pos <= mid) upd_mx(l, mid, lc(x), pos, v);
		else upd_mx(mid + 1, r, rc(x), pos, v);
		pushup(x);
	}
	
	int qmax(int l, int r, int x, int ql, int qr) {
		if(ql <= l && r <= qr) return mx[x];
		if(l > qr || ql > r) return 0;
		return max(qmax(l, l + r >> 1, lc(x), ql, qr),
			qmax((l + r >> 1) + 1, r, rc(x), ql, qr));
	}
	
	int qsum(int l, int r, int x, int ql, int qr) {
		if(ql <= l && r <= qr) return sum[x];
		if(l > qr || ql > r) return 0;
		return qsum(l, l + r >> 1, lc(x), ql, qr)
			+ qsum((l + r >> 1) + 1, r, rc(x), ql, qr);
	}
}

void lsh() {
	sort(temp + 1, temp + tot + 1);
	c = unique(temp + 1, temp + tot + 1) - temp - 1;
	rep(i, 1, n) {
		a[i] = lower_bound(temp + 1, temp + c + 1, a[i]) - temp;
		b[i] = lower_bound(temp + 1, temp + c + 1, b[i]) - temp;
	}
	rep(i, 1, q) {
		x[i] = lower_bound(temp + 1, temp + c + 1, x[i]) - temp;
		y[i] = lower_bound(temp + 1, temp + c + 1, y[i]) - temp;
	}
}

int getans() {
	pair<int, int> p = *st.rbegin();
	int cnt = SGT2::qsum(1, c, 1, 1, p.first);
	if(p.first >= p.second) cnt -- ;
	if(cnt == n - 1) return cnt;
	if(p.first < p.second) return cnt;
	int mv = SGT2::qmax(1, c, 1, p.first + 1, c);
	if(mv >= p.second) return cnt + 1;
	if(!SGT1::query(1, c, 1, mv + 1, p.second)) return cnt;
	return cnt + 1;
}

int main() {
	//freopen("boxing.in", "r", stdin);
	//freopen("boxing.out", "w", stdout);
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> q;
	rep(i, 1, n) {
		cin >> a[i] >> b[i];
		temp[ ++ tot] = a[i], temp[ ++ tot] = b[i];
	}
	rep(i, 1, q) {
		cin >> v[i] >> x[i] >> y[i];
		temp[ ++ tot] = x[i], temp[ ++ tot] = y[i];
	}
	lsh();
	rep(i, 1, n) {
		if(a[i] > b[i]) SGT1::update(1, c, 1, b[i] + 1, a[i], 1);
		st.insert(make_pair(a[i], b[i]));
		SGT2::upd_sum(1, c, 1, b[i], 1);
		lst[b[i]].insert(a[i]);
	}
	rep(i, 1, c) if(!lst[i].empty()) SGT2::upd_mx(1, c, 1, i, *lst[i].rbegin());
	cout << n - getans() << endl;
	rep(i, 1, q) {
		if(a[v[i]] > b[v[i]]) SGT1::update(1, c, 1, b[v[i]] + 1, a[v[i]], -1);
		if(x[i] > y[i]) SGT1::update(1, c, 1, y[i] + 1, x[i], 1);
		SGT2::upd_sum(1, c, 1, y[i], 1);
		SGT2::upd_sum(1, c, 1, b[v[i]], -1);
		lst[b[v[i]]].erase(lst[b[v[i]]].lower_bound(a[v[i]]));
		if(!lst[b[v[i]]].empty()) SGT2::upd_mx(1, c, 1, b[v[i]], *lst[b[v[i]]].rbegin());
		else SGT2::upd_mx(1, c, 1, b[v[i]], 0);
		lst[y[i]].insert(x[i]);
		SGT2::upd_mx(1, c, 1, y[i], *lst[y[i]].rbegin());
		st.erase(st.find(make_pair(a[v[i]], b[v[i]])));
		st.insert(make_pair(x[i], y[i]));
		a[v[i]] = x[i], b[v[i]] = y[i];
		cout << n - getans() << endl;
	}
	return 0; 
} 
```
