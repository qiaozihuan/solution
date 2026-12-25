[![MY BLOG](https://img.shields.io/badge/my_blog-XDFZ--hzr-brightgreen?style=for-the-badge&logo=markdown)](https://www.cnblogs.com/xdfz-hzr/p/19879104)

居然没有用 KM 算法的，那让我来交一发。

## 思路

每一个人向每一个房子连边，边权为这两点的曼哈顿距离，跑二分图最大权匹配。

但是这道题要求的是最小步数，所以要建负权。

我用的 KM 算法，~~但怎么其他人都用的网络流~~。

```cpp
#include <bits/stdc++.h>
#define il inline
#define pii pair<int, int>
#define pb emplace_back
#define pf emplace_front
#define mpa make_pair
#define pqs(QWQ) priority_queue<QWQ, vector<QWQ>, greater<QWQ> >
#define pqb(QWQ) priority_queue<QWQ>
#define Rep(i, s, e, t) for(int i = (s); i <= (e); i += (t))
#define REP(i, s, e, t) for(int i = (s); i >= (e); i -= (t))
#define debug(a, b) cout << #a << " = " << a << b;
#define double long double
#define min(a, b) ((a) < (b) ? (a) : (b))
#define max(a, b) ((a) > (b) ? (a) : (b))
#define Min(a, b) (a) = ((a) < (b) ? (a) : (b))
#define Max(a, b) (a) = ((a) > (b) ? (a) : (b))
#define id(x, y) (((x) - 1) * m + y)
using namespace std;
using ll = long long;
using ull = unsigned long long;

il ll read() { ll a = 0, f = 1; char ch = getchar(); while(ch < '0' || ch > '9') { if(ch == '-') f = -1; ch = getchar(); } while('0' <= ch && ch <= '9') { a = a * 10 + ch - '0'; ch = getchar(); } return a * f; }
il void write(ll x) { if(x < 0) putchar('-'), x = -x; if(x > 9) write(x / 10); putchar(x % 10 + '0'); }

const int N = 1010, M = 10010, INF = 0x3f3f3f3f;
int n, m, head[M], cnte = 0, lx[M], ly[M], sla[M], visx[M], visy[M], ma[M];
char c[N][N];
vector<pii> b, C;

struct Edge { int to, nxt, w; }e[M << 1];
il void add(int u, int v, int w) { e[++cnte] = {v, head[u], w}; head[u] = cnte; }

il int dfs(int x) {
    visx[x] = true;
    for(int i = head[x]; i; i = e[i].nxt) {
        int v = e[i].to, w = e[i].w;
        if(visy[v]) continue;
        if(lx[x] + ly[v] == w) {
            visy[v] = true;
            if(!ma[v] || dfs(ma[v])) {
                ma[v] = x;
                return true;
            }
        }
        else sla[v] = min(sla[v], lx[x] + ly[v] - w);
    }
    return false;
}

il int dis(pii a, pii b) { return abs(a.first - b.first) + abs(a.second - b.second); }
il pii Get(int x) { return mpa(((x - 1) / m + 1), ((x - 1) % m + 1)); }

il int KM() {
    memset(ma, 0, sizeof ma);
    memset(lx, 0, sizeof lx);
    memset(ly, 0, sizeof ly);
    for(auto i : b) for(auto j : C) lx[id(i.first, i.second)] = max(lx[id(i.first, i.second)], dis(i, j)); 
    for(auto i : b) {
        memset(sla, INF, sizeof sla);
        while(1) {
            memset(visx, false, sizeof visx);
            memset(visy, false, sizeof visy);
            if(dfs(id(i.first, i.second))) break;
            int d = INF;
            for(auto j : C) if(!visy[id(j.first, j.second)]) d = min(d, sla[id(j.first, j.second)]);
            for(auto j : b) if(visx[id(j.first, j.second)]) lx[id(j.first, j.second)] -= d;
            for(auto j : C) if(visy[id(j.first, j.second)]) ly[id(j.first, j.second)] += d;
            for(auto j : C) if(!visy[id(j.first, j.second)]) sla[id(j.first, j.second)] -= d;
        }
    }
    int res = 0;
    for(auto i : C) res += dis(Get(ma[id(i.first, i.second)]), i);
    return res;
}

il void init() {
    memset(head, 0, sizeof head);
    cnte = 0;
}

il void solve() {
    init();
    b.clear(), C.clear();
    Rep(i, 1, n, 1) Rep(j, 1, m, 1) cin >> c[i][j];
    Rep(i, 1, n, 1) Rep(j, 1, m, 1) if(c[i][j] == 'm') b.pb(mpa(i, j));
    Rep(i, 1, n, 1) Rep(j, 1, m, 1) if(c[i][j] == 'H') C.pb(mpa(i, j));
    for(auto x : b) for(auto y : C) add(id(x.first, x.second), id(y.first, y.second), -dis(x, y));
    write(KM()), putchar('\n');
}

int main() {
    while(cin >> n >> m) {
        if(!n && !m) break;
        solve();
    }
    return (1 ^ 0 ^ 1);
}
```
