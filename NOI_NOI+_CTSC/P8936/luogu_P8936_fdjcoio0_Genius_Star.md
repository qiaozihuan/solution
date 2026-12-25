奶龙题。

### 思路：

考虑先求出最后的序列是什么样的，然后对每个 $v$，把最后 $a_i = v$ 的位置先提取出来；那么关于这些位置的操作显然只有 $x_i = v$ 的是有用的，且操作形式表现为区间覆盖。

于是设 $a_i = v$ 的位置是 $q_1, \cdots, q_l$，然后对于 $x_i = v$ 操作找到在 $q$ 中的操作区间；现在按照时间依次考虑这些操作，设分别是 $p_1, \cdots, p_k$，对于每个 $i$，考虑求出 $t_i$ 表示 $p$ 中最大的 $t_i$ 使得 $[t_i, i]$ 的操作可以将 $q$ 中全部覆盖。

怎么找 $t$？考虑初始 $tim_i = -\infty$，一次操作 $i$ 相当于将一个区间 $[l, r]$ 的 $tim$ 赋值为 $i$，那么显然 $t_i$ 就是全局的最小值，可以用线段树简单维护。

我们目标是求出对于真正的操作序列的每个 $i$，求出最大的 $f_i$ 使得 $[f_i, i]$ 可以使得和最终序列一样；考虑上面 $x_i = v$ 的那些操作，显然，右端点在 $[p_i, p_{i + 1})$ 中的 $f$ 值要 $\le p_{t_i}$ 才可以把 $a_i = v$ 那些位置复原，因为对于所有 $v$ 都要复原，于是相当于初始 $f_i = +\infty$，每次将 $[p_i, p_{i + 1})$ 中的 $f$ 对 $p_{t_i}$ 取 $\min$；一样容易用线段树维护（或者可以扫描线）。

同时注意，只有被所有 $v$ 都覆盖了的 $f$ 才可以算贡献。

求出 $f_i$ 后，容易算出答案，时间复杂度为 $O(n \log n)$。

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
typedef unsigned int uint;
const int N = 1e6 + 10, inf = 1e9;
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
uint ans1, ans2, ans3;
struct Node{
    int l, r;
    int mn, ass;
}X[N << 2];
int n, m, l, r, x, len, cnt, all;
int a[N], p[N], d[N], pre[N], rpre[N], f[N], ans[N];
vector<int> T[N];
vector<pair<int, int>> V[N];
vector<pair<int, pair<int, int>>> Q[N];
namespace pqset{
    priority_queue<int> p, q;
    inline void init(){
        while(!p.empty())
          p.pop();
        while(!q.empty())
          q.pop();
    }
    inline void push(int x){
        // cerr << "ins: " << x << '\n';
        p.push(x);
    }  
    inline void del(int x){
        // cerr << "del: " << x << '\n';
        q.push(x);
    }
    inline int top(){
        while(!p.empty() && !q.empty() && p.top() == q.top())
          p.pop(), q.pop();
        if(p.empty())
          return inf;
        return p.top();
    }
};
inline void pushup(int k){
    X[k].mn = min(X[k << 1].mn, X[k << 1 | 1].mn);
}
inline void assign(int k, int v){
    X[k].mn = X[k].ass = v;
}
inline void push_down(int k){
    if(X[k].ass != -1){
        assign(k << 1, X[k].ass);
        assign(k << 1 | 1, X[k].ass);
        X[k].ass = -1;
    }
}
inline void build(int k, int l, int r){
    X[k].l = l, X[k].r = r;
    X[k].ass = -1;
    X[k].mn = -inf;
    if(l == r)
      return ;
    int mid = (l + r) >> 1;
    build(k << 1, l, mid);
    build(k << 1 | 1, mid + 1, r);
}
inline void update(int k, int l, int r, int v){
    if(X[k].l == l && r == X[k].r){
        assign(k, v);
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
int main(){
    n = read(), m = read();
    for(int i = 1; i <= m; ++i){
        l = read(), r = read(), x = read();
        Q[x].push_back({i, {l, r}});
        // cerr << l << ' ' << x << '\n';
        V[l].push_back({x, 1});
        V[r + 1].push_back({x, 0});
    }
    for(int i = 1; i <= n; ++i){
        for(auto t : V[i]){
            if(t.se)
              pqset::push(t.fi);
            else
              pqset::del(t.fi);
        }
        int x = pqset::top();
        if(x != inf)
          T[x].push_back(i);
        // cerr << x << ' ';
        V[i].clear();
    }
    V[n + 1].clear();
    // cerr << '\n';
    for(int x = 1; x <= m; ++x){
        if(T[x].empty())
          continue;
        ++all;
        // cerr << "now: " << x << '\n';
        len = 0;
        for(auto v : T[x]){
            a[++len] = v;
            // cerr << v << ' ';
        }
        // cerr << '\n';
        cnt = 0;
        build(1, 1, len);
        for(auto t : Q[x]){
            int id = t.fi;
            l = t.se.fi, r = t.se.se;
            l = lower_bound(a + 1, a + len + 1, l) - a;
            r = upper_bound(a + 1, a + len + 1, r) - (a + 1);
            // cerr << "ask: " << id << ' ' << l << ' ' << r << '\n';
            if(l > r)
              continue;
            p[++cnt] = id;
            update(1, l, r, cnt);
            pre[cnt] = X[1].mn;
        }
        // cerr << '\n';
        p[cnt + 1] = m + 1;
        for(int i = 1; i <= cnt; ++i){
            // cerr << "get: " << p[i] << ' ' << pre[i] << '\n';
            if(pre[i] == -inf)
              continue;
            // cerr << "need: " << i << ' ' << pre[i] << ' ' << p[pre[i]] << ' ' << p[i + 1] << '\n';
            // [p[i], p[i + 1]] -> ckmin p[pre[i]]
            // cerr << "checkmin: " << p[i] << ' ' << p[i + 1] - 1 << ' ' << p[pre[i]] << '\n';
            V[p[i]].push_back({p[pre[i]], 1});
            V[p[i + 1]].push_back({p[pre[i]], 0});
            ++d[p[i]], --d[p[i + 1]];
        }
    }
    pqset::init();
    // cerr << mx << '\n';
    for(int i = 1; i <= m; ++i){
        d[i] += d[i - 1];
        for(auto t : V[i]){
            // cerr << i << ' ' << t.fi << ' ' << t.se << '\n';
            if(t.se)
              pqset::push(-t.fi);
            else
              pqset::del(-t.fi);
        }
        int x = -pqset::top();
        if(x != -inf)
          f[i] = x;
        else
          f[i] = inf;
        if(d[i] != all)
          f[i] = inf;
        // cerr << f[i] << ' ';
        if(f[i] <= i)
          ++ans[f[i]];
    }
    // cerr << '\n';
    for(int i = m; i >= 1; --i){
        ans[i] += ans[i + 1];
        ans1 += ans[i];
        ans2 ^= (uint)i * ans[i];
        ans3 += (uint)i * ans[i];
    }
    write(ans1);
    putchar(' ');
    write(ans2);
    putchar(' ');
    write(ans3);
    putchar('\n');
    return 0;
}
```
