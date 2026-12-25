# P6573 [BalticOI 2017] Toll

## Des

$n$ 个点 $m$ 条边的有向图，每条边形如 $(x,y,z)$ 表示 $x\to y$ 且权值为 $z$，$q$ 次询问 $(x,y)$ 的最短路。其中每条边保证 $\frac{x}{k} +1 = \frac{y}{k}$。

## Sol

考虑将点每 $k$ 个分成一块，那么就只能够从第 $i$ 块到第 $i+1$ 块的路径。

而我们又知道最短路是可以用传递闭包转移的。

这里的 $k$ 很小，正好适合我们从 $i$ 转移到 $i+1$ 块。

因此，对于一条路径 $(x,y,k)$，我们在 $\frac{x}{k}\to \frac{y}{k}$ 的转移矩阵上设置 $a_{x\bmod k,y\bmod k} = z$，那么答案就是：
$$
(\prod_{i=\frac{x}{k}}^{\frac{y}{k}-1} A_i)_{x\bmod k,y\bmod k}
$$
然后区间的矩阵乘法使用线段树即可。

代码也十分好写，矩阵类加上线段树即可。

```cpp
const int INF = 0x3f3f3f3f;
typedef pair<int,int> PII;
typedef pair<int,PII> PIII;
const int N = 5e4 + 10;
const int MOD = 998244353;
inline int min(int x,int y){ return x < y ? x : y; }
inline int max(int x,int y){ return x < y ? y : x; }

struct matrix{
	int a[5][5], n, m;
	matrix(){ n = m = -1; memset(a, 0x3f, sizeof(a)); }
	matrix(int _n, int _m) : n(_n), m(_m) { memset(a, 0x3f ,sizeof(a)); }
	inline void E(int _n){ n = m = _n; for(int i=0;i<n;++i) for(int j=0;j<n;++j) a[i][j] = (i == j) ? 0 : INF; }
}t[N<<2], mat[N];

matrix operator *(const matrix &x, const matrix &y){
	matrix ans(x.n, y.m);
	if(x.m != y.n)	return matrix();
	for(int i=0;i<x.n;++i)
		for(int j=0;j<y.m;++j)
			for(int k=0;k<x.m;++k)
				ans.a[i][j] = min(ans.a[i][j], x.a[i][k] + y.a[k][j]);
	return ans;
}

int n, k, m, q;
void build(int p,int l,int r){
	if(l == r)	return t[p] = mat[l], void();
	int mid = l+r>>1;
	build(p<<1, l, mid), build(p<<1|1, mid+1, r);
	t[p] = t[p<<1] * t[p<<1|1];
}
matrix query(int p,int l,int r,int left,int right){
	if(left <= l && r <= right)	return t[p];
	int mid = l+r>>1;
	matrix ls(k, k), rs(k, k); ls.E(k), rs.E(k);
	if(left <= mid)	ls = query(p<<1, l, mid, left, right);
	if(right > mid)	rs = query(p<<1|1, mid+1, r, left, right);
	return ls * rs;
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin>>k>>n>>m>>q;
	for(int i=1,x,y,z;i<=m;++i){
		cin>>x>>y>>z;
		mat[x/k].a[x%k][y%k] = z;
	}
	for(int i=0;i<=n/k;++i)	mat[i].n = mat[i].m = k;//, mat[i].print();
	build(1, 0, n/k);
	while(q--){
		int x, y; cin>>x>>y;
		if(x == y){ cout<<0<<endl; continue; }
		if(x / k == y / k){ cout<<-1<<endl; continue; }
		matrix tmp = query(1, 0, n/k, x/k, y/k-1);
		if(tmp.a[x%k][y%k] == INF)	cout<<-1<<endl;
		else	cout<<tmp.a[x%k][y%k]<<endl;
	}
	return 0;
}
```
