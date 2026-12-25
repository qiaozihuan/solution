蒟蒻使用野生的 dijskra 算法和 stl 容器。

# 分析

题设要求求出 $s$ 到 $t$ 的所有可能最短路径，采用（野生的）dijskra 算法并记录路径。

在改造的野生 dijskra 算法中，大概思路如下:
1. 使用堆优化，堆顶则为当前最短路径长度最短的，对于未使用其更新过的节点，用它尝试更新其邻接点的最短路径长度。
2. 若其邻接点新得到的路径长度小于它当前的最短路径长度，说明取得更短路，更新路径。
3. 若其邻接点新得到的路径长度等于它当前的最短路径长度，说明有另几种方式，增加路径。

对于序对 $(a,b)$ 的要求，翻译为：
1. $a$ 和 $b$ 覆盖所有路径（对于任意一条最短路，要么经过 $a$ 要么经过 $b$）。
2. $a$ 和 $b$ 不能同时出现在同一条路径中。

其余的东西都在代码里了。

不过注意本题有个坑点就是在于 $t$ 不能到达时，应该取 $t \times (t-1)/2$ ，但是对于 $t\times (t-1)$，long long可能溢出，故应该先除。

# 个人代码

```cpp
#include <iostream>
#include <vector>
#include <unordered_map>
#include <set>
#include <queue>
using namespace std;
#define ll long long
const ll N = 5e4 + 10;
const ll M = 2 * N;
ll head[N], to[M], nxt[M], wei[M], tot = 0;
void add(ll a, ll b, ll w)
{
    to[++tot] = b;
    nxt[tot] = head[a];
    head[a] = tot;
    wei[tot] = w;
}
vector<vector<ll>> ways[N];//ways[i]:到i点的所有可行最短路
struct node
{
    ll dis;
    ll num;
    bool operator<(node b) const
    {
        return dis > b.dis;
    }
};
void dij(ll root)//dijskra算法，寻找以root点出发的到所有其他点的最短路径
{
    priority_queue<node> que;//使用堆优化
    ll miniLen[N];
    for (ll i = 0; i < N; i++)
        miniLen[i] = 1e12;
    bool used[N]{0};//是否用过i号节点进行更新
    ways[root].push_back(vector<ll>{root});
    que.push({0, root});
    while (!que.empty())
    {
        //使用队头进行更新
        node top = que.top();
        que.pop();
        if (used[top.num])
            continue;
        for (ll i = head[top.num]; i; i = nxt[i])
            if (top.dis + wei[i] == miniLen[to[i]])
            {
                for (vector<ll> t : ways[top.num])//增加这条路径
                {
                    ways[to[i]].push_back(t);
                    ways[to[i]].back().push_back(to[i]);
                }
            }
            else if (top.dis + wei[i] < miniLen[to[i]])//重置更新到这点的最短路
            {
                ways[to[i]].clear();
                miniLen[to[i]] = top.dis + wei[i];
                for (vector<ll> t : ways[top.num])
                {
                    ways[to[i]].push_back(t);
                    ways[to[i]].back().push_back(to[i]);
                }
                que.push({top.dis + wei[i], to[i]});
            }
        used[top.num] = true;
    }
}

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    ll n, m, s, t;
    cin >> n >> m >> s >> t;
    for (ll i = 0; i < m; i++)
    {
        ll a, b, c;
        cin >> a >> b >> c;
        add(a, b, c);
        add(b, a, c);
    }
    dij(s);
    if (ways[t].empty())//特判t不能到达的情况：所有点都可以
    {
        //此处如果不先除，则会有精度溢出的问题！！
        if (n & 1)
            cout << (n - 1) / 2 * n;
        else
            cout << n / 2 * (n - 1);
        return 0;
    }
    set<ll> appeared;//记录最短路中出现的节点
    unordered_map<ll, ll> varNum; // varNum[i]: i在最短路中的出现的次数/多少条最短路中经给i
    for (auto x : ways[t])
    {
        for (ll y : x)
        {
            ++varNum[y];
            appeared.insert(y);
        }
    }
    unordered_map<ll, set<ll>> varWith;//varWith[i]:和i同时出现过的元素集合
    for (auto x : ways[t])
    {
        for (auto y = x.begin(); y != x.end(); y++)
            for (auto z = y + 1; z != x.end(); z++)
            {
                varWith[*y].insert(*z);
                varWith[*z].insert(*y);
            }
    }
    set<pair<ll, ll>> pairs;//储存可能的序对(a,b)
    //1. a和b没有同时出现  2. a和b覆盖所有路径
    for (auto a : appeared)//FAQ:此处不用for(auto [a,_]:varNum)的原因：unordered_map只要查询不到mp[i]就会插入一个{i,默认数据类型}的键值对，会产生不合预期的错误
        for (ll b = 1; b <= n; b++)
            if (a != b && varWith[a].count(b) == 0 && varNum[b] + varNum[a] == ways[t].size())
            {
                pairs.insert(make_pair(a, b));
                pairs.insert(make_pair(b, a));
            }
    cout << pairs.size() / 2;

    return 0;
}
```
