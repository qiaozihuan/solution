提供一种不同的做法。

猜测一定有解，所以只需保留 $m=(k-1)(n-1)+1$ 条边。考虑每次删一个点。找到度数最小的点 $u$，把 $u$ 的出边两两匹配出新的边（原来如果有 $x$ 条出边，那么会变成 $\lfloor \frac{x}{2} \rfloor$条）。显然 $n=2$ 是简单的。

现在证明匹配成新的边后还是满足 $m\ge (k-1)(n-1)+1$ 这个充要条件，也就是最多损失 $k-1$ 条边。因为找的是度数最小的，所以
$$
deg \le \lfloor \dfrac{2m}{n}\rfloor
= \lfloor \dfrac{2(k-1)(n-1)+2}{n}\rfloor
= \lfloor2k-2+ \dfrac{4-2k}{n}\rfloor\le 2k-2
$$
所以最多损失 $k-1$ 条边。但是这样还有一个问题是，如果存在绝对众数，即要删的点连出去的边有很大一部分是连向同一个点的，那么会连出自环，显然图上不能有自环。设这个绝对众数为 $mx$，如果不能连出自环，那么会有 $deg-mx$ 组匹配，也即是会损失 $mx$ 条边。

但是发现如果 $mx\ge k$ 时，可以直接取这 $k$ 条边作为答案，所以最多损失 $k-1$ 条边。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define fi first
#define se second
#define pb push_back
#define pii pair<int, int>
using namespace std;

const int maxn = 8e5 + 5;
int n, m, head[maxn], cur, deg[maxn], k, c[maxn];
bool vs[maxn], vis[maxn];
struct edge{int v, nxt;}E[maxn << 1]; void add(int u, int v){E[++cur] = {v, head[u]}; head[u] = cur;}
int tr[maxn][2];
priority_queue<pii, vector<pii>, greater<pii>> q;
vector<int> tmp, tt[maxn];

void init(){
    for(int i = 1; i <= n; i++) head[i] = deg[i] = vis[i] = c[i] = 0, vector<int>().swap(tt[i]);
    for(int i = 1; i <= cur; i++) vs[i] = tr[i][0] = tr[i][1] = 0;
    cur = 1;
}

void dfs(int u){
    if(!tr[u][0]) tmp.pb(E[u].v);
    else dfs(tr[u][0]), dfs(tr[u][1]);
}

pii get(int x, int y){return {min(x, y), max(x, y)};}

void solve(int u, int v){
    cout << u << ' ' << v << '\n';
    for(int i = head[u]; i; i = E[i].nxt) if(!vs[i >> 1] && E[i].v == v){
        vector<int>().swap(tmp);
        tmp.pb(u);
        dfs(i);
        cout << tmp.size() << ' '; for(int u : tmp) cout << u << ' '; cout << '\n';
        if(!--k) break;
    }
}

void solve(){
    init();
    cin >> n >> m;
    k = ceil(1.0 * m / (n - 1));
    for(int i = 1; i <= m; i++){
        int u, v; cin >> u >> v; add(u, v); add(v, u); deg[u]++; deg[v]++;
    }
    int cnt = n;
    while(!q.empty()) q.pop();
    for(int i = 1; i <= n; i++) q.push({deg[i], i});
    while(cnt > 2){
        int u = q.top().se; q.pop();
        if(vis[u]) continue; vis[u] = 1;
        vector<int> a, b;
        for(int i = head[u]; i; i = E[i].nxt) if(!vs[i >> 1]){
            if(!c[E[i].v]) b.pb(E[i].v);
            c[E[i].v]++;
            tt[E[i].v].pb(i);
            if(c[E[i].v] >= k) return solve(u, E[i].v), void();
        }
        priority_queue<pii> pq;
        for(int u : b) pq.push({c[u], u}), c[u] = 0;
        while(pq.size() >= 2){
            int xx = pq.top().se; pq.pop();
            int yy = pq.top().se; pq.pop();
            int x = tt[xx].back(), y = tt[yy].back();
            tt[xx].pop_back(); tt[yy].pop_back();
            vs[x >> 1] = vs[y >> 1] = 1;
            int v1 = E[x].v, v2 = E[y].v;
            add(v1, v2); tr[cur][0] = x ^ 1; tr[cur][1] = y;
            add(v2, v1); tr[cur][0] = y ^ 1; tr[cur][1] = x;
            if(tt[xx].size()) pq.push({tt[xx].size(), xx});
            if(tt[yy].size()) pq.push({tt[yy].size(), yy});
        }
        while(pq.size()){
            int x = pq.top().se; pq.pop();
            deg[x] -= tt[x].size(); q.push({deg[x], x});
            for(int i : tt[x]) vs[i >> 1] = 1;
            vector<int>().swap(tt[x]);
        }
        cnt--;
    }
    int s = 0, t = 0;
    for(int i = 1; i <= n; i++) if(!vis[i]) swap(s, t), s = i;
    cout << s << ' ' << t << '\n';
    for(int i = head[s]; i; i = E[i].nxt) if(!vs[i >> 1]){
        vector<int>().swap(tmp);
        tmp.pb(s);
        dfs(i);
        cout << tmp.size() << ' '; for(int u : tmp) cout << u << ' '; cout << '\n';
        if(!--k) break;
    }
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);

    int t; cin >> t; while(t--) solve();

    return 0;
}

```
