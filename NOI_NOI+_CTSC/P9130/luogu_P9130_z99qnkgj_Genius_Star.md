奶龙题。

### 思路：

考虑先不管值域那么大，先用线段树维护每天是否有草吃，以及只考虑当前区间内放置的干草的情况下剩下的数量。

考虑合并两个区间 $[l, mid], [mid + 1, r]$，那么 $[l, r]$ 首先剩下的干草数是右区间剩下的干草数，接下来考虑左区间的剩下的干草造成的影响。

若左区间剩下了 $num$ 个干草，那么在右边新增的贡献应该是右边没有吃干草的那些天中的前 $num$ 个：

- 如果 $num$ 比右区间没有吃干草的天数都要大，那么右区间一定全部都吃满了，将剩下的干草加在 $[l, r]$ 剩下的干草上。

- 否则考虑线段树单侧递归，定义 $f(x, l, r)$ 表示从左侧进入了 $x$ 个干草到 $[l, r]$ 中后的贡献：

  - 若左区间 $[l, mid]$ 空的天数 $L_{num} < x$，那么 $[l, mid]$ 一定是吃满了的，记得还要加上左区间剩下的干草数量，即去右区间算 $f(x - L_{num} + L_{rest}, mid + 1, r)$。
 
  - 否则 $L_{num} \ge x$，影响的只是左区间，右区间贡献不变，那么计算 $f(x, l, mid)$ 加上**之前**左区间对右区间的贡献 $U_{lr}$ 即可。

这样每个线段树结点只需要维护：

- 只考虑这个区间时的答案 $ans$。

- 只考虑这个区间时空的天数 $num$。

- 只考虑这个区间后剩下的干草数 $rest$。

- 在合并它的左右区间时左对右的贡献 $lr$，可以看作 $f(L_{rest}, mid + 1, r)$。

值域很大，动态开点即可，时间复杂度是 $O(n \log^2 n)$ 的，可以轻松通过。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 1e5 + 10, mod = 1e9 + 7, inv2 = (mod + 1) >> 1;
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
inline void getadd(int &x, int y){
    x = (x + y >= mod) ? (x + y - mod) : (x + y);
}
inline int add(int x, int y){
    return (x + y >= mod) ? (x + y - mod) : (x + y);
}
inline void getdec(int &x, int y){
    x = (x < y) ? (x - y + mod) : (x - y);
}
inline int dec(int x, int y){
    return (x < y) ? (x - y + mod) : (x - y);
}
inline int Sum(ll l, ll r){
    l %= mod, r %= mod;
    return 1ll * add(l, r) * dec(r + 1, l) % mod * inv2 % mod;
}
int q, rt, cnt;
ll x, y;
struct Node{
    int lson, rson;
    ll num, rest;
    int ans, lr;
}X[N << 6];
inline ll getempty(int k, ll l, ll r){
    return r - l + 1 - X[k].num;
}
inline int f(int k, ll l, ll r, ll x){
    if(l == r)
      return x ? (l % mod) : X[k].ans;
    ll mid = (l + r) >> 1ll;
    if(getempty(X[k].lson, l, mid) >= x)
      return add(f(X[k].lson, l, mid, x), X[k].lr);
    else
      return add(Sum(l, mid), f(X[k].rson, mid + 1, r, x - getempty(X[k].lson, l, mid) + X[X[k].lson].rest));
}
inline void pushup(int k, ll l, ll r){
    ll mid = (l + r) >> 1ll;
    X[k].num = X[X[k].lson].num + min(r - mid, X[X[k].rson].num + X[X[k].lson].rest);
    X[k].rest = X[X[k].rson].rest + max(0ll, X[X[k].lson].rest - getempty(X[k].rson, mid + 1, r));
    X[k].lr = f(X[k].rson, mid + 1, r, X[X[k].lson].rest);
    X[k].ans = add(X[X[k].lson].ans, X[k].lr);
}
inline void update(int &k, ll l, ll r, ll i, ll v){
    if(!k)
      k = ++cnt;
    if(l == r){
        if(v){
            X[k].ans = i % mod;
            X[k].num = 1;
            X[k].rest = v - 1;
        }
        else
          X[k].ans = X[k].num = X[k].rest = 0;
        return ;
    }
    ll mid = (l + r) >> 1;
    if(i <= mid)
      update(X[k].lson, l, mid, i, v);
    else
      update(X[k].rson, mid + 1, r, i, v);
    pushup(k, l, r);
    // cerr << k << ' ' << l << ' ' << r << ' ' << X[k].ans << ' ' << X[k].num << ' ' << X[k].rest << ' ' << X[k].lr << '\n';
}
int main(){
	// freopen("A.in", "r", stdin);
    q = read();
    while(q--){
        x = read(), y = read();
        update(rt, 1, 2e14, x, y);
        write(X[rt].ans);
        putchar('\n');
    }
    return 0;
}
```
