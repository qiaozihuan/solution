纯谢特。

## Solution

首先肯定是若干棵内向基环树，先把环处理出来。

我们对于每个环上的节点向下 dfs，进行树上启发式合并。我们用哈希表记录深度和物品编号，合并中，如果遇到了同样深度的物品，那么就是在当前节点碰撞，然后把这些物品的答案记成当前节点，并且叉掉它们。

这里的深度是初始位置到环的距离，环上节点的深度为 $0$。假设当前节点为 $x$，一个物品的初始深度为 $d$，那么它到达 $x$ 的时间就是 $d-dep_x$。所以同样深度的物品肯定同时到达，深度不同的物品肯定不会在树上碰撞。

注意一个点可能有三个及以上的物品同时到达，不能碰到两个就直接删掉这个深度，否则第三个又会被留下来。这里先把这个深度对应的编号设成 $0$，表示当前点已经有这个深度的物品碰撞了，后面再合并进来的同深度物品也直接叉掉。等当前点的所有孩子都合并完，再统一把这些深度删掉，不继续往上传。

然后树上的部分就处理完了。但是环上的点先不要合并它的各棵子树，把剩下的物品分别拿出来，再加上环上原来就有的物品。因为一个环上节点可能已经有物品转过来了，此时即使有两个物品同时从树上下来，也需要把环上的那个一起撞掉，所以这部分留到后面一起处理。

现在考虑环上的碰撞。我们看出来，两个物品一旦在环上错开了位置，后面每秒都往前走一步，肯定永远也碰不到。那么我们就需要把可能碰到的物品放在一起处理。

这里考虑一个比较直接的做法：假设物品不会销毁，让所有物品都从初始位置往前跳一个足够大的步数 $T$。这里取 $T=2^{21}-1$ 就够了，肯定所有物品都已经在环上了。

如果两个物品可能在环上碰撞，那么它们碰到之后的路线肯定完全相同，所以跳完之后的位置肯定相同。反过来，如果跳完之后的位置相同，那么等它们都进入环之后，位置也肯定相同，因为在环上往前走是可以倒推的。所以我们直接按照跳完之后的位置分组就行了。

假设一个物品的初始深度为 $d$，入环点为 $x$，那么它前 $d$ 步走到 $x$，后面还需要从 $x$ 跳 $T-d$ 步。预处理倍增，直接跳即可。

因为 $T=2^{21}-1$，它的低 $21$ 位都是 $1$，所以 $T-d$ 恰好就是把 $d$ 的低 $21$ 位取反。实现的时候枚举这些位，遇到 $d$ 的这一位为 $0$ 就跳对应的步数，然后把这个物品放进最后到达的节点的集合里。

然后每一组按照初始深度从小到大排序，也就是按照入环时间排序。我们维护一个之前进环、但是还没有碰撞的物品编号，初始为空。

对于同一个深度的物品一起处理。由于分组位置和入环时间都相同，它们的入环点也肯定相同。假设这一批只有一个物品，那么之前没有留下物品就把它留下来，否则就把它和之前留下的物品一起叉掉，碰撞位置就是这一批的入环点。

如果这一批有两个及以上的物品，那么它们全部叉掉。如果之前还留着一个物品，也一起叉掉，碰撞位置同样是这一批的入环点。处理完之后，之前留下的物品就清空了。

这样每一组始终最多只有一个还活着的物品，直接扫一遍就做完了。最后没有记录碰撞位置的物品输出 cycle，剩下的输出记录的坐标。

设 $n=r\times c$，$m$ 为题目中的 $n$。哈希表启发式合并期望 $O(n+m\log m)$，倍增预处理 $O(n\log n)$，分组跳跃 $O(m\log n)$，排序总共 $O(m\log m)$。所以总时间复杂度期望为 $O(n\log n+m\log m)$，空间复杂度为 $O(n\log n+m)$。

## Code

```cpp
#include <bits/stdc++.h>

using namespace std;

const int kMaxN = 1e6 + 1, kMaxL = 21;

bool msk[kMaxN];
int r, c, n, m, fr[kMaxN], fk[kMaxN], to[kMaxN][kMaxL], fa[kMaxN], d[kMaxN];
vector<int> g[kMaxN], del;
vector<pair<int, int>> ff[kMaxN];
vector<pair<pair<int, int>, int>> v[kMaxN];
unordered_map<int, int> f[kMaxN];
struct Node {
  int x, y;
} p[kMaxN];

int id(int i, int j) {
  return (i - 1) * c + j;
}

int find(int x) {
  while (fa[x] != x) {
    fa[x] = fa[fa[x]];
    x = fa[x];
  }
  return x;
}

void merge(int x, int y) {
  if (f[fr[x]].size() < f[fr[y]].size()) {
    swap(fr[x], fr[y]);
  }
  for (auto i : f[fr[y]]) {
    auto it = f[fr[x]].find(i.first);
    if (it != f[fr[x]].end()) {
      if (it->second) {
        fk[it->second] = x;
        it->second = 0;
        del.push_back(i.first);
      }
      fk[i.second] = x;
    } else {
      f[fr[x]][i.first] = i.second;
    }
  }
  unordered_map<int, int>().swap(f[fr[y]]);
}

void dfs(int x) {
  for (int i : g[x]) {
    if (!msk[i]) {
      d[i] = d[x] + 1;
      dfs(i);
    }
  }
}

void redfs(int x, int d) {
  for (int i : g[x]) {
    if (!msk[i]) {
      redfs(i, d + 1);
    }
  }
  del.clear();
  for (int i : g[x]) {
    if (!msk[i]) {
      if (d != 0) {
        merge(x, i);
      } else {
        for (auto j : f[fr[i]]) {
          ff[x].push_back(j);
        }
      }
    }
  }
  for (int i : del) {
    f[fr[x]].erase(i);
  }
}

int jump(int x, int d) {
  for (int i = 0; i < kMaxL; i++) {
    if (!(d & (1 << i))) {
      x = to[x][i];
    }
  }
  return x;
}

void back(int x) {
  cout << (x - 1) / c << ' ' << (x - 1) % c << '\n';
}

int main() {
  ios::sync_with_stdio(0);
  cin.tie(0);
  cin >> r >> c >> m, n = r * c;
  for (int i = 1; i <= r; i++) {
    string s;
    cin >> s;
    for (int j = 1; j <= c; j++) {
      char ch = s[j - 1];
      to[id(i, j)][0] = id(i + (ch == 'v' ? 1 : (ch == '^' ? -1 : 0)), j + (ch == '<' ? -1 : (ch == '>' ? 1 : 0)));
    }
  }
  for (int j = 1; j < kMaxL; j++) {
    for (int i = 1; i <= n; i++) {
      to[i][j] = to[to[i][j - 1]][j - 1];
    }
  }
  iota(fa + 1, fa + n + 1, 1);
  iota(fr + 1, fr + n + 1, 1);
  for (int i = 1; i <= n; i++) {
    g[to[i][0]].push_back(i);
    int fx = find(i), fy = find(to[i][0]);
    if (fx == fy) {
      int p = to[i][0];
      while (p != i) {
        msk[p] = 1;
        p = to[p][0];
      }
      msk[p] = 1;
    } else {
      fa[fx] = fy;
    }
  }
  for (int i = 1; i <= n; i++) {
    if (msk[i]) {
      dfs(i);
    }
  }
  for (int i = 1; i <= m; i++) {
    cin >> p[i].x >> p[i].y, p[i].x++, p[i].y++;
    int x = id(p[i].x, p[i].y);
    f[x][d[x]] = i;
  }
  for (int i = 1; i <= n; i++) {
    if (msk[i]) {
      redfs(i, 0);
      for (auto j : f[fr[i]]) {
        ff[i].push_back(j);
      }
      for (auto j : ff[i]) {
        int p = jump(i, j.first);
        v[p].push_back({j, i});
      }
    }
  }
  for (int i = 1; i <= n; i++) {
    sort(v[i].begin(), v[i].end());
    int lst = 0;
    for (int j = 0; j < (int)v[i].size(); ) {
      int k = j + 1;
      while (k < (int)v[i].size() && v[i][k].first.first == v[i][j].first.first) {
        k++;
      }
      if (lst || k - j > 1) {
        int x = v[i][j].second;
        if (lst) {
          fk[lst] = x;
        }
        for (int l = j; l < k; l++) {
          fk[v[i][l].first.second] = x;
        }
        lst = 0;
      } else {
        lst = v[i][j].first.second;
      }
      j = k;
    }
  }
  for (int i = 1; i <= m; i++) {
    if (fk[i] == 0) {
      cout << "cycle\n";
    } else {
      back(fk[i]);
    }
  }
  return 0;
}
```
