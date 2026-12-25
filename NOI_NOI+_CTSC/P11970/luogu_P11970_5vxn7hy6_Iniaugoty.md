~~本来懒得写了，看到答疑帖里说我的做法不是线性做法是卡过去的，这我当然不能忍。~~

不太一样的做法。根据实现，可以是大常数 $O(n)$，可以是小常数 $O(n \log n)$。~~因为瓶颈在排序上。~~

凸多边形三角剖分的一个性质是，把每一条边 $(u, v)$（钦定 $u \le v$）看成区间 $[u, v]$。那么所有的区间，要么不相交，要么仅在端点处相交。证明可以考虑归纳。

同时，按照区间之间的包含关系，可以建出一棵树，而且是（类似线段树的）二叉树。考虑图上剖出来的一个三角形 $(x, y, z)$ （钦定 $x \le y \le z$），那么从 $[x, z]$ 到 $[x, y]$ 和 $[y, z]$ 之间显然是二叉的。这同时也说明了，一个三角形的三条边，恰好对应某个结点和他的两个孩子。

比如样例就是这样的：

![zzy0618 AK IOI](https://cdn.luogu.com.cn/upload/image_hosting/1fdpxjg2.png)

怎么建出这个树呢。对于每个 $[l, r]$，我们要找到最小的区间 $[l', r']$ 使得 $[l, r] \subseteq [l', r']$，即 $l' \le l$ 且 $l'$ 最大，$r' \ge r$ 且 $r'$ 最小。这个东西，可以按照 $l$ 升序，$l$ 相同的按照 $r$ 降序，排序后用一个单调栈维护。使用桶排就能做到线性。

现在我们要在这棵树上移动，起点和终点是根或者叶子。有三种移动方式：从父亲走到孩子，但不能再走到另一个孩子上；从孩子走到父亲，也不能再走到另一个孩子上；直接走到兄弟，不能再走到父亲上。并且每一种移动都不能回头。

考虑进行一个贡献的拆，挂在每一次移动上。一个三角形 $(x, y, z)$ 会产生贡献的路径，起点和终点，一定在 $[x, y]$ 的子树，$[y, z]$ 的子树，整棵树去掉两个子树之外的部分，这三块之间。可以画个图来感受一下每种移动是 $\texttt L$ 还是 $\texttt R$。

![Luofeng_Nanami AK Igunareo](https://cdn.luogu.com.cn/upload/image_hosting/r6zdsau0.png)

例如 $[x, y] \to [y, z]$ 这样走，就是一个 $\texttt L$，$[y, z]$ 子树内的终点对 $[x, y]$ 子树内的起点做出贡献。预处理子数编号和，然后就变成了子树加的问题。做一个树上差分即可线性。

另外 $5$ 种情况类似，不一一赘述。

```cpp
#include <bits/stdc++.h>
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define dF(i, a, b) for (int i = (a); i >= (b); --i)

using namespace std;
typedef long long LL;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef pair<int, int> pii;
const int N = 2e6 + 5;

int n, m; LL ans1[N], ans2[N];

int id[N], st[N], tp, ls[N], rs[N], fa[N];
LL sum[N], sl[N], sr[N];
int buc[N], l[N], r[N], p[N], q[N];

int main() {
  // freopen("zyq.in", "r", stdin);
  // freopen("zyq.out", "w", stdout);
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  cin >> n, m = 2 * n - 3;
  F(i, 1, n) l[i] = i, r[i] = (i % n) + 1;
  F(i, 1, n - 3) cin >> l[n + i] >> r[n + i];
  F(i, 1, m) if (l[i] > r[i]) swap(l[i], r[i]);
  F(i, 1, m) ++buc[r[i]];
  F(i, 1, n) buc[i] += buc[i - 1];
  F(i, 1, m) p[buc[r[i]]--] = i;
  F(i, 1, n) buc[i] = 0;
  F(i, 1, m) ++buc[l[q[i] = p[i]]];
  F(i, 1, n) buc[i] += buc[i - 1];
  F(i, 1, m) p[buc[l[q[i]]]--] = q[i];
  st[tp = 1] = 1;
  F(i, 2, m) {
    while (tp && r[p[st[tp]]] < r[p[i]]) --tp;
    fa[i] = st[tp];
    if (l[p[st[tp]]] == l[p[i]]) ls[st[tp]] = i;
    else rs[st[tp]] = i;
    st[++tp] = i;
  }
  F(i, 1, m) sum[i] = (p[i] > n ? 0 : p[i]);
  dF(i, m, 1) sum[i] += sum[ls[i]] + sum[rs[i]];
  F(i, 1, m) if (fa[i])
    if (i == ls[fa[i]])
      sr[i] += sum[1] - sum[ls[fa[i]]] - sum[rs[fa[i]]],
      sl[1] += sum[i], sl[ls[fa[i]]] -= sum[i], sl[rs[fa[i]]] -= sum[i],
      sl[i] += sum[rs[fa[i]]];
    else
      sl[i] += sum[1] - sum[ls[fa[i]]] - sum[rs[fa[i]]],
      sr[1] += sum[i], sr[ls[fa[i]]] -= sum[i], sr[rs[fa[i]]] -= sum[i],
      sr[i] += sum[ls[fa[i]]];
  F(i, 1, m) sl[i] += sl[fa[i]], sr[i] += sr[fa[i]];
  F(i, 1, m) ans1[p[i]] = sl[i], ans2[p[i]] = sr[i];
  F(i, 1, n) cout << ans1[i] << " " << ans2[i] << "\n";
  return 0;
}
```
