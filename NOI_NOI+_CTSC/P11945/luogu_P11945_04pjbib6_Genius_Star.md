lxl 上课假了的题，当然得来写一下。

### 思路：

考虑扫描线，每个位置维护个集合表示覆盖了这个点的矩形编号，扫到矩形 $i$ 的左端点时在 $[l, r]$ 中把 $i$ 插入进去，扫到右端点时在 $[l, r]$ 中把 $i$ 删掉。

连边时，显然需要把 $i$ 和 $[l, r]$ 中所有集合的并连边，复杂度显然爆炸；但是你发现只需要维护连通性，于是一个位置 $x$ 只需要一个代表元 $id_x$ 出来，将 $i$ 和 $id_x$ 合并即可，显然这样连通性是正确的。

于是你发现需要支持某个 $i$ 与区间中所有 $id$ 连边，然后区间 $[l, r]$ 赋值为这个 $i$，容易想到朵莉树维护连续段之后显然只会合并线性次。

但是你会发现扫到右端点时吗，这样不太支持删除，因为删了之后可能要换一个代表元，也不好保持颜色段均摊的性质。

那怎么办？考虑不真的删除，但是判定一下当前连续段 $[l, r]$ 是否与前面矩形真的相交，如果真的相交，就与代表元 $id$ 合并，否则不。

正确性为什么是正确的呢？

- 如果当前连续段的代表元 $id$ 还没被删，则确实与当前矩形有交，合并是正确的。

- 否则这个连续段的代表元 $id$ 已经被删了，$id$ 矩形与 $i$ 是不交的，但是这个连续段和前面的某个矩形有交，那么显然前面的这个矩形一定也与 $id$ 有交，所以合并 $id, i$ 是正确的。

于是使用珂朵莉树维护颜色段，线段树支持区间加减支持快速查询一个区间是否与前面有交（区间和非 $0$），并查集维护合并即可。

时间复杂度为 $O(n \log n)$。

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
int n, c1, c2, cnt;
bool vis[N];
int hx[N], hy[N], id[N], fa[N];
vector<int> In[N], Del[N];
struct Node{
	int l, r;
	mutable int id;
	bool operator<(const Node&rhs)const{
		return l < rhs.l;
	}
};
set<Node> S;
inline int getfa(int u){
    if(u != fa[u])
      return fa[u] = getfa(fa[u]);
    return fa[u];
}
inline void merge(int u, int v){
    if(!v)
      return ;
    u = getfa(u), v = getfa(v);
    if(u == v)
      return ;
    fa[u] = v;
}
namespace Seg{
    #define len(k) (X[k].r - X[k].l + 1)
    struct Node{
        int l, r;
        int tag;
        ll sum;
    }X[N << 2];
    inline void pushup(int k){
        X[k].sum = X[k << 1].sum + X[k << 1 | 1].sum;
    }
    inline void add(int k, int v){
        X[k].sum += 1ll * v * len(k);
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
        else
          update(k << 1, l, mid, v), update(k << 1 | 1, mid + 1, r, v);
        pushup(k);
    }
    inline ll ask(int k, int l, int r){
        if(X[k].l == l && r == X[k].r)
          return X[k].sum;
        push_down(k);
        int mid = (X[k].l + X[k].r) >> 1;
        if(r <= mid)
          return ask(k << 1, l, r);
        else if(l > mid)
          return ask(k << 1 | 1, l, r);
        else
          return ask(k << 1, l, mid) + ask(k << 1 | 1, mid + 1, r);
    }
}
inline void split(int l, int r){
    auto it = --S.upper_bound({l, l, -1});
    if((*it).l != l){
        auto t = *it;
        S.erase(it);
        S.insert({t.l, l - 1, t.id});
        S.insert({l, t.r, t.id});
    }
    it = --S.upper_bound({r, r, -1});
    if((*it).r != r){
        auto t = *it;
        S.erase(it);
        S.insert({t.l, r, t.id});
        S.insert({r + 1, t.r, t.id});
    }
}
inline void assign(int l, int r, int v){
    split(l, r);
    auto itl = S.lower_bound({l, l, -1}), itr = S.upper_bound({r, r, -1});
    for(auto it = itl; it != itr; ++it)
      if(Seg::ask(1, (*it).l, (*it).r) > 0)
        merge(v, (*it).id); 
    S.erase(itl, itr);
    S.insert({l, r, v});
}
vector<int> find_union(int _n, vector<int> A, vector<int> B, vector<int> C,
vector<int> D){
    n = _n;
    for(int i = 0; i < n; ++i){
        hx[++c1] = A[i], hx[++c1] = C[i];
        hy[++c2] = B[i], hy[++c2] = D[i];
    }
    sort(hx + 1, hx + c1 + 1);
    c1 = unique(hx + 1, hx + c1 + 1) - (hx + 1);
    sort(hy + 1, hy + c2 + 1);
    c2 = unique(hy + 1, hy + c2 + 1) - (hy + 1);
    // cerr << c1 << ' ' << c2 << '\n';
    // for(int i = 1; i <= c1; ++i)
    //   cerr << hx[i] << '\n';
    for(int i = 0; i < n; ++i){
        A[i] = lower_bound(hx + 1, hx + c1 + 1, A[i]) - hx;
        C[i] = lower_bound(hx + 1, hx + c1 + 1, C[i]) - hx;
        B[i] = lower_bound(hy + 1, hy + c2 + 1, B[i]) - hy;
        D[i] = lower_bound(hy + 1, hy + c2 + 1, D[i]) - hy;
        // cerr << A[i] << ' ' << C[i] << ' ' << B[i] << ' ' << D[i] << '\n';
        In[A[i]].push_back(i);
        Del[C[i] + 1].push_back(i);
    }
    for(int i = 1; i <= n; ++i)
      fa[i] = i;
    S.insert({1, c2, 0});
    Seg::build(1, 1, c2);
    for(int i = 1; i <= c1; ++i){
        for(auto t : Del[i])
          Seg::update(1, B[t], D[t], -1);
        for(auto t : In[i]){
            assign(B[t], D[t], t + 1);
            Seg::update(1, B[t], D[t], 1);
        }
    }
    vector<int> ans;
    for(int i = 1; i <= n; ++i){
        int u = getfa(i);
        if(!vis[u]){
            vis[u] = 1;
            id[u] = cnt++;
        }
        ans.push_back(id[u]);
    }
    return ans;
}
// int main() {
//     int n = read();
//     vector<int> A, B, C, D;
//     for(int i = 0; i < n; ++i){
//         A.push_back(read());
//         B.push_back(read());
//         C.push_back(read());
//         D.push_back(read());
//     }
//     auto ans = find_union(n, A, B, C, D);
//     for(auto v : ans){
//         write(v);
//         putchar(' ');
//     }
//     return 0;
// }
```
