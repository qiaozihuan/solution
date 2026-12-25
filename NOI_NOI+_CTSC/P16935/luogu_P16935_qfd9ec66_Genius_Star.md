奶龙题。

### 题意：

给定长度为 $n$ 的整数序列 $a_1, a_2, \dots, a_n$，以及 $q$ 个询问。每个询问给出 $l, r$，考虑区间 $[l, r]$，其长度为 $m = r-l+1$。  
对于 $i = 1, 2, \dots, m$，定义 $T_i = \sum_{j=l}^{r} [a_{j} \ge i]$（即区间中数值不小于 $i$ 的元素个数）。  
该询问的答案为 $\displaystyle E(S) = \sum_{i=1}^{m} i \cdot T_i^2$，输出对 $10^9+7$ 取模的结果。

### 思路：

一眼莫队。

我们要支持：

- 新加一个数 $a_x$ 时，是将 $T$ 中区间 $[1, a_x]$ 增加 $1$；减去一个 $a_x$ 数时，是将 $T$ 中区间 $[1, a_x]$ 减去 $1$。

- 查询是查询一段长度为 $m$ 的前缀的 $\sum_{i = 1}^m i \cdot T_i^2$ 的贡献。

发现 $n, q$ 才 $10^5$，直接上线段树即可，你发现需要维护：

$$\begin{aligned} \Delta &= \sum_{i = l}^r i \cdot ((T_i + v)^2 - T_i^2) \\ &= v \sum_{i = l}^r i \cdot (2T_i + v) \\ &= v^2 \sum_{i = l}^r i + 2v \sum_{i = l}^r i a_i\end{aligned}$$

即对于每个区间维护下加的标记 $v$，答案 $\sum i T_i^2$ 与 $\sum i T_i$ 即可。

时间复杂度为 $O(n \sqrt n \log n)$。

轻微卡常。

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
typedef unsigned int uint;
typedef unsigned long long ull;
typedef long long ll;
#define re register
const int N = 1e5 + 10, mod = 1e9 + 7;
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
inline int add(re int x, re int y){
    return (x + y >= mod) ? (x + y - mod) : (x + y);
}
inline void getadd(re int &x, re int y){
    x = (x + y >= mod) ? (x + y - mod) : (x + y);
}
int n, q, l, r, t;
int a[N], A[N], ans[N];
struct Ques{
    int l, r, id;
    inline bool operator<(const Ques&rhs)const{
        if(A[l] ^ A[rhs.l])
          return A[l] < A[rhs.l];
        if(A[l] & 1)
          return r < rhs.r;
        return r > rhs.r;
    }
}Q[N];
struct Node{
    int l, r;
    int sum, ans, data, tag;
}X[N << 2];
inline void pushup(re int k){
    if(!X[k].sum)
      X[k].sum = add(X[k << 1].sum, X[k << 1 | 1].sum);
    X[k].ans = add(X[k << 1].ans, X[k << 1 | 1].ans);
    X[k].data = add(X[k << 1].data, X[k << 1 | 1].data);
}
inline void pluss(re int k, re int v){
    getadd(X[k].ans, add(1ll * v * v % mod * X[k].sum % mod, 2ll * v % mod * X[k].data % mod));
    getadd(X[k].data, 1ll * v * X[k].sum % mod);
    getadd(X[k].tag, v);
}
inline void push_down(re int k){
    if(X[k].tag){
        pluss(k << 1, X[k].tag);
        pluss(k << 1 | 1, X[k].tag);
        X[k].tag = 0;
    }
}
inline void build(re int k, re int l, re int r){
    X[k].l = l, X[k].r = r;
    if(l == r){
        X[k].sum = l;
        return ;
    }
    re int mid = (l + r) >> 1;
    build(k << 1, l, mid);
    build(k << 1 | 1, mid + 1, r);
    pushup(k);
}
inline void update(re int k, re int l, re int r, re int v){
    if(X[k].l == l && r == X[k].r){
        pluss(k, v < 0 ? mod - 1 : 1);
        return ;
    }
    push_down(k);
    re int mid = (X[k].l + X[k].r) >> 1;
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
inline int ask(re int k, re int l, re int r, re int s){
    if(X[k].l == l && r == X[k].r)
      return add(X[k].ans, add(1ll * s * s % mod * X[k].sum % mod, 2ll * s % mod * X[k].data % mod));
    getadd(s, X[k].tag);
    re int mid = (X[k].l + X[k].r) >> 1;
    if(r <= mid)
      return ask(k << 1, l, r, s);
    else if(l > mid)
      return ask(k << 1 | 1, l, r, s);
    else
      return add(ask(k << 1, l, mid, s), ask(k << 1 | 1, mid + 1, r, s));
}
int main(){
    n = read(), q = read(), t = sqrt(n);
    for(re int i = 1; i <= n; ++i)
      a[i] = min((int)read(), n), A[i] = (i - 1) / t + 1;
    for(re int i = 1; i <= q; ++i)
      Q[i] = {(int)read(), (int)read(), i};
    sort(Q + 1, Q + q + 1);
    l = 1, r = 0;
    build(1, 1, n);
    for(re int i = 1; i <= q; ++i){
        while(r < Q[i].r)
          update(1, 1, a[++r], 1);
        while(l < Q[i].l)
          update(1, 1, a[l++], -1);
        while(l > Q[i].l)
          update(1, 1, a[--l], 1);
        while(r > Q[i].r)
          update(1, 1, a[r--], -1);
        ans[Q[i].id] = ask(1, 1, Q[i].r - Q[i].l + 1, 0);
    }
    for(int i = 1; i <= q; ++i){
        write(ans[i]);
        putchar('\n');
    }
    return 0;  
}
```
