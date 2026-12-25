普通题。

### 思路：

首先将所有数离散化。

一眼考虑根号分治，设阈值为 $B$：

- 考虑插入次数 $>B$ 的那些集合：这些集合数量不超过 $\frac{n}{B}$。

  - 每次并入 $[l, r]$ 的时候，考虑暴力找所有还没有进入这个集合的数 $i$ 插入，可以用并查集快速维护 $nxt_i$ 表示 $i$ 后面没有进入该集合的数来做到；插入一个数 $x$ 时，可以找到所有 $a_j = x$ 将 $j$ 插入到这个集合的待选答案集合中（看作令 $j$ 单点 $+1$）；因为每个元素最多插入一次，所以复杂度是 $O(\frac{n}{B} n \alpha(n))$。
 
  - 询问时，只需要在这个集合的待选答案集中查询一个区间内的值即可，可以用分块做到 $O(1)$ 插入询问 $O(\sqrt n)$，时间复杂度为 $O(n \sqrt n)$。
 
  - 直接这样做空间是 $O(\frac{n}{B} n)$ 的会爆，可以离线下来对每个块单独做就是 $O(n)$ 的了。
 
- 考虑插入次数 $\le B$ 的那些集合：

  - 插入时用 `set` 维护连续段，因为总插入次数是 $q$，于是时间复杂度是 $O(n \log n)$
 
  - 询问时暴力看所有段，相发当于 $nB$ 次询问 $[l, r]$ 中在 $[L, R]$ 这个值域的数的数量，容易差分后离线做然后用 $O(\sqrt n)$ 单点修 $O(1)$ 区间查分块维护，时间复杂度是 $O(nB)$，空间复杂度也是 $O(nB)$ 怎么办？考虑倒着给贡献，考虑一个在 $a$ 时刻插入 $b$ 时刻删除的连续段，其只会给 $[a, b)$ 中的询问造成贡献，如果永远都没有删除，可以给 $[a, R]$ 中的询问造成贡献（大 $R$ 是对于这个集合的最后一个操作），此时你直接扫描线扫值域然后每次得到上面一个连续段的差分后暴力去这个连续段出现区间内找询问给其贡献即可，这样就可以做到线性空间。
 
取 $B = \sqrt n$，那么时间复杂度为 $O(n \sqrt n + n\log n)$，空间复杂度线性；不需要特判 $m = 1$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define lowbit(x) (x & (-x))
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
struct Ques{
    int op, l, r, k, tim;
    inline bool operator<(const Ques&rhs)const{
        if(k ^ rhs.k)
          return k < rhs.k;
        return tim < rhs.tim;
    }
}Q[N];
int n, q, m, cnt;
int a[N], h[N], ans[N];
int nxt[N];
bool isask[N];
vector<int> V[N];
inline int getnxt(int u){
    if(u != nxt[u])
      return nxt[u] = getnxt(nxt[u]);
    return u;
}
namespace Block1{
    int n, t, k;
    int A[N], L[N], R[N];
    int num[N], bs[N];
    inline void init(int _n){
        n = _n;
        t = sqrt(n), k = (n + t - 1) / t;
        for(int i = 1; i <= n; ++i)
          A[i] = (i - 1) / t + 1;
        for(int i = 1; i <= k; ++i){
            L[i] = R[i - 1] + 1;
            R[i] = i * t;
        }
        R[k] = n;
    }
    inline void tidy(){
        for(int i = 1; i <= n; ++i)
          num[i] = bs[i] = 0;
    }
    inline void add(int i, int v){
        ++num[i];
        ++bs[A[i]];
    }
    inline int ask(int l, int r){
        int sum = 0;
        int x = A[l], y = A[r];
        if(x == y){
            for(int i = l; i <= r; ++i)
              sum += num[i];
        }
        else{
            for(int i = l; i <= R[x]; ++i)
              sum += num[i];
            for(int i = L[y]; i <= r; ++i)
              sum += num[i];
            for(int i = x + 1; i <= y - 1; ++i)
              sum += bs[i];
        }
        return sum;
    }
}
inline void solve1(int l, int r){
    Block1::tidy();
    for(int i = 1; i <= cnt + 1; ++i)
      nxt[i] = i;
    for(int i = l; i <= r; ++i){
        int op = Q[i].op, l = Q[i].l, r = Q[i].r;
        // cerr << op << ' ' << l << ' ' << r << '\n';
        if(op == 1){
            if(l > r)
              continue;
            // cerr << "upd: " << l << ' ' << r << '\n';
            int x = getnxt(l);
            while(x <= r){
                // cerr << "ins: " << x << '\n';
                for(auto id : V[x])
                  Block1::add(id, 1);
                nxt[x] = r + 1;
                x = getnxt(x + 1);
            }
        }
        else{
            ans[Q[i].tim] = Block1::ask(l, r);
            // cerr << "ask: " << l << ' ' << r << ' ' << ans[Q[i].tim] << ' ' << Q[i].tim << '\n';
        }
    }
}
namespace Block2{
    int n, t, k;
    int A[N], L[N], R[N];
    int pre[N], s[N];
    inline void init(int _n){
        n = _n;
        t = sqrt(n), k = (n + t - 1) / t;
        for(int i = 1; i <= n; ++i)
          A[i] = (i - 1) / t + 1;
        for(int i = 1; i <= k; ++i){
            L[i] = R[i - 1] + 1;
            R[i] = i * t;
        }
        R[k] = n;
    }
    inline void tidy(){
        for(int i = 1; i <= n; ++i)
          pre[i] = s[i] = 0;
    }
    inline void add(int x, int v){
        for(int i = x; i <= R[A[x]]; ++i)
          pre[i] += v;
        for(int i = A[x]; i <= k; ++i)
          s[i] += v;
    }
    inline int ask(int x){
        return pre[x] + s[A[x] - 1];
    }
    inline int ask(int l, int r){
        return ask(r) - ask(l - 1);
    }
}
struct Node{
	int l, r, tim;
	inline bool operator<(const Node&rhs)const{
		return l < rhs.l;
	}
}stk[N];
int len;
vector<Node> Qu[N];
set<Node> S;
inline void ins(int l, int r, int tim){
    // cerr << "ins: " << l << ' ' << r << ' ' << tim << '\n';
    stk[++len] = {l, r, tim};
}
inline void del(int l, int r, int tim){
    for(int i = 1; i <= len; ++i){
        if(stk[i].l == l && r == stk[i].r){
            // cerr << "del: " << l << ' ' << r << ' ' << tim << '\n';
            Qu[r].push_back({stk[i].tim, tim, 1});
            Qu[l - 1].push_back({stk[i].tim, tim, -1});
            for(int j = i; j < len; ++j)
              stk[j] = stk[j + 1];
            --len;
            break;
        }
    }
}
inline void split(int l, int r, int tim){
    if(S.empty())
      return ;
    if((*S.begin()).l < l){
        auto it = --S.lower_bound({l, l, 0});
        if((*it).r >= l){
            auto t = *it;
            S.erase(it);
            del(t.l, t.r, tim);
            S.insert({t.l, l - 1, tim});
            ins(t.l, l - 1, tim);
            S.insert({l, t.r, tim});
            ins(l, t.r, tim);
        }
    }
    if((*S.begin()).l <= r){
        auto it = --S.upper_bound({r, r, 0});
        if((*it).r > r){
            auto t = *it;
            S.erase(it);
            del(t.l, t.r, tim);
            S.insert({t.l, r, tim});
            ins(t.l, r, tim);
            S.insert({r + 1, t.r, tim});
            ins(r + 1, t.r, tim);
        }
    }
}
inline void assign(int l, int r, int v){
    if(S.empty()){
        S.insert({l, r, v});
        ins(l, r, v);
        return ;
    }
	split(l, r, v);
    auto L = S.lower_bound({l, l, 0}), R = S.upper_bound({r, r, 0});
    for(auto it = L; it != R; ++it)
      del((*it).l, (*it).r, v);
	S.erase(L, R);
	S.insert({l, r, v});
    ins(l, r, v);
}
inline void solve2(int l, int r){
    len = 0;
    S.clear();
    for(int i = l; i <= r; ++i){
        int op = Q[i].op, l = Q[i].l, r = Q[i].r;
        if(op == 1){
            if(l > r)
              continue;
            // cerr << "start: " << l << ' ' << r << ' ' << i << '\n';
            assign(l, r, i);
        }
    }
    for(int i = 1; i <= len; ++i){
        // cerr << "del: " << stk[i].l << ' ' << stk[i].r << ' ' << r << '\n';
        Qu[stk[i].r].push_back({stk[i].tim, r, 1});
        Qu[stk[i].l - 1].push_back({stk[i].tim, r, -1});        
    }
}
inline void solveall(){
    Block2::init(n);
    for(int i = 1; i <= cnt; ++i){
        for(auto id : V[i])
          Block2::add(id, 1);
        for(auto t : Qu[i]){
            int l = t.l, r = t.r, v = t.tim;
            for(int x = l; x <= r; ++x)
              if(Q[x].op == 2)
                ans[Q[x].tim] += v * Block2::ask(Q[x].l, Q[x].r);
        }  
    }
}
int main(){
    n = read(), q = read(), m = read();
    for(int i = 1; i <= n; ++i){
        a[i] = read();
        h[++cnt] = a[i];
    }
    sort(h + 1, h + cnt + 1);
    cnt = unique(h + 1, h + cnt + 1) - (h + 1);
    for(int i = 1; i <= n; ++i){
        a[i] = lower_bound(h + 1, h + cnt + 1, a[i]) - h;
        // cerr << a[i] << ' ';
        V[a[i]].push_back(i);
    }
    // cerr << '\n';
    int B = sqrt(q);
    for(int i = 1; i <= q; ++i){
        int op = read(), l = read(), r = read(), k = read();
        if(op == 1){
            l = lower_bound(h + 1, h + cnt + 1, l) - h;
            r = upper_bound(h + 1, h + cnt + 1, r) - (h + 1);
        }
        else
          isask[i] = 1;
        Q[i] = {op, l, r, k, i};
    }
    Block1::init(n);
    sort(Q + 1, Q + q + 1);
    for(int l = 1, r = 0; l <= q; ){
        r = l;
        while(Q[r + 1].k == Q[l].k && r + 1 <= q)
          ++r;
        // cerr << "now: " << Q[l].k << ' ' << l << ' ' << r << ' ' << Q[l].tim << ' ' << Q[l].op << '\n';
        if(r - l + 1 > B)
          solve1(l, r);
        else
          solve2(l, r);
        l = r + 1;
    }
    solveall();
    for(int i = 1; i <= q; ++i){
        if(isask[i]){
            write(ans[i]);
            putchar('\n');
        }
    }
    return 0;
}
```
