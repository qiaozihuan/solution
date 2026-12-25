### 思路
首先肯定不考虑修改。考虑对于每一个值，什么时候他会产生贡献。当且仅当两个子区间都包含这个位置。如果我们令平面直角坐标系上一点 $(x,y)$ 表示两个子区间的左端点分别为 $x,y$ 时的相似度。此时我们每个值的贡献便可以转化为在这个平面直角坐标系上的一个矩阵全部加一。对于这个，我们可以用可持久化线段树来维护。然后我们就可以得到每一列的最大值以及最大值个数，然后再将这些信息放到另一棵权值线段树上维护即可。

考虑修改，发现这个修改是交换两个相邻的 $p$，不难发现这只会让某个加一矩阵的最左边或最右边那一列发生改变，因此分类讨论一下在线段树上修改即可。
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long

using namespace std;

const int N = 1e5 + 5;

int n, k, m, a[N], b[N], pa[N], pb[N], idx, rot[N];

struct Node {
	int lson, rson, w, mx, cnt;
} tr[N * 300];

struct node {
	int l, r, w, cnt;
} tr1[N * 4];

struct qwq {
	int l, r, v;
};

vector <qwq> c[N];

#define ls(p) (tr[p].lson)
#define rs(p) (tr[p].rson)
#define mid (l + r >> 1)

__inline__ void Push_Up(int p) {
	tr[p].mx = max(tr[ls(p)].mx, tr[rs(p)].mx);
	tr[p].cnt = 0;
	
	if(tr[ls(p)].mx == tr[p].mx) {
		tr[p].cnt += tr[ls(p)].cnt;
	}
	
	if(tr[rs(p)].mx == tr[p].mx) {
		tr[p].cnt += tr[rs(p)].cnt;
	}
	
	tr[p].mx += tr[p].w;
}

__inline__ void Push_Date(int p, int las, int l, int r, int L, int R, int k) {// 比较板子的主席树，标记永久化一下。
	tr[p] = tr[las];
	
	if(l >= L && r <= R) {
		tr[p].w += k;
		tr[p].mx += k;
		return;
	}
	
	if(L > mid) {
		tr[p].lson = tr[las].lson;
		tr[p].rson = ++ idx;
		Push_Date(rs(p), rs(las), mid + 1, r, L, R, k);
	}	
	else if(R <= mid) {
		tr[p].rson = tr[las].rson;
		tr[p].lson = ++ idx;
		Push_Date(ls(p), ls(las), l, mid, L, R, k);
	}
	else {
		tr[p].lson = ++ idx;
		tr[p].rson = ++ idx;
		Push_Date(ls(p), ls(las), l, mid, L, R, k);
		Push_Date(rs(p), rs(las), mid + 1, r, L, R, k);
	}
	
	Push_Up(p);
}

__inline__ void Build(int p, int l, int r) {
	tr[p].cnt = r - l + 1;
	
	if(l == r) {
		return;
	}
	
	ls(p) = ++ idx;
	Build(ls(p), l, mid);
	rs(p) = ++ idx; 
	Build(rs(p), mid + 1, r);
}

#undef ls
#undef rs
#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)

__inline__ void build(int p, int l, int r) {
	tr1[p].l = l, tr1[p].r = r;
	
	if(l == r) {
		return;
	}
	
	build(ls(p), l, mid);
	build(rs(p), mid + 1, r);
}

#undef mid
#define mid (tr1[p].l + tr1[p].r >> 1)

__inline__ void push_up(int p) {// 权值线段树维护最大值以及最大值个数。
	tr1[p].w = max(tr1[ls(p)].w, tr1[rs(p)].w);
	tr1[p].cnt = 0;
	
	if(tr1[ls(p)].w == tr1[p].w) {
		tr1[p].cnt += tr1[ls(p)].cnt;
	}
	
	if(tr1[rs(p)].w == tr1[p].w) {
		tr1[p].cnt += tr1[rs(p)].cnt;
	}
}

__inline__ void push_date(int p, int x, int k) {
	if(tr1[p].l == tr1[p].r) {
		tr1[p].cnt += k;
		
		if(tr1[p].cnt == 0) {
			tr1[p].w = 0;
		}
		else {
			tr1[p].w = x;
		}
		
		return;
	}
	
	if(x > mid) {
		push_date(rs(p), x, k);
	}
	else {
		push_date(ls(p), x, k);
	}
	
	push_up(p);
}

signed main() {      
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	cin >> n >> k >> m;
	
	for(int i = 1; i <= n; i ++) {
		cin >> a[i];
		pa[a[i]] = i;
	}
	
	for(int i = 1; i <= n; i ++) {
		cin >> b[i];
		pb[b[i]] = i;
	}
	
	for(int i = 1; i <= n; i ++) {
		int l = max(1ll, pb[i] - k + 1), r = min(n - k + 1, pb[i]), L = max(1ll, pa[i] - k + 1), R = min(n - k + 1, pa[i]);// 这里类似于差分一下。
		c[L].push_back({l, r, 1});
		c[R + 1].push_back({l, r, - 1});
	}
	
	int las = 0;
	Build(rot[0], 1, n);
	build(1, 1, n);
	
	for(int i = 1; i <= n - k + 1; i ++) {
		for(auto it : c[i]) {
			rot[i] = ++ idx;
			Push_Date(rot[i], las, 1, n, it.l, it.r, it.v);
			las = rot[i];
		}
		
		if(!c[i].size()) {
			rot[i] = rot[i - 1];
		}
		
		push_date(1, tr[rot[i]].mx, tr[rot[i]].cnt);
	}
	
	cout << tr1[1].w << ' ' << tr1[1].cnt << '\n';
	
	for(int i = 1; i <= m; i ++) {
		int t;
		cin >> t;
		
		if(t + 1 + k - 1 <= n) {// 右边那一列会被改变
			int l = max(1ll, pb[a[t + 1]] - k + 1), r = min(n - k + 1, pb[a[t + 1]]);
			las = rot[t + 1];
			push_date(1, tr[rot[t + 1]].mx, - tr[rot[t + 1]].cnt);
			rot[t + 1] = ++ idx;
			Push_Date(rot[t + 1], las, 1, n, l, r, -1);
			push_date(1, tr[rot[t + 1]].mx, tr[rot[t + 1]].cnt);
			
			l = max(1ll, pb[a[t]] - k + 1), r = min(n - k + 1, pb[a[t]]);
			las = rot[t + 1];
			push_date(1, tr[rot[t + 1]].mx, - tr[rot[t + 1]].cnt);
			rot[t + 1] = ++ idx;
			Push_Date(rot[t + 1], las, 1, n, l, r, 1);
			push_date(1, tr[rot[t + 1]].mx, tr[rot[t + 1]].cnt);
		}
		
		if(t - k + 1 >= 1) {// 左边那一列会被改变
			int l = max(1ll, pb[a[t + 1]] - k + 1), r = min(n - k + 1, pb[a[t + 1]]);
			las = rot[t - k + 1];
			push_date(1, tr[rot[t - k + 1]].mx, - tr[rot[t - k + 1]].cnt);
			rot[t - k + 1] = ++ idx;
			Push_Date(rot[t - k + 1], las, 1, n, l, r, 1);
			push_date(1, tr[rot[t - k + 1]].mx, tr[rot[t - k + 1]].cnt);
			
			l = max(1ll, pb[a[t]] - k + 1), r = min(n - k + 1, pb[a[t]]);
			las = rot[t - k + 1];
			push_date(1, tr[rot[t - k + 1]].mx, - tr[rot[t - k + 1]].cnt);
			rot[t - k + 1] = ++ idx;
			Push_Date(rot[t - k + 1], las, 1, n, l, r, - 1);
			push_date(1, tr[rot[t - k + 1]].mx, tr[rot[t - k + 1]].cnt);
		}
		
		swap(pa[a[t]], pa[a[t + 1]]);
		swap(a[t], a[t + 1]);
		cout << tr1[1].w << ' ' << tr1[1].cnt << '\n';
	}
	
	return 0;
}
```
