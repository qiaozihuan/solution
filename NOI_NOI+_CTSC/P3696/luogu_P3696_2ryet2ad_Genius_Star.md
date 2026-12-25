时间不够了，未能场切。

### 思路：

这里用 $(A, B), (C, D)$ 来描述。

先不考虑修改，先找到存在完美匹配的条件。

建模考虑先对两边按 $B, D$ 分别排序，然后对于左边的 $B_i$，向右边 $D_j \ge B_i$ 的前缀中 $C_j = A_i$ 的连边。

先忽略 $C_j = A_i$ 连边的限制。

显然想到 Hall 定理，即 $|N(S)| \ge |S|$，而因为每次都是连右边的前缀，所以 $|N(S)|$ 最严的必然是一段前缀，那么枚举右边前缀长度 $|N(S)|$，只需要判定左边最大的合法 $|S|$ 是否满足 $|N(S)| \ge |S|$ 即可。

这样比较太抽象了，具体的，可以转化为将 $B, D$ 从大到小混合排序，将 $B$ 看作右括号 $-1$，将 $D$ 看作左括号 $1$，只要括号匹配则存在完美匹配（因为此时对于每个前缀和都 $\ge 0$ 说明 $|N(S)| \ge |S|$）。

于是可以判无解了；那加上颜色后怎么做？

考虑从左往右扫，对于每个右括号，找到它左边第一个同颜色的左括号，判定它们匹配后剩下的是否依旧合法即可，具体的，令 $s$ 为前缀和数组，那么只要 $\min_{i = l + 1}^{r - 1} s_i > 0$ 那么就合法，可以匹配 $(l, r)$，然后将 $l, r$ 对 $s$ 的贡献删掉。

显然可以使用线段树维护，时间复杂度为 $O(n \log n)$。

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
#define mkp(x, y) make_pair(x, y)
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef long long ll;
const int N = 4e5 + 10;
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
    int w, col;
    bool op;
    inline bool operator<(const Node&rhs)const{
        if(w ^ rhs.w)
          return w > rhs.w;
        return op > rhs.op;
    }
}A[N];
struct node{
    int l, r;
    int mn, tag;
}X[N << 2];
int n, ans, cnt;
int a[N], b[N], c[N], d[N], p[N];
stack<int> stk;
vector<int> S[N];
inline void pushup(int k){
    X[k].mn = min(X[k << 1].mn, X[k << 1 | 1].mn);
}
inline void add(int k, int v){
    X[k].mn += v;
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
    if(l == r)
      return ;
    int mid = (l + r) >> 1;
    build(k << 1, l, mid);
    build(k << 1 | 1, mid + 1, r);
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
inline int query(int k, int l, int r){
    if(X[k].l == l && r == X[k].r)
      return X[k].mn;
    push_down(k);
    int mid = (X[k].l + X[k].r) >> 1;
    if(r <= mid)
      return query(k << 1, l, r);
    else if(l > mid)
      return query(k << 1 | 1, l, r);
    else
      return min(query(k << 1, l, mid), query(k << 1 | 1, mid + 1, r));
}
int main(){
    // open("mvp.in", "mvp.out");
    n = read();
    for(int i = 1; i <= n; ++i)
      a[i] = read(), b[i] = read(), A[i] = {b[i], a[i], 0}, p[++cnt] = a[i];
    for(int i = 1; i <= n; ++i)
      c[i] = read(), d[i] = read(), A[n + i] = {d[i], c[i], 1}, p[++cnt] = c[i];
    sort(A + 1, A + n + n + 1);
    sort(p + 1, p + cnt + 1);
    cnt = unique(p + 1, p + cnt + 1) - (p + 1);
    for(int i = 1; i <= (n << 1); ++i){
        A[i].col = lower_bound(p + 1, p + cnt + 1, A[i].col) - p;
        if(A[i].op)
          stk.push(i);
        else{
            if(stk.empty()){
                puts("-1");
                return 0;
            }
            stk.pop();
        }
    }
    if(!stk.empty()){
        puts("-1");
        return 0;
    }
    int m = (n << 1);
    build(1, 1, m);
    for(int i = 1; i <= m; ++i)
      update(1, i, m, A[i].op ? 1 : -1);
    for(int i = 1; i <= m; ++i){
        // cerr << A[i].op << '\n';
        if(A[i].op)
          S[A[i].col].push_back(i);
        else{
            if(S[A[i].col].size()){
                int l = S[A[i].col].back(), r = i;
                if(l + 1 == r || query(1, l + 1, r - 1) > 0){
                    // cerr << l << ' ' << r << '\n';
                    S[A[i].col].pop_back();
                    update(1, l, m, -1);
                    update(1, r, m, 1);
                }
                else
                  ++ans;
            }
            else
              ++ans;
        }
    }
    write(ans);
    return 0;
}
```
