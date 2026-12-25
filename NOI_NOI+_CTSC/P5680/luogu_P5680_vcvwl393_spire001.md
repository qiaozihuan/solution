## P5680 题解

### 题目大意
这个题有必要仔细的讲解一下题目意思。

首先这个题目给你一个图，但是这个图只有 $n - 1$ 条边是有用的，题目让你找到到根节点最近的路径构成的图，当然如果距离相等就取字典序小的。

然后有两类点，投放区域，非投放区域，可以理解为关键点和非关键点。

每次询问有两种，第一种，给一些点，关键点变非关键点，非关键点边关键点。

这个直接维护一个数组，$O(num)$ 修改即可。

第二种是让你输出最小代价。其实题目意思就是你可以通过付出边权的代价，让这些点以及其所有子节点被阻碍。

### 题目分析
乍一看，这询问不就是虚树模板题 P2495 吗？ 没做过也没关系因为两题区别很小。

但是这个题和 P2495 有所不同，后者的删除代价是两点间的最小边权，而这里是边权和。

我们设计状态 $dp_i$ 表示**这个节点的子节点**全部满足题意的最小代价。

题目已经说过了大本营不可能是关键点，所以状态设计没有疏漏。

类似 P2495 转移方程比较简单。

如果这个点是关键点，那你必须花费这条路的边权代价，如果不是关键点，那么你可以选择删掉这条边，或者直接继承子节点的状态。用公式表示就是：
$$
dp_u = \sum_{v\in son_u} \min_{e\in G}\{dp_v, W_e\}
$$

然后就变成了模拟加虚树模板了。

### AC 代码
```cpp
#include <iostream>
#include <cstring>
#include <algorithm>
#include <vector>
#include <cassert>
#include <queue>

using namespace std;

typedef long long LL;

constexpr int N = 100010;
int n, m, k, T;

struct node
{
  int next, to, w;
} e[N << 1], e1[N << 1];
int head[N], es, son[N], dfn[N], top[N], fa[N], siz[N], dep[N], tot, es1, head1[N];
void bian(int u, int v, int w)
{
  e[++es] = {head[u], v, w};
  head[u] = es;
  return;
}
void bian1(int u, int v, int w)
{
  e1[++es1] = {head1[u], v, w};
  head1[u] = es1;
  return;
}
int wi[N];
struct vm
{
  int nm, val;

  bool operator<(const vm Q) const { return val > Q.val; }
};
int dis[N], pre[N];
bool box[N];

void dfs1(int u)
{
  siz[u] = 1; dfn[u] = ++tot;
  for (int i = head[u]; i; i = e[i].next)
  {
    int v = e[i].to;
    if (v == fa[u])
      continue;
    fa[v] = u;
    dep[v] = dep[u] + 1;
    dis[v] = dis[u] + e[i].w;
    dfs1(v);
    if (siz[son[u]] < siz[v])
      son[u] = v;
    siz[u] += siz[v];
  }
  return;
}
void dfs2(int u, int tp)
{
  top[u] = tp;
  if (son[u])
    dfs2(son[u], tp);
  for (int i = head[u]; i; i = e[i].next)
  {
    int v = e[i].to;
    if (v != son[u] && v != fa[u])
      dfs2(v, v);
  }
  return;
}

int LCA(int x, int y) // 树剖求 LCA
{
  while (top[x] != top[y])
  {
    if (dep[top[x]] < dep[top[y]])
      swap(x, y);
    x = fa[top[x]];
  }
  return dep[x] <= dep[y] ? x : y;
}

void get_path(int pos) // 获取路径
{
  while (box[pos] && pre[pos])
  {
    bian(pre[pos], pos, wi[pos]);
    bian(pos, pre[pos], wi[pos]);

    box[pos] = false;
    pos = pre[pos];
  }
}
void dij() // 最短路加前驱，把树求出来
{
  memset(dis, 127, sizeof dis);
  dis[k] = 0;
  priority_queue<vm> q;
  q.push({k, 0}); // 注意根节点是 k 不是自行钦定的 1

  while (!q.empty())
  {
    int u = q.top().nm;
    q.pop();

    if (box[u])
      continue;
    box[u] = true;

    for (int i = head[u]; i; i = e[i].next)
      if (const int v = e[i].to; (dis[v] > (LL)dis[u] + e[i].w || (dis[v] == (LL)dis[u] + e[i].w && pre[v] > u)))
      {
        pre[v] = u;
        wi[v] = e[i].w;
        dis[v] = dis[u] + e[i].w;
        q.push({ v, dis[v] });
      }
  }
}

int tp[N], tmp[N], cnt, dp[N];

void dfs(int u, int f)
{
  int res = 0;

  for (int i = head1[u]; i; i = e1[i].next)
    if (const int v = e1[i].to; v != f)
    {
      dfs(v, u);
      if (tp[v])
        res += e1[i].w;
      else
        res += min(dp[v], e1[i].w);
    }
  
  head1[u] = 0; // 记得清空虚树
  dp[u] = res;
  
  return;
}

int main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cout.tie(nullptr);

  cin >> n >> m >> k >> T;

  for (int i = 1; i <= m; i++)
  {
    int u, v, w;
    cin >> u >> v >> w;
    bian(u, v, w);
    bian(v, u, w);
  }

  dij();

  memset(head, 0, sizeof head);
  es = 0;

  for (int i = 1; i <= n; i++)
    get_path(i);
  
  dep[k] = 1; dis[k] = 0;
  dfs1(k); dfs2(k, k);

  auto cmp = [](const int A, const int B) { return dfn[A] < dfn[B]; };

  while (T--)
  {
    int cmd; cin >> cmd;

    if (cmd == 0)
    {
      int num; cin >> num;

      for (int i = 1; i <= num; i++)
      {
        int x; cin >> x;
        tp[x] = !tp[x]; // 直接修改
      }
    }
    else 
    {
      int num; cin >> num; es1 = cnt = 0;
      vector <int> tar(num + 1);
      tar[0] = k;
      for (int i = 1; i <= num; i++)
        cin >> tar[i];
      sort(tar.begin(), tar.end(), cmp); // 二次排序建虚树
      for (int i = 0; i != num; i++)
      {
        tmp[++cnt] = tar[i];
        tmp[++cnt] = LCA(tar[i], tar[i + 1]);
      }
      tmp[++cnt] = tar[num];

      sort(tmp + 1, tmp + cnt + 1, cmp);
      cnt = unique(tmp + 1, tmp + cnt + 1) - tmp - 1;

      for (int i = 1; i != cnt; i++)
      {
        int lca = LCA(tmp[i], tmp[i + 1]);
        bian1(lca, tmp[i + 1], dis[tmp[i + 1]] - dis[lca]);
        bian1(tmp[i + 1], lca, dis[tmp[i + 1]] - dis[lca]);
      }

      dfs(k, 0); // 树型 dp

      if (dp[k])
        cout << dp[k] << '\n';
      else 
        cout << "-1\n";
    }

  }

  return 0;
}

```
