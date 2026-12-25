又是一道包含了很多经典 trick 的题目。

---

看到操作 13，想到维护每个点周围的点的点权的 01 trie，操作 1 就是 01trie 全局加一，操作二就是查询全局异或和，也就是 [P6623 [省选联考 2020 A 卷] 树](https://www.luogu.com.cn/problem/P6623)。

但是这样显然是不正确的，因为这样操作 1 还会影响到父亲的父亲和儿子的儿子，儿子的儿子是无法维护的，我们应该换一种方式考虑。

这个做法做不了的原因是我们既维护了儿子的信息，又维护了父亲的信息，导致一个节点的信息改了需要操作很多的 01trie，我们不妨将一个 01trie 所需要维护的信息减少，一个 01trie 只维护其儿子的信息，那么就很好处理了，操作 1 只会修改自己和自己的父亲的父亲（父亲的父亲可以暴力修改），操作 3 可以查询儿子点权的异或和在和父亲异或一下即可。

现在我们来考虑操作 2，有了前面的铺垫这个操作就很简单了，我们发现操作 2 只会修改其父亲的 01 trie 的某一个数，我们直接暴力修改即可。

到这里我们还会遇到一个小问题，就是在暴力修改的时候，我们需要知道一个点的点权，每一次修改我们还要维护每一个点的点权。这里我们可以维护被 2 操作和 1 操作父亲单点加的点权，和因为 1 操作被父亲所加的点权，这两个数相加就是实际点权。

```cpp
#include <bits/stdc++.h>
#define Val(u) (u ? a[u] + af[fa[u]] : 0)

using namespace std;

const int kMaxN = 5e5 + 5, kL = 20, kMaxV = 2e7;

int n, m, a[kMaxN], af[kMaxN], fa[kMaxN], tot, root[kMaxN], nex[kMaxV][2], ss[kMaxV], sx[kMaxV];
//  a : 单点加的点权 / af : 1 操作加的点权 / ss : 子树和 / sx : 子树异或和
vector<int> g[kMaxN];

int NewNode() { return ++tot; }

void PushUp(int u) {
  ss[u] = ss[nex[u][0]] + ss[nex[u][1]];
  sx[u] = 2 * (sx[nex[u][0]] ^ sx[nex[u][1]]) + ss[nex[u][1]] % 2;
}

void Insert(int &u, int dep, int x) {
  !u && (u = NewNode());
  if (dep == kL) return (ss[u]++, sx[u] = 0, (void)0);
  Insert(nex[u][x >> dep & 1], dep + 1, x);
  PushUp(u);
}

void Delete(int u, int dep, int x) {
  if (dep == kL) return (ss[u]--, (void)0);
  Delete(nex[u][x >> dep & 1], dep + 1, x);
  PushUp(u);
}

void Replace(int u, int x, int y) {
  if (u) Delete(u, 0, x), Insert(u, 0, y);
}

void Change(int u, int dep) {  // +1
  if (!u || dep == kL) return;
  Change(nex[u][1], dep + 1);
  swap(nex[u][0], nex[u][1]);
  PushUp(u);
}

void Dfs(int u, int f) {
  fa[u] = f;
  for (int v : g[u]) {
    if (v != f) {
      Dfs(v, u), Insert(root[u], 0, a[v]);
    }
  }
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> n >> m;
  for (int i = 1, u, v; i < n; i++) {
    cin >> u >> v, g[u].push_back(v), g[v].push_back(u);
  }
  for (int i = 1; i <= n; i++) {
    cin >> a[i];
  }
  Dfs(1, 0);
  for (int o, x, y; m; m--) {
    cin >> o >> x;
    if (o == 1) {
      Change(root[x], 0), Replace(root[fa[fa[x]]], Val(fa[x]), Val(fa[x]) + 1), af[x]++, a[fa[x]]++;
    } else if (o == 2) {
      cin >> y, Replace(root[fa[x]], Val(x), Val(x) - y), a[x] -= y;
    } else {
      cout << (sx[root[x]] ^ Val(fa[x])) << '\n';
    }
  }
  return 0;
}
```
