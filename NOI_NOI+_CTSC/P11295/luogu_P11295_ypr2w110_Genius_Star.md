**如果你不想写树剖，可以来看本篇题解。**

首先感谢 [@Hoks](https://www.luogu.com.cn/user/551100) 对我本题思路的启发。

### 思路：

首先考虑求出 $tim_i$ 表示第 $i$ 个池塘里的昆虫全部被抓走的时间，容易发现具有单调性，可以二分；现在问题变为查询 $1 \sim mid$ 的这些操作抓走了 $i$ 号池塘多少只昆虫。

注意到，对于一条由根节点出发的路径 $1 \to u$ 进行路径加，可以树上差分，直接在 $s_u \gets s_u+ 1$；则 $i$ 号点被增加的量就是其子树内所有 $s$ 的和。

故考虑使用主席树，每次单点加；二分的时候查询区间和即可，该部分的时间复杂度为 $O(N \log N \log M)$~~应该可以使用全局平衡二叉树优化至单 log。~~

对于询问，是一条由根节点出发的路径数颜色问题；对于第 $i$ 个点，还需要在 $tim_i + 1$ 这个时间将这个点的颜色清掉。

即现在的问题是：

- 单点删除。

- 由根节点出发的路径数颜色。

~~带修莫队就别想了~~使用树剖加上树套树也是三个 log 的，也是过不去的。

考虑令 $pre_u$ 表示 $u$ 的祖先中离它最近的，颜色相同的点；则询问相当于求 $1 \to u$ 中有多少点的 $pre_u$ 为 $0$。

然后注意到若 $pre_u$ 已经等于 $0$ 了，则它后面一直也是 $0$；故可以对 $u$ 的子树所有点的权值加 $1$；这样询问 $1 \to u$ 中 $pre_u = 0$ 的点的数量就是点 $u$ 的权值。

现在问题是如何快速找到所有 $pre_u = 0$ 的点。

考虑维护一个 $S_u$ 表示满足 $pre_v = u$ 的 $v$ 组成的集合。

设当且要删除点 $u$，考虑进行一个懒标记的处理：

- 若 $pre_u \ne 0$，则不管，只打上一个懒标记。

- 否则 $pre_u = 0$；因为将该点删除了，所以先要将 $u$ 的贡献清除（即子树减去 $1$）；然后进行搜索遍历 $S_u$ 的所有点 $v$：

  - 若 $v$ 已经打了懒标记（即它已经被删除），则 $S_v$ 的所有点的 $pre$ 也会是 $0$；继续向 $S_v$ 搜索。
 
  - 否则 $v$ 还没被删除，令 $pre_v = 0$，将其的贡献算上（子树加）即可。
 
因为每个点最多只会有一次其 $pre$ 值为 $0$ 的时刻，故这样均摊是 $O(N)$ 的；对于子树加，单点查等操作，使用线段树维护。

时间复杂度为 $O(N \log N \log M + (N + Q) \log N)$。

**注意是建立了 $q \le 2 \times 10^6$ 个大小为 $n \le 2 \times 10^5$ 的线段树，空间和平常不太相同，请谨慎开空间。**

### 完整代码：

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define Add(x,y) (x+y>=mod)?(x+y-mod):(x+y)
#define lowbit(x) x&(-x)
#define pi pair<ll,ll>
#define pii pair<ll,pair<ll,ll>>
#define iip pair<pair<ll,ll>,ll>
#define ppii pair<pair<ll,ll>,pair<ll,ll>>
#define fi first
#define se second
#define full(l,r,x) for(auto it = l; it != r; ++it) (*it)=x
#define Full(a) memset(a, 0, sizeof(a))
#define open(s1,s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define For(i,l,r) for(register int i = l; i <= r; ++i)
#define _For(i,l,r) for(register int i = r; i >= l; --i)
using namespace std;
using namespace __gnu_pbds;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 2e5 + 10, M = 2e6 + 10; 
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
int n, q, u, v, cnt;
int a[N], rt[M], tim[N], siz[N], dep[N], col[N], qr[M], dfn[N], pre[N], fa[N], id[N];
stack<int> S[N];
bool f[N];
vector<int> E[N], T[M];
inline void add(int u, int v){
	E[u].push_back(v);
	E[v].push_back(u);
}
inline void dfs(int u, int f){
	siz[u] = 1;
	pre[u] = (S[col[u]].empty() ? 0 : S[col[u]].top());
	dfn[u] = ++cnt;
	id[cnt] = u;
	S[col[u]].push(u);
	for(auto v : E[u]){
		if(v == f)
		  continue;
		fa[v] = u;
		dep[v] = dep[u] + 1;
		dfs(v, u);
		siz[u] += siz[v];
	}
	S[col[u]].pop();
}
namespace Seg{
	int cnt = 0;
	struct Node{
		int lson, rson;
		int sum;
	}X[N << 8];
	inline void newnode(int &k){
		X[++cnt] = X[k];
		k = cnt;
	} 
	inline void pushup(int k){
		X[k].sum = X[X[k].lson].sum + X[X[k].rson].sum;
	}
	inline void update(int &k, int l, int r, int i, int v){
		newnode(k);
		if(l == i && i == r){
			X[k].sum += v;
			return ;
		}
		int mid = (l + r) >> 1;
		if(i <= mid)
		  update(X[k].lson, l, mid, i, v);
		else
		  update(X[k].rson, mid + 1, r, i, v);
		pushup(k);
	}
	inline int query(int k, int l, int r, int ql, int qr){
		if(!k)
		  return 0;
		if(l == ql && qr == r)
		  return X[k].sum;
		int mid = (l + r) >> 1;
		if(qr <= mid)
		  return query(X[k].lson, l, mid, ql, qr);
		else if(ql > mid)
		  return query(X[k].rson, mid + 1, r, ql, qr);
		else
		  return query(X[k].lson, l, mid, ql, mid) + query(X[k].rson, mid + 1, r, mid + 1, qr);
	}
};
namespace Tree{
	int tag[N << 2];
	inline void update(int k, int l, int r, int ql, int qr, int v){
		if(ql <= l && r <= qr){
			tag[k] += v;
			return ;
		}
		int mid = (l + r) >> 1;
		if(ql <= mid)
		  update(k << 1, l, mid, ql, qr, v);
		if(qr > mid)
		  update(k << 1 | 1, mid + 1, r, ql, qr, v);
	}
	inline int query(int k, int l, int r, int i){
		int sum = tag[k];
		if(l == r)
		  return sum;
		int mid = (l + r) >> 1;
		if(i <= mid)
		  sum += query(k << 1, l, mid, i);
		else
		  sum += query(k << 1 | 1, mid + 1, r, i);
		return sum;
	}
};
inline void dfs(int u){
	while(!S[u].empty()){
		int v = S[u].top();
		S[u].pop();
		pre[v] = 0;
		if(!f[v])
		  Tree::update(1, 1, n, dfn[v], dfn[v] + siz[v] - 1, 1);
		else
		  dfs(v);
	}
}
inline void del(int u){
	f[u] = 1;
	if(!pre[u]){
		Tree::update(1, 1, n, dfn[u], dfn[u] + siz[u] - 1, -1);
		dfs(u);
	}
}
bool End;
int main(){
	n = read(), q = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read();
	for(int i = 1; i <= n; ++i)
	  col[i] = read();
	for(int i = 1; i <= q; ++i)
	  qr[i] = read();
	for(int i = 1; i < n; ++i){
		u = read(), v = read();
		add(u, v);
	}
	dfs(1, 1);
	for(int i = 1; i <= q; ++i){
		rt[i] = rt[i - 1];
		Seg::update(rt[i], 1, n, dfn[qr[i]], 1);
	}
	for(int i = 1; i <= n; ++i){
		tim[i] = q;
		int l = 0, r = q;
		while(l <= r){
			int mid = (l + r) >> 1;
			if(Seg::query(rt[mid], 1, n, dfn[i], dfn[i] + siz[i] - 1) >= a[i]){
				tim[i] = mid;
				r = mid - 1;
			}
			else
			  l = mid + 1;
		}
		T[tim[i] + 1].push_back(i);
	}
	for(int i = 1; i <= n; ++i){
		if(!pre[i])
		  Tree::update(1, 1, n, dfn[i], dfn[i] + siz[i] - 1, 1);
		else
		  S[pre[i]].push(i);
	}
	for(int i = 1; i <= q; ++i){
		for(auto u : T[i])
		  del(u);
		write(Tree::query(1, 1, n, dfn[qr[i]]));
		putchar(' ');
	}
//	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
