### 思路：

首先考虑树形 dp，定义 $dp_{i, j}$ 表示 $i \to fa_i$ 这条边在第 $j$ 天恰好剪掉的最大贡献；然后设 $w(u, i)$ 表示在第 $i$ 天剪掉 $u \to fa_u$ 这条边可以得到的贡献。

这里我们考虑下怎么减最优，若有两个果实在同一天成熟，我们可以先减更深的，再减浅的；所以存在一种最优方案，使得每次只收获一个果实。

故我们有状态转移：

$$dp_{u, i} = w(u, i) + \sum_{v \in son_u} f_{v, i}$$

这里 $f_v$ 是 $dp_v$ 的前缀 $\max$ 数组；显然如果子树内减的时间是 $>i$ 的那么不会造成贡献（因为在 $i$ 时刻减 $u \to fa_u$ 后 $u$ 子树已经掉下来）。

考虑优化，注意到我们减的时刻如果没有任何果实，那么不如不减，所以一个子树 $u$ 减的本质不同时间的状态数 $O(siz_u)$ 的，故可以线段树合并。

考虑直接转移到 $f_{u, i}$ 上去，我们有：

$$\begin{aligned} f_{u, i} &= \max\limits_{j = 1}^i \left( w(u, j) + \sum_{v \in son_u} f_{v, j}\right) \\ &= \max \left( \sum_{v \in son_u} f_{v, i}, [i \ge d_u] \left( w_u + \sum_{v \in son_u} f_{v, d_u} \right) \right)\end{aligned}$$

故先合并，然后将 $[d_u, k]$ 对一个定值取 $\max$，直接打加法与 $\max$ 肯定会炸。

考虑维护区间 $\min, \max$ 即可判断是否相同即可，加法标记我们只需要保证是打在一个相同的段中即可。

这是因为由于任意时刻时一个 $f_u$ 中全部相同的段数是 $O(siz_u)$ 的，故区间取 $\max$ 时我们可以直接去找需要取 $\max$ 的段复杂度就是正确的。 

时间复杂度为 $O(N \log N)$。

[**link**](https://www.luogu.com.cn/record/213054005)

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define add(x, y) ((x + y >= mod) ? (x + y - mod) : (x + y))
#define dec(x, y) ((x - y < 0) ? (x - y + mod) : (x - y))
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 1e5 + 10;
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
struct Node{
	int lson, rson;
	ll Max, Min, tag;
}X[N << 5];
ll ans;
int n, m, k, cnt;
int rt[N], a[N], h[N], fa[N];
vector<int> E[N];
inline int newnode(){
	++cnt;
	return cnt;
}
inline void pushup(int k){
	X[k].Max = max(X[X[k].lson].Max, X[X[k].rson].Max);
	X[k].Min = min(X[X[k].lson].Min, X[X[k].rson].Min);
}
inline void upd(int k, ll v){
	if(!k)
	  return ;
	X[k].Max += v, X[k].Min += v, X[k].tag += v;
}
inline void push_down(int k){
	if(X[k].tag){
		upd(X[k].lson, X[k].tag);
		upd(X[k].rson, X[k].tag);
		X[k].tag = 0;
	}
}
inline bool check(int k){
	return X[k].Min == X[k].Max;
} 
inline ll ask(int k, int l, int r, int i){
	if(check(k))
	  return X[k].Max;
	push_down(k);
	int mid = (l + r) >> 1;
	if(i <= mid)
	  return ask(X[k].lson, l, mid, i);
	else
	  return ask(X[k].rson, mid + 1, r, i);
}
inline int merge(int x, int y){
	if(!x || !y)
	  return x + y;
	if(check(x)){
		upd(y, X[x].Max);
		return y;
	}
	if(check(y)){
		upd(x, X[y].Max);
		return x;
	}
	push_down(x), push_down(y);
	X[x].lson = merge(X[x].lson, X[y].lson);
	X[x].rson = merge(X[x].rson, X[y].rson);
	pushup(x);
	return x; 
}
inline void getnew(int k){
	if(!check(k))
	  return ;
	int ls = newnode(), rs = newnode();
	X[k].lson = ls, X[k].rson = rs;
	X[ls].Max = X[rs].Max = X[ls].Min = X[rs].Min = X[k].Max;
}
inline void update(int k, int l, int r, int ql, int qr, ll v){
	if(X[k].Min >= v)
	  return ;
	if(l == ql && qr == r && X[k].Max <= v){
		X[k].Min = X[k].Max = v;
		X[k].tag = 0;
		return ;
	}
	push_down(k);
	getnew(k);
	int mid = (l + r) >> 1;
	if(qr <= mid)
	  update(X[k].lson, l, mid, ql, qr, v);
	else if(ql > mid)
	  update(X[k].rson, mid + 1, r, ql, qr, v);
	else{
		update(X[k].lson, l, mid, ql, mid, v);
		update(X[k].rson, mid + 1, r, mid + 1, qr, v);
	}
	pushup(k);
}
inline void dfs(int u){
	rt[u] = newnode();
	for(auto v : E[u]){
		if(v == fa[u])
		  continue;
		dfs(v);
		rt[u] = merge(rt[u], rt[v]);
	}
	if(a[u])
	  update(rt[u], 1, k, a[u], k, h[u] + ask(rt[u], 1, k, a[u]));
}
bool End;
int main(){
	n = read(), m = read(), k = read();
	for(int i = 2; i <= n; ++i){
		fa[i] = read();
		E[fa[i]].push_back(i);
	}
	while(m--){
		int v = read(), d = read(), w = read();
		a[v] = d, h[v] = w;
	}
	dfs(1);
	write(X[rt[1]].Max);
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
