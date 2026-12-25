注意 $n$ 应当是大于 $2$ 的。

首先可以先思考没有孤立点并且每次删点之后连通块个数不变的情况，就是说图中没有割点。

这个时候你可以通过所有照片的连通块个数和大小推出原图的信息，下面介绍怎么推。

记 $c_x$ 为原图中大小是 $x$ 的连通块个数，$f_x$ 为所有照片中大小为 $x$ 的连通块总个数。

你考虑 $f_x$ 无非就是从大小为 $x$ 或 $x + 1$ 的连通块贡献来的。

$$f_x = c_x\times(n - x) + c_{x+1}\times(x+1)$$

这个你倒着就能做了。

这个东西提示了我们应该从割点和最大的连通块去入手。

首先考虑有孤立点的时候，你判断一个照片删除了孤立点的话将他加个一就是答案对吧。

那么怎么判断删除的是不是孤立点呢？

我们考虑每个点会被删除一次，那么每个边应该会被删除两次对吧。

所以原图边数就是 $\frac{\sum m}{n - 2}$，你拿着这个对比照片中的边数即可。

那么现在我们只剩下了每个连通块大小都 $\ge 2$ 的情况。

你考虑这样的连通块一定会有 $\ge 2$ 个非割点对吧，那么每次删除非割点的时候我们的连通块个数并不会改变。

我们考虑最大的连通块，这个大小和个数都是很好知道的。

现在我们是可以很好区分一件事情的，就是说我们删的点是否是**最大连通块内部的点**。

如果删的不是，那么我们可以将照片中最大连通块都去掉，将所有这些照片构成一个新的集合，就可以递归到子问题了！

细节比较多哦，比如说当前就剩一个连通块，剩下连通块都是一样的。

```cpp
#include <bits/stdc++.h>
#define rep(i, a, b) for(int i = (a); i <= (b); i ++ )
#define repf(i, a, b) for(int i = (a); i >= (b); i -- )
using namespace std;
typedef long long ll;
const int N = 305;
int n; vector<int> v[N]; int F[N];
int vis[N];
int dfs(int u)
{
    if(vis[u]) return 0; int res = 1; vis[u] = 1;
    for(int x : v[u]) res += dfs(x);
    return res;
}
multiset<int> S[N]; int mi[N]; set<int> st; set<int> f;
int C[N];
int main()
{
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    cin >> n; int M = 0;
    rep(o, 1, n)
    {
        int m; cin >> m; rep(i, 1, n) v[i].clear(); M += m; mi[o] = m;
        rep(i, 1, m)
        {
            int x, y; cin >> x >> y;
            v[x].push_back(y), v[y].push_back(x);
        } memset(vis, 0, sizeof vis);
        rep(i, 1, n - 1) if(! vis[i]) 
        {
            int x = dfs(i);
            S[o].insert(x); st.insert(x);
        }
    } M /= (n - 2);
    rep(i, 1, n) if(mi[i] == M) 
    {
        S[i].insert(1);
        cout << S[i].size() << '\n';
        for(int x : S[i]) cout << x << ' ';
        return 0;
    } multiset<int> ans; rep(i, 1, n) f.insert(i);
    while(! f.empty())
    {
        int sz = f.size(); int mx = 0;
        for(auto x : f) mx = max(mx, *S[x].rbegin()); int cnt = 0;
        if(mx + 1 == sz) { ans.insert(sz); break; }
        for(auto i : f)
        {
            C[i] = S[i].count(mx); int c = C[i];
            cnt = max(cnt, c);
        } vector<int> v;
        for(auto i : f)
        {
            if(C[i] == cnt)
            {
                rep(o, 1, cnt) S[i].erase(-- S[i].end());
            }
            else v.push_back(i);
        }
        if(v.empty())
        {
            rep(i, 1, cnt + 1) ans.insert(mx);
            break;
        }
        for(int x : v) f.erase(x);
        rep(i, 1, cnt) ans.insert(mx);
    }
    cout << ans.size() << '\n';
    for(int x : ans) cout << x << ' ';
    return 0;
}   
```
