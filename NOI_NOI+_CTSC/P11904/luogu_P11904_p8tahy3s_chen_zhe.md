这是官方题解由 DeepSeek-Reasoner 转为简体中文后的文章。

## Subtask 1 : 输入是一棵有向树

----

可以观察到，汽车从 $$s$$ 开始出发、走到 $$t$$ 的过程中一定都要待在 $$t$$ 的祖先上。
- 因此，只需要将 $$s$$ 到 $$t$$ 的路径抓出来，数有几个会产生「分支」的点就是所需要花费的硬币数。

----

## Subtask 2 : 输入是有向无环图

----

讲到有向无环图，自然就会想到能不能拓扑排序后动态规划看看？
- 令 $$\text{dp}_u$$ 为从节点 $$u$$ 出发时，至少要备妥几个硬币才能确保汽车会走到节点 $$t$$。
- base case: $$\text{dp}_t = 0$$、$$\text{dp}_x = \infty$$ 对于所有走不到 $$t$$ 的点 $$x$$。

----

$$\text{dp}_u$$ 的答案为何？
- 若选择花一枚硬币，对于 $$u$$ 指向的那些点，选择 dp 值最小的点走肯定最好。
    - 因此，$$\min_{(u, v)\in E}\{\text{dp}_v + 1\}$$ 可以用来更新 $$\text{dp}_u$$。
- 若选择让 AI 随机走，对于 $$u$$ 指向的那些点，那最差的情况下 AI 会不小心走到 dp 值最大的点。
    - 因此，$$\max_{(u, v)\in E}\{\text{dp}_v\}$$ 可以用来更新 $$\text{dp}_u$$。

----

结论，$$\text{dp}_u = \min\{\max_{(u, v)\in E}\{\text{dp}_v\}, \min_{(u, v)\in E}\{\text{dp}_v + 1\}\}$$
- 可拓扑排序后做到 $$O(n + m)$$。

----

## Subtask 3 : $$n \leq 100, m \leq 1000$$

----

图上有了环之后就不能 DP 了？
- 试着想想看 Dijkstra 在做些什么？

----

最短路的 DP：$$\text{dp}_u = \min_{(u, v)\in E}\{\text{dp}_v + w(u, v)\}$$
- 当 $$w(u, v) \geq 0$$，也就是边权都非负时，dijkstra 就可以找到一个好的计算顺序。
- 只要依次计算出来的 dp 值非严格递增，就可以确保转移顺序！

----

因此，套用 Dijkstra 的想法，我们沿用 Subtask 2 时写出的 DP 式，每次找出当前 DP 值最小的那个点，就可以确定他的 DP 值。
- 这是因为这个点的值已经不可能更小了！

----

不过这题好像又有点不一样？
- 考虑这张图

![](https://cdn.luogu.com.cn/upload/image_hosting/abmhi8lk.png)

- 1, 2 的 DP 值在计算出来之前，我们无从用 Subtask 2 的 DP 式得出他是 0！
- 这似乎是因为他们互相转移了。

----

问题回到原点了吗？
- 考虑一下已经计算出所有答案的理想状态，可以发现有些点的最佳策略是花钱、有些点的最佳策略是让 AI 随机。
- 那么其实有这样的 DP 计算顺序：
    - DP 值为 0（终点）$$\leftarrow$$ DP 值为 0（随机游走）$$\leftarrow$$ DP 值为 1（花钱）$$\leftarrow$$ DP 值为 1（随机游走）$$\leftarrow$$ DP 值为 2（花钱）$$\leftarrow$$ DP 值为 2（随机游走）......

----

如果 DP 值为 $$x$$（随机游走）以前的 DP 值都已经计算完毕，那么要如何计算出 DP 值为 $$x+1$$（花钱）的点？
- 肯定会有一些未知值的点分别各自指向一个 DP 值为 $$x$$ 的随机游走点，这些点肯定最佳只能是 $$x+1$$。

----

如果 DP 值为 $$x$$（花钱 or 终点）以前的 DP 值都已经计算完毕，那么要如何计算出 dp 值为 $$x$$（随机游走）的点？
- 这时候就有趣了，因为随机游走的点其实会互相走到，这时候正确的做法其实是「直接对每个点模拟一遍看看」。
- 模拟什么？模拟这个点随机游走的情况下，会不会走到无法走到终点 $$t$$ 的点。
- 如果不会，那为什么不就让他随机走就好？**反正当前的 dp 值最大也就 $$x$$**，因此这个点的最佳策略势必为随机游走，且 dp 值为 $$x$$。

----

基于以上两种 case，根据数学归纳法，我们可以证明其正确性。

----

如何实现？
- 按照先前提到的计算顺序计算。
- 对于花钱成 DP 值 $$x$$ 的 case，很简单，更新所有没有值的、有指到 $$x+1$$ 的点就好。
- 对于随机游走得到 DP 值 $$x$$ 的 case，对每个点花 $$O(n+m)$$ 模拟 DFS 一遍，总共花费 $$O(n(n+m))$$。
- 总共有至多 $$O(n)$$ 种种类需要计算（注意到答案最多也就 $$n-2$$），因此总共的时间复杂度为 $$O(n^2(n+m))$$。

## Subtask 4 : $$n\leq 300, m\leq 30000$$

----

如何进一步优化？
- 对于随机游走得到 DP 值 $$x$$ 的 case，对每个点花 $$O(n+m)$$ 模拟 DFS 一遍，这步好像就是瓶颈，不能全部的点一起算吗？
- 可以！

----

在反图上对所有「无法走到终点 $$t$$ 的点」往回做 DFS。
- 碰到已经计算出 DP 值的点就停下来。
- 如此一来，剩下被 DFS 到的点就是那些随机游走还有可能走不到 $$t$$ 的点！
- 我们进一步将时间优化到了 $$O(n(n + m))$$，已经足以通过本题。

```cpp
#include <iostream>
#include <queue>
#include <vector>
#include <utility>
using namespace std;

const int MAXN = 3005;

vector<int> G[MAXN], RG[MAXN];
int reachable[MAXN], ans[MAXN];
int done[MAXN], vis[MAXN];

void dfs(int u, int *tag) 
{
    tag[u] = 1;
    for (int i : RG[u])
        if (!tag[i])
            dfs(i, tag);
}

int main() 
{
    ios::sync_with_stdio(0), cin.tie(0);
    int n, m, s, t;
    cin >> n >> m;
    while (m--) 
    {
        int u, v;
        cin >> u >> v;
        G[u].push_back(v);
        RG[v].push_back(u);
    }
    cin >> s >> t;

    int remain = n;

    fill_n(ans + 1, n, n + 1);
    dfs(t, reachable);
    for (int i = 1; i <= n; i++)
        if (!reachable[i])
            done[i] = 1, --remain;

    auto relax = [&](int u, int d) 
    {
        if (ans[u] > d) 
        {
            ans[u] = d;
        }
    };

    auto random_walk = [&](int current) 
    {
        fill_n(vis + 1, n, 0);
        for (int i = 1; i <= n; i++)
            if (reachable[i] && done[i])
                vis[i] = 1;
        for (int i = 1; i <= n; i++)
            if (!reachable[i] && !vis[i])
                dfs(i, vis);
        for (int i = 1; i <= n; i++)
            if (!done[i] && !vis[i])
                relax(i, current);
    };

    relax(t, 0);
    while (remain > 0) 
    {
        int best = -1, best_val = n + 2;
        for (int i = 1; i <= n; i++)
            if (!done[i]) 
            {
                if (best_val > ans[i])
                    best = i, best_val = ans[i];
            }
        done[best] = 1, --remain;
        for (int i : RG[best])
            relax(i, ans[best] + 1);
        random_walk(ans[best]);
    }

    if (ans[s] == n + 1) cout << "-1\n";
    else cout << ans[s] << "\n";
}
```

# 方法二

----

## Subtask 2 : 输入是有向无环图

----

设 $$\text{dp}_u$$ 为节点 $$u$$ 至终点 $$t$$ 至少需要花的代币数。初始一样设
$$\text{dp}_u = \begin{cases}0,&\text{if }u = t,\\\infty,&\text{otherwise.}\end{cases}$$

----

考虑一个节点 $$u$$，并设 $$u$$ 连到 $$v_1, v_2, \ldots, v_k$$，并不失一般性地假定 $$\text{dp}_{v_1} \le \text{dp}_{v_2} \le \ldots \le \text{dp}_{v_k}$$，则
1. 若 $$\text{dp}_{v_1} = \text{dp}_{v_k} = w$$，则因为 $$u$$ 不管下一步走到哪里都得花 $$w$$ 枚代币，可知 $$\text{dp}_u = \text{dp}_{v_1}$$。
2. 若 $$\text{dp}_{v_1} < \text{dp}_{v_k}$$，可知 $$\text{dp}_u = \text{dp}_{v_1}+1$$。

整体时间复杂度为 $$O(n+m)$$。

----

## Subtask 4 : $$n\leq 300, m\leq 30000$$

----

Subtask 2 的转移式会成立，靠的是输入的图没有环这件事。如果输入有环，我们先用强连通分量 ([strongly connected component](https://en.wikipedia.org/wiki/Strongly_connected_component), SCC) 分解，把环缩掉不就好了？！

假定我们已经做好了 SCC 分解，并考虑其中一个强连通块 $$C$$，试着计算 $$C$$ 内部所有节点的 $$\text{dp}$$ 值。

----

设 $$C$$ 连到外部的节点有 $$v_1, v_2, \ldots, v_k$$，并不失一般性地假定 $$\text{dp}_{v_1} \le \text{dp}_{v_2} \le \ldots \le \text{dp}_{v_k}$$。
1. 若 $$\text{dp}_{v_1} = \text{dp}_{v_k} = w$$，则因为「在不花代币的情况下，从 $$C$$ 中的任意节点 $$u$$ 出发，离开 $$C$$ 后都得花上 $$w$$ 枚代币」，可知 $$\text{dp}_u = \text{dp}_{v_1}$$。
2. 如果 $$\text{dp}_{v_1} < \text{dp}_{v_k}$$ 呢？假定连到 $$v_1$$ 的是 $$C$$ 中的 $$u_1$$，则因为「在不花代币的情况下，从 $$u_1$$ 随便走，运气不好的话离开 $$C$$ 的第一个点可能是 $$v_k$$」，可知 $$\text{dp}_{u_1} = \text{dp}_{v_1}+1$$。

----

上述的情况 2 只算出了 $$C$$ 的其中一个点 $$u_1$$ 的 $$\text{dp}$$ 值。当 $$C$$ 包含三个以上的点时，$$C-u_1$$ 可能不再是强连通了，只能重新计算 $$C-u_1$$ 的 SCC 分解。

![](https://cdn.luogu.com.cn/upload/image_hosting/4mm2scr1.png)

----

每算出一个 $$\text{dp}$$ 值时，可能就需要重做一次 SCC 分解，总时间复杂度与前一个方法同为
$$O(n)\times O(n+m) = O(n(n+m)).$$

```cpp
#include<algorithm>
#include<utility>
#include<vector>
#include<cstdio>
using namespace std;

constexpr int INF = 1'000'000'000;

void tsr_get(vector<int> *dag, vector<bool> &vis, int u, vector<int> &tsr){
   vis[u] = true;
   for(int v: dag[u]) if(!vis[v]){
      tsr_get(dag, vis, v, tsr);
   }
   tsr.push_back(u);
}

void scc_collect(vector<int> *grev, vector<bool> &vis, int u, vector<int> &scc){
   vis[u] = true;
   scc.push_back(u);
   for(int v: grev[u]) if(!vis[v]){
      scc_collect(grev, vis, v, scc);
   }
}

int main(){
   int n, m;
   scanf("%d%d", &n, &m);
   vector<vector<int>> g(n);
   while(m-- > 0){
      int u, v;
      scanf("%d%d", &u, &v);
      --u; --v;
      g[u].push_back(v);
   }
   int s, t;
   scanf("%d%d", &s, &t);
   --s; --t;
   g[t].clear();
   vector<bool> vis(n);
   vector<int> ts;
   for(int u=0; u<=n-1; ++u) if(!vis[u]){
      tsr_get(g.data(), vis, u, ts);
   }
   vis.flip();
   reverse(ts.begin(), ts.end());
   vector<vector<int>> grev(n);
   for(int u=0; u<=n-1; ++u) for(int v: g[u]){
      grev[v].push_back(u);
   }
   vector<vector<int>> scc;
   vector<int> scc_no(n);
   for(int u: ts) if(!vis[u]){
      scc.push_back({});
      scc_collect(grev.data(), vis, u, scc.back());
      for(int v: scc.back()){
         scc_no[v] = (int)scc.size()-1;
      }
   }
   vector<int> ans(n, INF);
   while(!scc.empty()){
      vector<int> c = move(scc.back()); scc.pop_back();
      if(c[0] == t){
         ans[t] = 0; scc_no[t] = -1;
         continue;
      }
      int id = scc_no[c[0]], ans_min = INF, ans_max = -INF, u_min = -1;
      for(int u: c) for(int v: g[u]) if(scc_no[v] != id){
         if(ans_min > ans[v]){
            ans_min = ans[v];
            u_min = u;
         }
         ans_max = max(ans_max, ans[v]);
      }
      if(u_min==-1 || ans_min==ans_max){
         for(int u: c){
            ans[u] = ans_min;
            scc_no[u] = -1;
         }
         continue;
      }
      ans[u_min] = ans_min+1;
      scc_no[u_min] = -1;
      if(c.size() == 1){
         continue;
      }
      for(int u: c){
         vis[u] = false;
      }
      vis[u_min] = true;
      ts.clear();
      for(int u: c) if(!vis[u]){
         tsr_get(g.data(), vis, u, ts);
      }
      for(int u: ts){
         vis[u] = false;
      }
      reverse(ts.begin(), ts.end());
      for(int u: ts) if(!vis[u]){
         scc.push_back({});
         scc_collect(grev.data(), vis, u, scc.back());
         for(int v: scc.back()){
            scc_no[v] = (int)scc.size()-1;
         }
      }
   }
   printf("%d\n", ans[s]<INF? ans[s]: -1);
}
```

## Bonus？

----

本题有没有足够简单的做法能够进一步优化时间复杂度，也是我们很在意的点。
- 若仔细观察，会发现所有复杂度优化的瓶颈在于以下动态数据结构问题：
    - 动态删点 or 动态删边
    - 快速检测到那些无法被固定源点 $$u$$ 走到的点
- 这个问题是图论上著名的 dynamic reachability 的特殊情况，经过简单的搜索后，我们还没有找到足够快速又适合竞赛程序的算法。
