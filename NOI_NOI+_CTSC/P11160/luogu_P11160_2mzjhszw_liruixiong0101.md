一道综合了很多经典 trick 的题目。

---

前两个操作比较普通，首先考虑第四个操作，看到异或，我们可以想到使用 01trie 维护，又有 $\operatorname{lowbit}$，我们可以想到从低到高建 01trie。

我们先抛开第三种操作不管，只考虑一二四操作，插入删除在 01trie 上很好维护，第四种操作，我们可以在 trie 树上尽量选和 $y$ 二进制位相同的子树走，如果那一颗子树是空的，那么当前的深度就是答案。

我们再来考虑第三种操作，容易发现其本质就是子树加 $v$ （模 $2^{64}$）操作，这个操作有点复杂，我们先从全局加 $1$ 操作开始。

全局加 $1$，就会使得每个数的奇偶性改变，所以我们需要交换根的两颗子树（这其实就相当于全局异或 $1$），但是还需要考虑进位，进位就相当于在根的 $1$ 子树上加 $1$，以此类推。所以全局加 $1$，就是将 trie 树上将右链的所有结点从下到上依次交换左右子树。这样总共的时间复杂度就是 $\mathcal{O}(q\log V)$。

接下来考虑全局加 $v$，我们使用打标记的方式完成这个操作，首先在根上打上加 $v$ 标记，下传标记需要分类讨论一下：如果 $v$ 是偶数，那么就将左右子树分别打上 $\dfrac v2$ 的标记；如果 $v$ 是奇数，就执行一次全局加 $1$，将 $v$ 变为偶数后下传标记，这样的时间复杂度是 $\mathcal{O}(q\log^2 V)$，但是有一种方法，就是在下传标记时，若 $v$ 为奇数，将右子树多打上 $1$ 的标记，然后交换左右子树，这样的时间复杂度就是 $\mathcal{O}(q\log V)$ 的了。

最后考虑子树加 $v$，由于 $v$ 可能不能整除 $2^k$，也就是说不能在子树上直接打上加 $\dfrac{v}{2^k}$ 的标记，所以还是只能考虑在根上打标记。我们可以直接将这颗子树通过线段树分裂的方式分裂，然后在新的子树上打标记，最后合并，这样就实现了该操作，总时间复杂度 $\mathcal{O}(q\log V)$。

---

代码如下：
```cpp
#include <bits/stdc++.h>

using namespace std;
using UI = unsigned int;

const int kMaxN = 2.5e5 + 5, kL = 32;

int n, o, k, tot, root, nex[2 * kMaxN * kL][2], siz[2 * kMaxN * kL];
UI x, v, laz[2 * kMaxN * kL];

int NewNode() { return (tot++, nex[tot][0] = nex[tot][1] = siz[tot] = laz[tot] = 0, tot); }

void PushUp(int u) { siz[u] = u ? siz[nex[u][0]] + siz[nex[u][1]] : 0; }

void AddTag(int u, UI k) { u && (laz[u] += k); }

void PushDown(int u) {
  AddTag(nex[u][0], laz[u] / 2);
  AddTag(nex[u][1], laz[u] / 2);
  if (laz[u] & 1) {
    AddTag(nex[u][1], 1);
    swap(nex[u][0], nex[u][1]);
  }
  laz[u] = 0;
}

void Insert(int &u, int dep, UI x) {
  !u && (u = NewNode());
  if (dep == kL) return (siz[u]++, (void)0);
  PushDown(u);
  Insert(nex[u][x >> dep & 1], dep + 1, x);
  PushUp(u);
}

void Delete(int &u, int dep, UI x) {
  if (dep == kL) return (siz[u]--, (void)0);
  PushDown(u);
  Delete(nex[u][x >> dep & 1], dep + 1, x);
  PushUp(u);
}

int Merge(int u, int v, int dep) {
  if (!u || !v) return u | v;
  if (dep == kL) return (siz[u] += siz[v], u);
  PushDown(u), PushDown(v);
  nex[u][0] = Merge(nex[u][0], nex[v][0], dep + 1);
  nex[u][1] = Merge(nex[u][1], nex[v][1], dep + 1);
  return (PushUp(u), u);
}

void Split(int u, int dep, int &x, int &y, UI c, int k) {  // __lg(lowbit(x ^ c)) >= k, x += v
  if (!u) {
    x = y = 0;
    return;
  }
  PushDown(u);
  if (dep == k) {
    x = 0, y = u;
    return;
  }
  x = u, y = NewNode();
  int now = c >> dep & 1;
  Split(nex[u][now], dep + 1, nex[x][now], nex[y][now], c, k);
  nex[x][now ^ 1] = nex[u][now ^ 1];
  PushUp(x), PushUp(y);
}

int Query(int u, int dep, UI x) {
  PushDown(u);
  return siz[nex[u][x >> dep & 1]] ? Query(nex[u][x >> dep & 1], dep + 1, x) : dep;
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0);
  for (cin >> n; n; n--) {
    cin >> o >> x;
    if (o == 1) {
      Insert(root, 0, x);
    } else if (o == 2) {
      Delete(root, 0, x);
    } else if (o == 3) {
      cin >> k >> v;
      static int a, b;
      Split(root, 0, a, b, x, k);
      AddTag(b, v), root = Merge(a, b, 0);
    } else {
      cout << (1LL << Query(root, 0, x)) << '\n';
    }
  }
  return 0;
}
```
