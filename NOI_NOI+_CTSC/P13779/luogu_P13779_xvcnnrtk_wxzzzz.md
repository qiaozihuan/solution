:::info[场上写的垃圾随机化]
```cpp
#include <bits/stdc++.h>
#define ll long long
#define pll pair<ll,ll>
#define fs first
#define sc second
#define all(v) v.begin(),v.end()
#define pb push_back
#define ppb pop_back
#define getc getchar
#define putc putchar
using namespace std;
const ll N=1e6+5;
ll n,m,pos,len,a[N];
vector<ll> e[N],c[2];
inline void add(ll x,ll y){e[x].pb(y);}
inline void dfs(ll x,ll F,ll dep)
{
    c[dep&1].pb(x);
    for(auto y:e[x])
        if(y^F) dfs(y,x,dep+1);
}
unordered_set<ll> s[2];
bool vis[N],col[N];
inline void dfs1(ll x,ll F,ll dep)
{
    if(vis[x]) return;
    if(dep>len) pos=x,len=dep;
    for(auto y:e[x])
        if(y!=F&&col[y]==col[x])
            dfs1(y,x,dep+1);
}
inline void dfs2(ll x,ll F)
{
    if(vis[x]) return;
    vis[x]=1;
    for(auto y:e[x])
        if(y!=F&&col[y]==col[x])
            dfs2(y,x);
}
vector<ll> path;
inline bool dfs3(ll x,ll F,ll dep)
{
    if(vis[x]) return 0;
    if(dep==len) return path.pb(x),1;
    for(auto y:e[x])
        if(y!=F&&col[y]==col[x]&&dfs3(y,x,dep+1))
            return path.pb(x),1;
    return 0;
}
inline bool rebuild()
{
    bool ck=1;
    for(ll i=1;i<=n;i++)
        vis[i]=0;
    for(ll i=1;i<=n;i++)
    {
        if(vis[i]) continue;
        pos=len=0,dfs1(i,0,1);
        len=0,dfs1(pos,0,1);
        if(len<m)
        {
            dfs2(i,0);
            continue;
        }
        ck=0,path.clear();
        dfs3(pos,0,1);
        ll mid=path[path.size()/2];
        bool t=col[mid];
        if(s[t].count(mid)&&s[t^1].size())
        {
            auto it=s[t^1].begin();
            col[*it]^=1,col[mid]^=1;
            s[t].insert(*it);
            s[t^1].insert(mid);
            s[t].erase(mid);
            s[t^1].erase(it);
        }
        dfs2(i,0);
    }
    return ck;
}
ll rk[N];
mt19937 rd(time(0));
inline void shuff()
{
    s[0].clear(),s[1].clear();
    for(ll i=1;i<=n;i++)
        rk[i]=rd();
    stable_sort(a+1,a+n+1,[&](ll x,ll y){return rk[x]<rk[y];});
    for(ll i=1;i<=n;i++)
        col[i]=a[i]>n/2,s[col[i]].insert(i);
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    for(ll i=1,x,y;i<n;i++)
        cin>>x>>y,add(x,y),add(y,x);
    if(m==2)
    {
        dfs(1,0,0);
        if(c[0].size()==n/2)
        {
            cout<<"Ciallo~\n";
            for(ll i=0;i<n/2;i++)
                cout<<c[0][i]<<' '<<c[1][i]<<' ';
        }
        else cout<<"xwx";
        return 0;
    }
    for(ll i=1;i<=n;i++) a[i]=i;
    srand(time(0)),shuff();
    ll K=0;
    while(clock()*1.0/CLOCKS_PER_SEC<0.9)
    {
        if(!rebuild())
        {
            if(++K>100) shuff();
            continue;
        }
        cout<<"Ciallo~\n";
        for(auto i:s[0]) c[0].pb(i);
        for(auto i:s[1]) c[1].pb(i);
        for(ll i=0;i<n/2;i++)
            cout<<c[0][i]<<' '<<c[1][i]<<' ';
        return 0;
    }
    cout<<"xwx";
    return 0;
}
```
:::

### 思路

对 $k$ 分讨：$k=1$ 无解；$k=2$ 是好做的，本质上只有一种方案；对于 $k\ge 4$ 存在通用构造：将点按深度模 $3$ 分为三个集合，把最大的集合分进较小的两个集合中使它们大小最终为 $\frac{n}{2}$，容易证明最长链长度 $\le 3$；现在考虑 $k=3$：

设 $f_{x,k,0/1,0/1}$ 表示 $x$ 子树内选了 $k$ 个 $1$，$x$ 的颜色是 $0/1$，$x$ 是否和某个儿子同色，转移是简单的。

考虑如何反推方案，设 $g_{x,k,0/1,0/1}$ 表示 $x$ 的父亲在转移完 $x$ 之前的子树时的状态，反推时按转移时相反的顺序枚举子树，于是反推复杂度和转移复杂度相同。

### 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
#define pll pair<ll,ll>
#define fs first
#define sc second
#define all(v) v.begin(),v.end()
#define pb push_back
#define ppb pop_back
#define getc getchar
#define putc putchar
using namespace std;
const ll N = 1e6 + 5, M = 1e3 + 5;
ll n, m, a[N], d[N], sz[N];
bool col[N], f[M][M][2][2], g[M][M][2][2];
vector<ll> e[N];
inline void add(ll x, ll y) {
    e[x].pb(y);
}
inline void dfs(ll x, ll F) {
    d[x] = d[F] + 1;
    for (auto y : e[x])
        if (y ^ F)
            dfs(y, x);
}
inline void dfs1(ll x, ll F) {
    sz[x] = f[x][0][0][0] = f[x][1][1][0] = 1;
    for (auto y : e[x]) {
        if (y == F)
            continue;
        dfs1(y, x);
        for (ll i = 0; i <= sz[x]; i++)
            for (ll j = 0; j <= 1; j++)
                for (ll k = 0; k <= 1; k++)
                    g[y][i][j][k] = f[x][i][j][k], f[x][i][j][k] = 0;
        for (ll i = sz[x]; i >= 0; i--) {
            for (ll j = 0; j <= sz[y]; j++) {
                for (ll k = 0; k <= 1; k++) {
                    f[x][i + j][k][0] |= g[y][i][k][0] & (f[y][j][k ^ 1][0] | f[y][j][k ^ 1][1]);
                    f[x][i + j][k][1] |= g[y][i][k][0] & f[y][j][k][0];
                    f[x][i + j][k][1] |= g[y][i][k][1] & (f[y][j][k ^ 1][0] | f[y][j][k ^ 1][1]);
                }
            }
        }
        sz[x] += sz[y];
    }
}
inline void dfs2(ll x, ll F, ll k, bool op, bool op1) {
    col[x] = op;
    for (auto y : e[x]) {
        if (y == F)
            continue;
        if (op1) {
            for (ll i = 0; i <= min(sz[y], k); i++) {
                if (g[y][k - i][op][0] && f[y][i][op][0]) {
                    dfs2(y, x, i, op, 0), k -= i, op1 = 0;
                    break;
                }
                if (g[y][k - i][op][1] && f[y][i][op ^ 1][0]) {
                    dfs2(y, x, i, op ^ 1, 0), k -= i;
                    break;
                }
                if (g[y][k - i][op][1] && f[y][i][op ^ 1][1]) {
                    dfs2(y, x, i, op ^ 1, 1), k -= i;
                    break;
                }
            }
        } else {
            for (ll i = 0; i <= min(sz[y], k); i++) {
                if (g[y][k - i][op][0] && f[y][i][op ^ 1][0]) {
                    dfs2(y, x, i, op ^ 1, 0), k -= i;
                    break;
                }
                if (g[y][k - i][op][0] && f[y][i][op ^ 1][1]) {
                    dfs2(y, x, i, op ^ 1, 1), k -= i;
                    break;
                }
            }
        }
    }
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> m;
    for (ll i = 1, x, y; i < n; i++)
        cin >> x >> y, add(x, y), add(y, x);
    if (m == 1)
        return cout << "xwx", 0;
    dfs(1, 0);
    if (m == 2) {
        vector<ll> c[2];
        for (ll i = 1; i <= n; i++)
            c[d[i] & 1].pb(i);
        if (c[0].size() != n / 2)
            return cout << "xwx", 0;
        cout << "Ciallo~\n";
        for (ll i = 0; i < n / 2; i++)
            cout << c[0][i] << ' ' << c[1][i] << ' ';
        return 0;
    }
    if (m >= 4) {
        vector<ll> c[3];
        for (ll i = 1; i <= n; i++)
            c[d[i] % 3].pb(i);
        if (c[0].size() > c[1].size())
            swap(c[0], c[1]);
        if (c[1].size() > c[2].size())
            swap(c[1], c[2]);
        for (auto i : c[2])
            (c[0].size() < c[1].size() ? c[0] : c[1]).pb(i);
        cout << "Ciallo~\n";
        for (ll i = 0; i < n / 2; i++)
            cout << c[0][i] << ' ' << c[1][i] << ' ';
        return 0;
    }
    dfs1(1, 0);
    ll ck = 0, op, op1;
    for (ll i = 0; i <= 1; i++)
        for (ll j = 0; j <= 1; j++)
            if (f[1][n / 2][i][j])
                ck = 1, op = i, op1 = j;
    if (!ck)
        return cout << "xwx", 0;
    cout << "Ciallo~\n";
    for (ll i = 1; i <= n; i++)
        reverse(all(e[i]));
    dfs2(1, 0, n / 2, op, op1);
    vector<ll> c[2];
    for (ll i = 1; i <= n; i++)
        c[col[i]].pb(i);
    for (ll i = 0; i < n / 2; i++)
        cout << c[0][i] << ' ' << c[1][i] << ' ';
    return 0;
}
```
