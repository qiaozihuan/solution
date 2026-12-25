### 思路：

[双倍经验。](https://www.luogu.com.cn/problem/P9990)

没有修改，考虑离线扫描线。

对于每个位置 $l$，维护 $[l, r]$ 中出现过的数的奇偶性，每次 $r \to r + 1$ 时，对于 $[pre_{a_{r + 1}} + 1, r + 1]$ 范围内的 $l$ 的奇偶性会发生变化；其中 $pre_x$ 表示上一个 $x$ 的位置。

对于询问 $[l, r]$，相当于扫到 $r$ 时，求 $[l, r]$ 的区间历史和。

则我们要支持区间异或 $1$，查询区间历史和；我们考虑对于一个区间，维护 $0, 1$ 的数量 $s_0, s_1$，和区间异或的懒标记 $tag$，以及这个区间的历史和 $hs$。

但是这还是不太够，还需要维护这个区间在操作序列中没有被反转了几次与被反转几次 $t_0, t_1$。

那么下传的时候，有：

$$hs \gets hs + t_{fa, 0} s_1 + t_{fa, 1} s_0$$

$$t_0 \gets t_0 + t_{fa, tag}$$

$$t_1 \gets t_1 + t_{fa, tag \oplus 1}$$

即看当前这个节点是处于翻转状态还是非翻转状态的。

时间复杂度为 $O(N \log N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define mkp(x, y) make_pair(x, y)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
typedef unsigned int uint;
bool Begin;
const int N = 1e6 + 10;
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
	int l, r;
	ll s0, s1, t0, t1;
	ll sum;
	bool tag;
}X[N << 2];
int n, m, l, r;
int a[N], pre[N];
ll ans[N];
vector<pair<int, int>> Q[N];
inline void pushup(int k){
	X[k].s0 = X[k << 1].s0 + X[k << 1 | 1].s0;
	X[k].s1 = X[k << 1].s1 + X[k << 1 | 1].s1; 
}
inline void add(int k, ll t0, ll t1){
	X[k].sum += 1ll * X[k].s1 * t0 + 1ll * X[k].s0 * t1;
	if(X[k].tag){
		X[k].t0 += t1;
		X[k].t1 += t0;
	} 
	else{
		X[k].t0 += t0;
		X[k].t1 += t1;
	}
}
inline void rev(int k){
	swap(X[k].s0, X[k].s1);
	X[k].tag ^= 1;
}
inline void push_down(int k){
	if(X[k].t0 || X[k].t1){
		add(k << 1, X[k].t0, X[k].t1);
		add(k << 1 | 1, X[k].t0, X[k].t1);
		X[k].t0 = X[k].t1 = 0;
	}
	if(X[k].tag){
		rev(k << 1);
		rev(k << 1 | 1);
		X[k].tag = 0;
	}
}
inline void build(int k, int l, int r){
	X[k].l = l, X[k].r = r;
	if(l == r){
		X[k].s0 = 1;
		return ;
	}
	int mid = (l + r) >> 1;
	build(k << 1, l, mid);
	build(k << 1 | 1, mid + 1, r);
	pushup(k);
}
inline void update(int k, int l, int r){
	if(X[k].l == l && r == X[k].r){
		rev(k);
		return ;
	}
	push_down(k);
	int mid = (X[k].l + X[k].r) >> 1;
	if(r <= mid)
	  update(k << 1, l, r);
	else if(l > mid)
	  update(k << 1 | 1, l, r);
	else{
		update(k << 1, l, mid);
		update(k << 1 | 1, mid + 1, r);
	}
	pushup(k);
}
inline ll query(int k, int l, int r){
	if(X[k].l == l && r == X[k].r)
	  return X[k].sum;
	push_down(k);
	int mid = (X[k].l + X[k].r) >> 1;
	if(r <= mid)
	  return query(k << 1, l, r);
	else if(l > mid)
	  return query(k << 1 | 1, l, r);
	else
	  return query(k << 1, l, mid) + query(k << 1 | 1, mid + 1, r);
}
bool End;
int main(){
	n = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read();
	build(1, 1, n);
	m = read();
	for(int i = 1; i <= m; ++i){
		l = read(), r = read();
		Q[r].push_back({l, i});
	}
	for(int i = 1; i <= n; ++i){
		update(1, pre[a[i]] + 1, i);
		add(1, 1, 0);
		for(auto t : Q[i])
		  ans[t.se] = query(1, t.fi, i);
		pre[a[i]] = i;
	}
	for(int i = 1; i <= m; ++i){
		write(ans[i]);
		putchar('\n');
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
