# P6021题解

## Des

给定一棵树，点有点权，标记一些点使得每个叶子到根节点的路径上都有一个点被标记，求标记点的最小权值和。点权可修改。$n\le 2\times 10^5$。

## Sol

DDP 板子题。可以先去看看 [P4719 【模板】"动态 DP"&动态树分治](https://www.luogu.com.cn/problem/P4719) 这道题。两题基本一致。

### Part 1

首先我们看看暴力要怎么做。

显然的，我们设 $f_x$ 表示 $x$ 子树内的答案。这个点要么选，要么不选，于是很显然有：
$$
f_x = \min\{a_x,\sum_{v\in son_u} f_v\}
$$
然后我们就有了 $O(n^2)$ 的暴力。

### Part 2

显然这道题应该使用动态 DP。

套路地，我们使用重链树剖。同样，套路地，我们把重儿子和轻儿子分开来看。我们设：
$$
g_x = \sum_{y\in lightson_x} f_y
$$
于是：
$$
f_x = \min\{a_x,g_x+f_{son_x}\}
$$
套路地，我们重定义矩阵乘法：
$$
C_{n\times l} = A_{n\times m}B_{m\times l}
$$
表示的是：
$$
c_{i,j} = \min_{k=1}^m a_{i,k}+b_{k,j}
$$
套路地，我们知道它有结合律。因此，我们希望一个点 $f_u$ 可以通过它的重儿子 $f_v$ 转移过来。但是这是一维的，我们不好写方阵，因此我们再加一维得到：
$$
\begin{bmatrix}f_u\\0\end{bmatrix} = A\begin{bmatrix}f_v\\0\end{bmatrix}
$$
这里不难写出矩阵 $A$：
$$
A = \begin{bmatrix}g_u&a_u\\\infty &0\end{bmatrix}
$$
然后我们维护重链的时候，只需要在链头的父亲上修改新的矩阵 $A$ 即可。

另外，叶子结点的矩阵应该是：$\begin{bmatrix}\infty & a_u \\ \infty & 0\end{bmatrix}$。

剩下的就是一些细节，这里给出我犯的两个错误：

- 每次修改 $C,x,y$ 是把 $x$ 加 $y$ 而非赋值。
- 不开 `long long` 见祖宗。

### Part 3

~~自认为马蜂良好~~。

```cpp
#include<cstdio>
#include<iostream>
#include<cstring>
#include<queue>
#include<stack>
#include<algorithm>
#include<map>
#include<iomanip>
#include<unordered_map>

#include<bitset>
#include<set>

#include<deque>
#include<cassert>
#include<cstdlib>
#include<cmath>
#include<ctime>
#include<vector>
#include<random>

#define fi first
#define se second
#define pb push_back
#define mk make_pair
#define DBG cerr << __LINE__ << ' ' << __FUNCTION__ << endl

#define DRE default_random_engine
#define UID uniform_int_distribution
#define y0 Y0
#define y1 Y1

#define int long long
#define pi acos(-1)
#define eps (1e-8)
#define endl '\n'
inline int max(int x,int y){ return x>y ? x : y; }
inline int min(int x,int y){ return x<y ? x : y; }

using namespace std;

const int INF = 0x3f3f3f3f;
typedef pair<int,int> PII;
typedef pair<int,PII> PIII;
const int N = 2e5 + 10;
const int M = 1e6 + 10;

int n, q, a[N], x, y;
char op;
vector<int> g[N];

struct matrix{
	int a[2][2];
	matrix(){ a[0][0] = a[0][1] = a[1][0] = a[1][1] = 0;}
}val[N];
matrix operator *(matrix x, matrix y){
	matrix ans;
	ans.a[0][0] = min(x.a[0][0] + y.a[0][0], x.a[0][1] + y.a[1][0]);
	ans.a[0][1] = min(x.a[0][0] + y.a[0][1], x.a[0][1] + y.a[1][1]);
	ans.a[1][0] = min(x.a[1][0] + y.a[0][0], x.a[1][1] + y.a[1][0]);
	ans.a[1][1] = min(x.a[1][0] + y.a[0][1], x.a[1][1] + y.a[1][1]);
	return ans;
}

int dfn[N], idx, son[N], siz[N], dep[N], fa[N], top[N], rk[N], ed[N];
int f[N], h[N];
void dfs1(int x,int fat){
	fa[x] = fat, dep[x] = dep[fat] + 1, siz[x] = 1;
	for(int y:g[x])
		if(y != fat){
			dfs1(y, x);
			siz[x] += siz[y];
			if(siz[y] > siz[son[x]])	son[x] = y;
		}
}
void dfs2(int x,int tp){
	top[x] = tp, dfn[x] = ++idx, rk[idx] = x;
	if(son[x])	dfs2(son[x], tp);
	for(int y:g[x])
		if(y != fa[x] && y != son[x])	dfs2(y, y), h[x] += f[y];
	if(g[x].size() == 1)	f[x] = a[x], h[x] = INF;
	else	f[x] = min(a[x], h[x] + f[son[x]]);
	val[x].a[0][0] = h[x], val[x].a[0][1] = a[x], val[x].a[1][0] = INF, val[x].a[1][1] = 0;
}

struct seg{
	matrix t[N<<2];
	void push_up(int p){ t[p] = t[p<<1] * t[p<<1|1]; }
	void build(int p,int l,int r){
		if(l == r)	return (void)(t[p] = val[rk[l]]);
		int mid = l+r>>1;
		build(p<<1, l, mid), build(p<<1|1, mid+1, r);
		push_up(p);
	}
	void update(int p,int l,int r,int x){
		if(l == r)	return (void)(t[p] = val[rk[x]]);
		int mid = l+r>>1;
		if(x <= mid)	update(p<<1, l, mid, x);
		else	update(p<<1|1, mid+1, r, x);
		push_up(p);
	}
	matrix query(int p,int l,int r,int left,int right){
		if(left <= l && r <= right)	return t[p];
		int mid = l+r>>1;
		matrix ls, rs;
		bool lls = false, rrs = false;
		if(left <= mid)	lls = true, ls = query(p<<1, l, mid, left, right);
		if(right > mid)	rrs = true, rs = query(p<<1|1, mid+1, r, left, right);
		if(!lls)	return rs;
		if(!rrs)	return ls;
		return ls * rs;
	}
}t;
int find_end(int x){ return ed[x] ? ed[x] : (son[x] ? ed[x] = find_end(son[x]) : x);}

void update(int x,int y){
	val[x].a[0][1] += y, a[x] += y;
	while(x){
		matrix bef = t.query(1, 1, n, dfn[top[x]], dfn[ed[x]]);
		t.update(1, 1, n, dfn[x]);
		matrix aft = t.query(1, 1, n, dfn[top[x]], dfn[ed[x]]);
		x = fa[top[x]];
		val[x].a[0][0] += min(aft.a[0][0], aft.a[0][1]) - min(bef.a[0][0], bef.a[0][1]);
	}
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;++i)	cin>>a[i];
	for(int i=1;i<n;++i)	cin>>x>>y, g[x].pb(y), g[y].pb(x);
	dfs1(1, 0), dfs2(1, 1);
	for(int i=1;i<=n;++i)	ed[i] = find_end(i);
	t.build(1, 1, n);
	cin>>q;
	while(q--){
		cin>>op;
		if(op == 'Q'){
			cin>>x;
			matrix ans = t.query(1, 1, n, dfn[x], dfn[ed[x]]);
			cout<<min(ans.a[0][0], ans.a[0][1])<<endl;
		}else{
			cin>>x>>y;
			update(x, y);
		}
	}
	return 0;
}
```
