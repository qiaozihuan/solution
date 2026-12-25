# [P6665 [清华集训 2016] Alice 和 Bob 又在玩游戏](https://www.luogu.com.cn/problem/P6665)

让我们构想一个场景吧。这十分有助于我们的训练！    
就好比说，某天机房 1 的小 Z 想到了一道博弈论题目。

## 题目描述

小 Z 想到的题目长这样：   

给你一个有根树组成的森林，每次删一条根链，删除后不改变祖先关系。不能删的人输。两人博弈，问谁会赢。

$1\leq n\leq \color{red}10^6$。

## 解法说明

小 Z 马上发觉这是一个公平组合游戏，所以只需对每棵树算 SG 值即可，暴力计算可以达到 $\Theta(n^2)$。

小 Z 构造了一棵树：

![](https://cdn.luogu.com.cn/upload/image_hosting/ogmwsqef.png)

这棵树的后继状态 SG 值集合为 $\{0,2,3\}$，这说明：不能直接通过某节点孩子的 SG 值，算出该节点的 SG 值。但是我们可以利用后继状态 SG 值的集合！记 $S_u$ 为单独看 $u$ 的子树，其后继状态 SG 值的集合。

若将“删除根链”看作以下两步骤先后进行：
  1. 删掉根节点；
  2. 从剩下的树中选出**至多**一个，将其某条根链删除。

则该问题拥有子结构的性质，不难写出以下转移：

$$\displaystyle
\operatorname{SG}(u) = \operatorname{mex}\{S_u\} \\
T = \bigoplus_{v\in \operatorname{son}(u)}\operatorname{SG}(v) \\
S_u = \bigcup_{v\in \operatorname{son}(u)}\bigcup_{x\in S_v}\{x\oplus\operatorname{SG}(v)\oplus T\}\cup\{T\}
$$

这里 $v\in \operatorname{son}(u)$ 意思是 $v$ 是 $u$ 的孩子节点。

这个式子的意义十分直观：
  1. 将 $S_v$ 内元素全体异或 $\operatorname{SG}(v)$;
  2. 将所有 $S_v$ 合并到 $S_u$；
  3. 将 $0$ 插入到 $S_u$；
  4. 将 $S_u$ 内元素全体异或 $T$。

上述过程涉及所有操作只有插入、查询 $\operatorname{mex}$、合并及全体异或，容易利用 01-Trie 实现。  
时间复杂度 $\Theta(n\log n)$。

## 代码实现

```cpp line-numbers
#include <algorithm>
#include <cstdio>
#include <numeric>
#include <vector>

constexpr int N = 1e6 + 5, L = 19;

int cnt, root[N];

struct Tr {
  void init() { ch[0] = ch[1] = xor_tag = siz = 0; }
  
  int& lc() { return ch[0]; }
  int& rc() { return ch[1]; }
  
  void merge(Tr l, Tr r) { siz = l.siz + r.siz; }
  
  int ch[2], xor_tag, siz;
} tr[N * L];

void update(int id) { tr[id].merge(tr[tr[id].lc()], tr[tr[id].rc()]); }

void xor_all(int v, int id) {
  if (id) tr[id].xor_tag ^= v;
}

void pushdown(int id, int dep) {
  if (dep < 0) return;
  auto& xor_tag = tr[id].xor_tag;
  if ((xor_tag >> dep) & 1) std::swap(tr[id].lc(), tr[id].rc());
  xor_tag &= (1 << dep) - 1;
  xor_all(xor_tag, tr[id].lc());
  xor_all(xor_tag, tr[id].rc());
  xor_tag = 0;
}

void insert(int v, int& id, int dep = L) {
  if (!id) tr[id = ++cnt].init();
  if (dep < 0) { tr[id].siz = 1; return; }
  pushdown(id, dep);
  insert(v, tr[id].ch[(v >> dep) & 1], dep - 1);
  update(id);
}

int query_mex(int id, int dep = L) {
  if (!id) return 0;
  if (dep < 0) return tr[id].siz;
  pushdown(id, dep);
  return tr[tr[id].lc()].siz == (1 << dep) ?
            query_mex(tr[id].rc(), dep - 1) + (1 << dep)
          : query_mex(tr[id].lc(), dep - 1);
}

void merge(int& l, int r, int dep = L) {
  if (!r) return;
  if (!l) { l = r; return; }
  if (dep < 0) {
    tr[l].siz |= tr[r].siz;
    return;
  }
  pushdown(l, dep);
  pushdown(r, dep);
  merge(tr[l].lc(), tr[r].lc(), dep - 1);
  merge(tr[l].rc(), tr[r].rc(), dep - 1);
  update(l);
}

bool vis[N];
int T, n, m, a[N];
std::vector<int> g[N];

void dfs(int u) {
  vis[u] = true;
  int xr = 0;
  for (auto&& v : g[u]) {
    if (vis[v]) continue;
    dfs(v);
    auto sg = query_mex(root[v]);
    xr ^= sg;
    xor_all(sg, root[v]);
    merge(root[u], root[v]);
  }
  xor_all(xr, root[u]);
  insert(xr, root[u]);
}

int main() {
  // ？？？干嘛…… 
  scanf("%d", &T);
  while (T--) {
    scanf("%d %d", &n, &m);
    std::fill(vis + 1, vis + n + 1, false);
    for (int i = 1; i <= n; ++i) g[i].clear();
    cnt = 0;
    std::fill(root + 1, root + n + 1, 0);
    for (int i = 1, u, v; i <= m; ++i) {
      scanf("%d %d", &u, &v);
      g[u].push_back(v);
      g[v].push_back(u);
    }
    int sg = 0;
    for (int i = 1; i <= n; ++i)
      if (!vis[i]) {
        dfs(i);
        sg ^= query_mex(root[i]);
      }
    puts(sg ? "Alice" : "Bob");
  }
}
```

## 后日谈

小 Z 把这题拿给机房 1 里的小 R 看，结果被秒了。  
小 R：还好吧，就是线段树合并一下。  
然后小 Z 就把题目扔到了自己的出题团里面。

几周后，小 R 随机跳题，跳到 P6665。  
小 R：秒了……？这个是不是小 Z 想出来的那道博弈论？  
（展示之，机房 1 充满了快活的空气）  
小 R 跑到机房 2。  
小 R：大事不好了，你看看 P6665。   
小 Z：好。【逗号】，【问号】？  
（展示之，机房 2 充满了快活的空气）  

哎呀这个小 Z 是谁呢，好难猜啊。   
哎呀这个小 Z 是谁呢，好难猜啊。   
哎呀这个小 Z 是谁呢，好难猜啊。
