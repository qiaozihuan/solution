因为后面的操作会覆盖前面的操作，思考起来较为复杂，所以不妨把操作顺序倒过来，这样某一个点被确定之后，该点的值不会改变。后续的所说的先后顺序都是倒过来的。

很明显，$(1,1)$ 操作一定该最后做，$(2,2)$ 操作一定最先做。

现在需要确定的只有形如 $(1,2)$ 操作的顺序。

考虑对 $(u,v)$ 做 $(1,2)$ 操作，即 $u$ 变成 $1$，$v$ 变成 $2$。再对 $(v, w)$ 做 $(1,2)$ 操作，此时相当于将 $v$ 变成 $1$ 的操作无效，答案更优了。这启示了建图操作。对所有变成 $1$ 的点向变成 $2$ 的点连边。

连完之后，可以发现在同一个强连通分量里的点，从任意一点开始按顺序遍历，只有起始点是 $1$，其他都是 $2$。于是缩点，图变为一个 DAG，从任意入度为 $0$ 的强连通分量开始 `dfs`，这样一定最优。不用在缩点后重新建图，直接在原图上 `dfs` 即可，因为边 $(u,v)$ 仅仅代表 $u$ 需要在 $v$ 之前选。

注意在入度为零的强连通分量中，要优先选择有 $(2,2)$ 操作的点，这样可以让整个强连通分量都是 $2$。

注意 $l,r,x,y$ 不要弄混，多测清空。

```
const int N = 5e5 + 5;
int n, m, l[N], r[N], x[N], y[N];
int low[N], dfn[N], idx, belong[N], num;
vector<PII> E[N];
bool vis[N];
stack <int> sk;
void tarjan(int x)
{
    low[x] = dfn[x] = ++idx;
    sk.push(x);
    vis[x] = 1;
    for (auto t : E[x])
    {
        int v = t.first;
        if (dfn[v])
        {
            if (vis[v]) low[x] = min(low[x], low[v]);
        }
        else
        {
            tarjan(v);
            if (vis[v]) low[x] = min(low[x], low[v]);
        }
    }
    if (low[x] == dfn[x])
    {
        int top; ++num;
        do
        {
            top = sk.top();
            vis[top] = 0; belong[top] = num;
            sk.pop();
        } while (top ^ x);
        
    }
}
vector <int> ans;
int ind[N], a[N];
void dfs(int x)
{
    if (vis[x]) return ;
    vis[x] = 1;
    for (auto t : E[x]) 
    {
        ans.pb(t.second);
        int v = t.first;
        if (vis[v]) continue;
        dfs(v);
    }
}
int Case = 0;
void solve()
{
    read(n, m);
    R(i, 1, m)
    {
        read(l[i], x[i], r[i], y[i]);
        if (x[i] == 1 && y[i] == 2) E[l[i]].pb({r[i], i});
        else if (x[i] == 2 && y[i] == 1) E[r[i]].pb({l[i], i});
    } 
    R(i, 1, n) if (!dfn[i]) tarjan(i);
    R(i, 1, n) vis[i] = 0;
    R(i, 1, m) if (x[i] == 2 && y[i] == 2) ans.pb(i); 
    R(i, 1, m)
    {  
        if (x[i] == 1 && y[i] == 2)
        {
            if (belong[l[i]] ^ belong[r[i]]) ++ind[belong[r[i]]];
        }
        if (x[i] == 2 && y[i] == 1)
        {
            if (belong[l[i]] ^ belong[r[i]]) ++ind[belong[l[i]]];
        }
    }
    R(i, 1, m)
    {
        if (x[i] != 2 || y[i] != 2) continue;
        if (!ind[belong[l[i]]]) dfs(l[i]);
        if (!ind[belong[r[i]]]) dfs(r[i]);
    }
    R(i, 1, n) if (!ind[belong[i]]) dfs(i);
    R(i, 1, m) if (x[i] == 1 && y[i] == 1) ans.pb(i);
    reverse(ans.begin(), ans.end());
    for (auto v : ans) a[l[v]] = x[v], a[r[v]] = y[v];
    int sum = 0;
    R(i, 1, n) sum += a[i];
    write(sum), ptc('\n');
    for (auto v : ans) write(v), ptc(' '); ptc('\n'); 
	ans.clear();
    idx = 0, num = 0;
    R(i, 0, n) belong[i] = 0, E[i].clear(), vis[i] = 0, low[i] = dfn[i] = a[i] = ind[i] = 0;
}
signed main() 
{
    int T = 1; 
    read(T); 
    while (T--) solve();
    return 0;
}
```
