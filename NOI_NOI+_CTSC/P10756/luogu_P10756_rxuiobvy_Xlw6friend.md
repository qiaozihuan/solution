考虑将排列上的**每对数字**刻画到关于 $a$ 序列和 $b$ 序列的选择起点上，将这个二元对放在二维平面上。

容易发现这个选择起点是一段区间（要注意边界的判断），那么在二维平面上就是一个矩形。

接下来我们考虑对 $a$ 序列有一个相邻项交换的修改，这个显然对矩形在二维平面上的偏移量只有 $1$，并且 $b$ 序列的区间是不动的。

那么把 $a$ 序列的答案作为时间轴，$b$ 序列的答案用一个可持久化线段树维护。修改操作直接在某（两）个版本上维护区间加即可。
对于所有时间轴的版本，再开一个普通的线段树既可。

需要一个支持区间修改，维护最大值和最大值个数的可持久化线段树，实现时使用标记永久化感觉不错。

空间巨大，注意全局的答案要开 long long。

```cpp
#include<bits/stdc++.h>
using LL = long long;
using namespace std;

const int N = 1e5 + 5;
int n, k, q;
int a[N], b[N];
int pa[N], pb[N];
struct Line{
	int l, r, v;
};
vector<Line>E[N];
pair<int,int>A[N];
struct Node{
	int lc, rc, Max, siz, tag;
}tr[N << 8];
int tot, rt[N];
#define lc(x) tr[x].lc
#define rc(x) tr[x].rc
void Tag(int x,int v){
	tr[x].Max += v;
	tr[x].tag += v; 
}
void up(int x){
	int u = tr[lc(x)].Max, v = tr[rc(x)].Max;
	tr[x].siz = 0;
	int p = max(u, v);
	tr[x].Max = p + tr[x].tag;
	if(u == p) tr[x].siz += tr[lc(x)].siz;
	if(v == p) tr[x].siz += tr[rc(x)].siz;
}
void build(int &x,int l,int r){
	x = ++tot;
	tr[x].tag = tr[x].Max = 0;
	tr[x].siz = r - l + 1;
	if(l == r) return;
	int mid = (l + r) >> 1;
	build(lc(x), l, mid);
	build(rc(x), mid + 1, r);
}
void insert(int p,int &x,int l,int r,int ql,int qr,int v){
	tr[x = ++tot] = tr[p];
	if(ql <= l && r <= qr) return Tag(x, v);
	int mid = (l + r) >> 1;
	if(ql <= mid) insert(lc(p), lc(x), l, mid, ql, qr, v);
	if(qr > mid) insert(rc(p), rc(x), mid + 1, r, ql, qr, v);
	up(x);
}
int m;

struct Segment_Tree{
	int Max[N << 2];LL siz[N << 2];
	void up(int x){
		int u = Max[x << 1], v = Max[x << 1 | 1];
		siz[x] = 0;
		int p = max(u, v);
		Max[x] = p;
		if(u == p) siz[x] += siz[x << 1];
		if(v == p) siz[x] += siz[x << 1 | 1];
	}
	void modify(int x,int l,int r,int p,int v,int w){
		if(l == r) {Max[x] = v, siz[x] = w;	return;}
		int mid = (l + r) >> 1;
		if(p <= mid) modify(x << 1, l, mid, p, v, w);
		else modify(x << 1 | 1, mid + 1, r, p, v, w); 
		up(x);
	}
	void ans(){
		cout << Max[1] << ' ' << siz[1] << endl;
	}
}T;

void modify(int i){
	int l = A[i].first, r = A[i].second;
	int nl = max(1, pa[i] - k + 1);
	int nr = min(pa[i], n - k + 1);
	int L = max(1, pb[i] - k + 1);
	int R = min(pb[i], n - k + 1);
	if(nl == l + 1) insert(rt[l], rt[l], 1, m, L, R, -1), T.modify(1, 1, n, l, tr[rt[l]].Max, tr[rt[l]].siz);
	if(nl == l - 1) insert(rt[nl], rt[nl], 1, m, L, R, 1), T.modify(1, 1, n, nl, tr[rt[nl]].Max, tr[rt[nl]].siz);
	if(nr == r - 1) insert(rt[r], rt[r], 1, m, L, R, -1), T.modify(1, 1, n, r, tr[rt[r]].Max, tr[rt[r]].siz);
	if(nr == r + 1) insert(rt[nr], rt[nr], 1, m, L, R, 1), T.modify(1, 1, n, nr, tr[rt[nr]].Max, tr[rt[nr]].siz);
	A[i] = make_pair(nl, nr);
}

signed main(){
	//freopen("data.txt", "r", stdin);
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> k >> q;
	for(int i = 1; i <= n; i++){
		cin >> a[i]; pa[a[i]] = i;
	}
	for(int i = 1; i <= n; i++){
		cin >> b[i]; pb[b[i]] = i;
	}
	for(int i = 1; i <= n; i++){
		int l = max(1, pa[i] - k + 1);
		int r = min(pa[i], n - k + 1);
		A[i] = make_pair(l, r);
		int L = max(1, pb[i] - k + 1);
		int R = min(pb[i], n - k + 1);
		//cout << i << " : " << l << ' ' << r << ' ' << L << ' ' << R << endl;
		E[l].emplace_back((Line){L, R, 1});
		E[r + 1].emplace_back((Line){L, R, -1});
	}
	m = n - k + 1;
	build(rt[0], 1, m);
	for(int i = 1; i <= n; i++){
		rt[i] = rt[i - 1];
		for(auto it : E[i])insert(rt[i], rt[i], 1, m, it.l, it.r, it.v);
		T.modify(1, 1, n, i, tr[rt[i]].Max, tr[rt[i]].siz);
	}
	T.ans();
	
	while(q--){
		int t; cin >> t;
		swap(a[t], a[t + 1]);
		swap(pa[a[t]], pa[a[t + 1]]);
		modify(a[t]); modify(a[t + 1]);
		T.ans();
	}
	return 0;
}
```
