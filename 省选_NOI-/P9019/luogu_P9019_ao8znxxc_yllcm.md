介绍一种无语做法。

首先可以观察到，对于节点 $x$，$x$ 能通过 $k$ 步向右到达的所有区间构成一个区间，假设为 $[l_{0,x,k},r_{0,x,k}]$，同理，$x$ 向左走 $k$ 步到达的所有区间也是区间，设为 $[l_{1,x,k},r_{1,x,k}]$。

所以一组询问 $x,y$ 实际上让我们求 $\sum|[l_{0,x,k},r_{0,x,k}]\cap[l_{1,y,d-k},r_{1,y,d-k}]|$。其中 $d$ 为 $x,y$ 间最短路。

假设你并不知道上面的区间交实际上就是 $\sum (r_{0,x,k}-l_{1,y,d-k})$ 从而可以把两个式子拆开直接算，而是直接硬着头皮算区间贡献，应该怎么做？

此时注意到如果我们将 $i$ 向右走一步能到达的最右侧的节点与 $i$ 连边，那么得到的图形如一棵树 $T_0$，并且可以发现，$i$ 在树上的 $k$ 级祖先恰好是 $r_{0,x,k}$ 的值。同理，将 $i$ 向左走一步能到达的最左侧的节点与 $i$ 连边得到树 $T_1$，$i$ 在树 $T_1$ 上的 $k$ 即祖先恰好是 $l_{1,x,k}$ 的值。

但是要求区间交仍然困难重重，使用 polylog 做法很难得到优秀的结果。转而考虑莫队维护树上祖先链信息，莫队的方法是：将所有点按照欧拉序排成一个序列，每次移动结点时，找到当前节点在欧拉序上的后继，如果是它的父亲则删掉它，否则加入一个新的节点。莫队的同时维护贡献并同时维护 $x$ 在 $T_0$ 上的编号在 $[x,y]$ 之间的一条祖先链，$y$ 在 $T_1$ 上的编号在 $[x,y]$ 之间的一条祖先链，以及上面描述的区间交的和。加入一个新节点对集合 $\{[l_{0,x,k},r_{0,x,k}]\cap[l_{1,y,d-k},r_{1,y,d-k}]\}$ 带来的影响是 $\mathcal{O}(1)$ 的，所以可以做到 $\mathcal{O}(1)$ 维护出集合信息，从而维护出和。

实现细节可以看代码。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define db double
#define ldb long double
#define pb push_back
#define mp make_pair
#define pii pair<int, int>
#define FR first
#define SE second
using namespace std;
inline int read() {
    int x = 0; bool op = 0;
    char c = getchar();
    while(!isdigit(c))op |= (c == '-'), c = getchar();
    while(isdigit(c))x = (x << 1) + (x << 3) + (c ^ 48), c = getchar();
    return op ? -x : x;
}
const int N = 4e5 + 10;
int n, Q, B;
int id[N], sum[N];
char str[N];
struct Tree {
    vector<int> G[N];
    void add(int u, int v) {G[u].pb(v);}
    int cnt, dt, rt;
    int F[N], dep[N], pre[N], dfn[N];
    void dfs(int u) {
        dfn[u] = ++cnt; pre[cnt] = ++dt;
        for(int v : G[u]) {
            dep[v] = dep[u] + 1; F[v] = u;
            dfs(v); dt++;
        }
        return ;
    }
    int getbl(int u) {return pre[dfn[u]] / B;}
}T[2];
struct Qry {
    int id, l, r;
    Qry() {}
    Qry(int id, int l, int r):id(id), l(l), r(r) {}
    bool operator < (const Qry &tmp) const {
        if(T[0].getbl(l) != T[0].getbl(tmp.l))
            return T[0].getbl(l) < T[0].getbl(tmp.l);
        else return T[1].dfn[r] < T[1].dfn[tmp.r];
    }
}q[N];
int ans1[N], ans2[N];
int main() { 
    n = read(); Q = read(); B = sqrt(n);
    scanf("%s", str + 1);
    for(int i = 1, j = 0, k = 0; i <= (n << 1); i++)
        id[i] = (str[i] == 'L' ? ++j : ++k);
    for(int i = 1, j = 0; i < (n << 1); i++)
        (str[i] == 'L' ? j = max(j, id[i]) : (T[0].add(j, id[i]), 0));
    for(int i = (n << 1), j = (n << 1); i > 1; i--)
        (str[i] == 'R' ? j = min(j, id[i]) : (T[1].add(j, id[i]), 0));
    T[0].dfs(n); T[1].dfs(1);
    scanf("%s", str + 1);
    for(int i = 1; i <= n; i++)sum[i] = (str[i] - '0');
    for(int i = 1; i <= n; i++)sum[i] += sum[i - 1];
    for(int i = 1; i <= Q; i++) {
        int l = read(), r = read();
        q[i] = Qry(i, l, r);
    }
    sort(q + 1, q + 1 + Q);
    int x = n, y = 1, val = 0;
    deque<int> p[2]; p[0].push_back(x); p[1].push_back(y);
    auto add = [&](int z, int o) {
        if((o == 0 && z >= y) || (o == 1 && z <= x))
            p[o].pop_back(), p[o].push_back(z);
        else {
            if((o == 0 && p[!o].front() == y) || (o == 1 && p[!o].front() == x));
            else {
                int l = p[!o].front(), r = p[o].back();
                if(l > r)swap(l, r); val += sum[r] - sum[l - 1];
            }
            p[o].push_back(z); p[!o].push_front(T[!o].F[p[!o].front()]);
        }
        return ;
    };
    auto del = [&](int o) {
        if((o == 0 && p[o].back() >= y) || (o == 1 && p[o].back() <= x))
            p[o].push_front(T[o].F[p[o].back()]), p[o].pop_back();
        else {
            p[o].pop_back(); p[!o].pop_front();
            if((o == 0 && p[!o].front() == y) || (o == 1 && p[!o].front() == x));
            else {
                int l = p[!o].front(), r = p[o].back();
                if(l > r)swap(l, r); val -= sum[r] - sum[l - 1];
            }
        }
        return ;
    };
    auto move = [&](int &x, int y, int o) {
        vector<int> st; int z = y;
        while(x != y) {
            if(T[o].dep[x] > T[o].dep[y])
                del(o), x = T[o].F[x];
            else st.pb(y), y = T[o].F[y];
        }
        reverse(st.begin(), st.end());
        for(int t : st)add(t, o);
        x = z;
        return ;
    };
    for(int i = 1; i <= Q; i++) {
        move(x, q[i].l, 0); move(y, q[i].r, 1);
        ans1[q[i].id] = (int)p[0].size() - 1; 
        ans2[q[i].id] = val + (str[x] - '0') + (str[y] - '0');
    }
    for(int i = 1; i <= Q; i++)printf("%d %d\n", ans1[i], ans2[i]);
    return 0;
}
```

~~是不是可以出个新题~~
