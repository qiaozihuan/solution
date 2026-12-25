### 思路：

考虑一个 $u$ 子树是 BST 的充分条件是什么：

- 对于 $u$ 子树内的任意一个点 $v$，$v$ 子树都是 BST。

- $a_u$ 大于等于左子树内的任意一个点，即大于等于左子树内最大值。

- $a_u$ 小于等于右子树内的任意一个点，即小于等于左子树内最小值。

动态维护子树最大值是 hard 的~~至少对于我这个数据结构蒟蒻来说~~。

考虑在条件 $1$ 满足的情况下（即子树内所有子树均为 SBT），故左子树的最大值的位置是左儿子右链底端，右子树的最小值的位置是右儿子左链底端；设起分别为 $L_u, R_u$。

故设 $u$ 是好的当且仅当 $a_{L_u} \le a_u \le a_{R_u}$；一个子树 BST 当且仅当子树内所有点都是好的。

故我们考虑维护每个点是否**不是好的**，即维护区间**不是好的**的点的个数；则一个子树是是好的需要满足**不是好的**的点的个数为 $0$。

那么相当于查询全局 $0$ 的个数（也即最小值的个数），需要维护到根节点的路径加，全局最小值出现次数；使用树链剖分即可。

时间复杂度为 $O(N \log^2 N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define Add(x, y) (x + y >= mod) ? (x + y - mod) : (x + y)
#define lowbit(x) x & (-x)
#define pi pair<ll, ll>
#define pii pair<ll, pair<ll, ll>>
#define iip pair<pair<ll, ll>, ll>
#define ppii pair<pair<ll, ll>, pair<ll, ll>>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define full(l, r, x) for(auto it = l; it != r; ++it) (*it) = x
#define Full(a) memset(a, 0, sizeof(a))
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define For(i, l, r) for(register int i = l; i <= r; ++i)
#define _For(i, l, r) for(register int i = r; i >= l; --i)
using namespace std;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 2e5 + 10;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
int n, q, x, y;
int a[N], L[N], R[N];
int lson[N], rson[N];
vector<int> E[N], G[N];
inline bool check(int x){
	return (a[L[x]] <= a[x]) && (a[x] <= a[R[x]]);
}
inline void add(int u, int v){
	E[u].push_back(v);
}
namespace Tree{
	int cnt = 0;
	int id[N], dfn[N], top[N], siz[N], dep[N], son[N], fa[N];
	inline void dfs1(int u, int f){
		siz[u] = 1;
		for(auto v : E[u]){
			if(v == f)
			  continue;
			fa[v] = u;
			dep[v] = dep[u] + 1;
			dfs1(v, u);
			siz[u] += siz[v];
			if(siz[v] > siz[son[u]])
			  son[u] = v;
		}
	}
	inline void dfs2(int u, int k){
		++cnt;
		dfn[u] = cnt;
		id[cnt] = u;
		top[u] = k;
		if(!son[u])
		  return ;
		dfs2(son[u], k);
		for(auto v : E[u]){
			if(v == son[u] || v == fa[u])
			  continue;
			dfs2(v, v);
		}
	}
	namespace Seg{
		struct Node{
			int l, r;
			int Min;
			int sum;
			int tag;
		}X[N << 2];
		inline void pushup(int k){
			X[k].sum = 0;
			X[k].Min = min(X[k << 1].Min, X[k << 1 | 1].Min);
			if(X[k].Min == X[k << 1].Min)
			  X[k].sum += X[k << 1].sum;
			if(X[k].Min == X[k << 1 | 1].Min)
			  X[k].sum += X[k << 1 | 1].sum;
		}
		inline void add(int k, int v){
			X[k].Min += v;
			X[k].tag += v;
		}
		inline void push_down(int k){
			if(X[k].tag){
				add(k << 1, X[k].tag);
				add(k << 1 | 1, X[k].tag);
				X[k].tag = 0;
			}
		}
		inline void build(int k, int l, int r){
			X[k].l = l, X[k].r = r;
			if(l == r){
				X[k].sum = 1;
				return ;
			}
			int mid = (l + r) >> 1;
			build(k << 1, l, mid);
			build(k << 1 | 1, mid + 1, r);
			pushup(k);
		}
		inline void update(int k, int l, int r, int v){
			if(X[k].l == l && r == X[k].r){
				add(k, v);
				return ;
			}
			push_down(k);
			int mid = (X[k].l + X[k].r) >> 1;
			if(r <= mid)
			  update(k << 1, l, r, v);
			else if(l > mid)
			  update(k << 1 | 1, l, r, v);
			else{
				update(k << 1, l, mid, v);
				update(k << 1 | 1, mid + 1, r, v);
			}
			pushup(k);
		}
	};
	inline void update(int x, int y, int v){
		while(top[x] != top[y]){
			if(dep[top[x]] < dep[top[y]])
			  swap(x, y);
			Seg::update(1, dfn[top[x]], dfn[x], v);
			x = fa[top[x]];
		}
		if(dep[x] > dep[y])
		  swap(x, y);
		Seg::update(1, dfn[x], dfn[y], v);
	}
	inline void init(int rt = 1){
		dfs1(rt, rt);
		dfs2(rt, rt);
		Seg::build(1, 1, n);
	}
	inline int get(){
		if(Seg::X[1].Min)
		  return 0;
		return Seg::X[1].sum;
	}
};
bool End;
int main(){
	n = read(), q = read();
	for(int i = 1; i <= n; ++i){
		lson[i] = read(), rson[i] = read();
		if(lson[i])
		  add(i, lson[i]);
		if(rson[i])
		  add(i, rson[i]);
	}
	for(int i = 1; i <= n; ++i)
	  a[i] = read();
	a[n + 1] = 1e9;
	for(int i = 1; i <= n; ++i){
		x = lson[i];
		while(rson[x])
		  x = rson[x];
		L[i] = x;
		x = rson[i];
		while(lson[x])
		  x = lson[x];
		if(!x)
		  x = n + 1;
		R[i] = x;
		G[L[i]].push_back(i);
		G[R[i]].push_back(i);
	}
	Tree::init();
	for(int i = 1; i <= n; ++i)
	  if(!check(i))
	    Tree::update(1, i, 1);
	while(q--){
		x = read(), y = read();
		if(check(x))
		  Tree::update(1, x, 1);
		for(auto v : G[x])
		  if(check(v))
		    Tree::update(1, v, 1);
		a[x] = y;
		if(check(x))
		  Tree::update(1, x, -1);
		for(auto v : G[x])
		  if(check(v))
		    Tree::update(1, v, -1);	
		write(Tree::get());
		putchar('\n');
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
