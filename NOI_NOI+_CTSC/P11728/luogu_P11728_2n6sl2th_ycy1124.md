### 思路
首先不难想到把机器人距离原点的距离用直线表示出来。然后我们要维护某一个 $x$ 的 $y$ 的绝对值的最大值。维护绝对值不难想到可以加入一条对 $x$ 轴对称后的直线。

但是此题还需要修改某一条直线，由于李超线段树并不能支持删除操作因此每次加入一条全局的直线然后每次修改再删除是不可行的。但是我们又发现，我们其实可以将所有操作都离线下来，然后我们可以将每个机器人的函数看作很多折线，这样子我们把他们每段每段的插入就可以了。
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)
#define mid (tr[p].l + tr[p].r >> 1)

using namespace std;

const int N = 5e5 + 5, Q = 1e6 + 5;

int n, m, a[N], t[Q], tot;

struct line {
	int k, b;
};

struct Node{
	int k, id;
};

struct node {
	int l, r;
	line k;
} tr[Q << 2];

struct Pro {
	int x, id;
} pro[Q];

vector <Node> b[N];

void Build(int p, int l, int r) {
	tr[p].l = l, tr[p].r = r;
	
	if(l == r) {
		return;
	}
	
	Build(ls(p), l, mid);
	Build(rs(p), mid + 1, r);
}

__inline__ int gw(int x, line l) {
	return l.b + l.k * t[x];
}

__inline__ bool check(int x, line l1, line l2) {
	return gw(x, l1) < gw(x, l2);
}

void add(int p, line l) {
	if(check(mid, tr[p].k, l)) {
		swap(tr[p].k, l);
	}
	
	if(tr[p].l == tr[p].r) {
		return;
	}
	
	if(check(tr[p].l, tr[p].k, l)) {
		add(ls(p), l);
	}
	
	if(check(tr[p].r, tr[p].k, l)) {
		add(rs(p), l);
	}
}

void Push_Date(int p, int l, int r, line x) {
	if(tr[p].l >= l && tr[p].r <= r) {
		add(p, x);
		return;
	}
	
	if(l > mid) {
		Push_Date(rs(p), l, r, x);
	}
	else if(r <= mid) {
		Push_Date(ls(p), l, r, x);
	}
	else {
		Push_Date(ls(p), l, r, x);
		Push_Date(rs(p), l, r, x);
	}
}

int Query(int p, int x) {
	if(tr[p].l == tr[p].r) {
		return gw(x, tr[p].k);
	}
	
	if(x > mid) {
		return max(gw(x, tr[p].k), Query(rs(p), x));
	}
	else {
		return max(gw(x, tr[p].k), Query(ls(p), x));
	}
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	cin >> n >> m;
	
	Build(1, 0, m);
	
	for(int i = 1; i <= n; i ++) {
		cin >> a[i];
		b[i].push_back({0, 0});// 别忘了开始时的这个直线
	}
	
	for(int i = 1; i <= m; i ++) {
		cin >> t[i];
		string op;
		cin >> op;
		
		if(op == "command") {
			int x, y;
			cin >> x >> y;
			b[x].push_back({y, i});// 离线下来
		}
		else {
			pro[++ tot].id = i;
		}
	}
	
	for(int i = 1; i <= n; i ++) {
		for(int j = 0; j < b[i].size(); j ++) {
			if(j != 0) {
				a[i] = b[i][j - 1].k * (t[b[i][j].id] - t[b[i][j - 1].id]) + a[i];
			}
			
			Push_Date(1, b[i][j].id, j == b[i].size() - 1 ? m : b[i][j + 1].id, {b[i][j].k, a[i] - t[b[i][j].id] * b[i][j].k});// 一段一段的加入
			Push_Date(1, b[i][j].id, j == b[i].size() - 1 ? m : b[i][j + 1].id, {- b[i][j].k, - a[i] + t[b[i][j].id] * b[i][j].k});
		}
	}
	
	for(int i = 1; i <= tot; i ++) {
		cout << Query(1, pro[i].id) << '\n';// 查询
	}
	
	return 0;
}
```
