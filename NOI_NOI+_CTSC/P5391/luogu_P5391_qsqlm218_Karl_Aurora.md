**[~~无耻地推销个人博客 qwq~~](https://www.luogu.com.cn/blog/ling-XAIqwq/solution-p5391)**

**[题目传送门](https://www.luogu.com.cn/problem/P5391)**

------------

## 题意

~~可持久化完全背包（确信）~~ $q$ 次操作，每次往序列末尾加入或删除一个物品，求每次操作后对这个序列跑完全背包的结果。

## 解法

树剖好题。

发现这题的时空限制分布极其不均匀，可以看出这题大概是要在空间上做文章。

由于每次跑完全背包 dp 时基本上整个 dp 数组都要被修改，因此一般的可持久化思路肯定是行不通的。

但是这道题没有要求在线，所以我们可以把整个操作树离线存下来，再考虑怎么在这个树上乱搞。

我们都知道在一条链上做背包问题的 dp 是可以通过滚动数组把空间压掉一位的，因为每个点的答案是从根节点开始做 dp 一直做到当前节点，那么我们当然希望可以把这样的路径分成尽可能少的几条链，链内用滚动数组来节省空间，到这里其实就可以看出这道题做法大概就是重链剖分了。

具体实现起来大概就是轻儿子转移时存到新空间里，重儿子则直接在父亲的空间里改，每次先转移所有的轻儿子再转移重儿子就能保证结果的正确性，而因为一条路径最多经过 $\Theta(\log n)$ 条轻边，所以顶多额外开 $\Theta(\log n)$ 个 dp 转移数组，重复利用一下空间复杂度就是 $\Theta(V \log n)$ 的，同时时间复杂度仍是正常的 $\Theta(Vn)$，可以过题。

最后代码如下：

```cpp
#include <bits/stdc++.h>
#define rt 0
#define maxn 20010
using namespace std;
struct side {int v, next;} sidelist[maxn];
int sidecnt, sidehead[maxn];
inline void buildside (const int &u, const int &v) {sidelist[++sidecnt] = {v, sidehead[u]}; sidehead[u] = sidecnt;}
int op[maxn], ans[maxn], c[maxn], w[maxn];
int q, V;
int cnt;
stack < int > st;
int dp[20][maxn];
int siz[maxn], heavy[maxn];
void dfs1(const int &x)
{
    siz[x] = 1; heavy[x] = -1;
    for (int i = sidehead[x]; i; i = sidelist[i].next)
    {
        int to = sidelist[i].v;
        dfs1(to);
        siz[x] += siz[to];
        if (heavy[x] == -1 || siz[to] > siz[heavy[x]]) heavy[x] = to;
    }
    return;
}
void dfs2(const int &x, const int &dep, const bool &is_heavy)
{
    if (is_heavy) for (int i = c[x]; i <= V; ++i) dp[dep][i] = max(dp[dep][i], dp[dep][i - c[x]] + w[x]);
    else 
    {
        for (int i = 0; i < c[x]; ++i) dp[dep][i] = dp[dep - 1][i];
        for (int i = c[x]; i <= V; ++i) dp[dep][i] = max(dp[dep - 1][i], dp[dep][i - c[x]] + w[x]);
    }
    ans[x] = dp[dep][V];
    for (int i = sidehead[x]; i; i = sidelist[i].next)
    {
        int to = sidelist[i].v;
        if (to != heavy[x]) dfs2(to, dep + 1, false);
    }
    if(heavy[x] != -1) dfs2(heavy[x], dep, true);
}
int main()
{
#ifndef ONLINE_JUDGE
    freopen("P5391.in", "r", stdin);
    freopen("P5391.out", "w", stdout);
#endif
    ios::sync_with_stdio(false); cin.tie(nullptr); cout.tie(nullptr);
    cin >> q >> V;
    st.emplace(rt);
    for (int i = 1; i <= q; ++i)
    {
        string str;
        cin >> str;
        if (str == "add")
        {
            ++cnt; buildside(st.top(), cnt); st.emplace(cnt);
            cin >> c[cnt] >> w[cnt];
        }
        else st.pop();
        op[i] = st.top();
    }
    dfs1(rt);
    dfs2(rt, 0, true);
    for (int i = 1; i <= q; ++i) cout << ans[op[i]] << endl;
    return 0;
}
```

至此，愉快 AC，完结撒花
