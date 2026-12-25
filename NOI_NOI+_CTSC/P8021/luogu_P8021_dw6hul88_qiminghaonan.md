省流：目前的理论最优解和实际最优解，复杂度分析仍有改进空间。

前置知识：拟阵。

## 题意

二分图，$n$ 个左部点，每点连接右部的一个区间 $[l, r]$。每个左部点有一个权值，求所有合法匹配中，被匹配的左部点的最大权值和。

## 算法

首先可以注意到，可选的左部点集构成一个拟阵的独立集，因此可以使用拟阵贪心算法。注意它并不依赖于区间连边这个性质。

:::info[拟阵独立集三条性质的证明]

显然独立集的前两条性质是满足的。现在假设存在独立集满足 $|I_1| < |I_2|$，分别对应匹配 $W_1,W_2$。现在构造一个新图，先放入 $W_1$ 的边（染成红色），再放入 $W_2$ 的边（染成蓝色），考虑新图的连通块形状：显然每个点的度数至多为二，故连通块是单点、回路或路径。因为红蓝色边是匹配，无论是回路还是路径中，红蓝色边都会交替出现。因为蓝色边比红色边多，所以必然存在路径的第一条边和最后一条边都是蓝色。现在把这条路径红蓝反色，可以发现红色边仍然是匹配，并且对应回独立集之后，相当于 $I_1$ 新加入了一个属于 $I_2$ 的元素，即独立集的扩张性得到了证明。

:::

然后考虑新增点的时候如何判断独立。显然应当动态维护一个匹配，然后尝试增广。每次直接 DFS 是可行的，单次时间复杂度 $O(n)$，总体 $O(n^2)$，且常数较小，完全足以通过本题，这也是之前的最优解。

能否优化？注意到，复杂度瓶颈是寻找增广路太慢了，这启发我们每次沿最短路增广。如何维护？考虑到交错树访问的右部点一定组成一个区间，可以用线段树维护右部点的区间上，目前匹配到该区间里的左部点中，最小的 $l$ 和最大的 $r$，不断迭代即可做到每次将交错树延伸到尽可能远，这保障找到的一定是最短增广路，并且复杂度是增广路长度乘以 $O(\log n)$。

但是，如果找不到增广路，就必须访问整棵交错树，这显然是 $O(n)$ 的。如果想改进，必须在每次失败的时候记录一些信息防止同一个地方反复有贡献。注意到失败意味着当前的 $[l, r]$ 满足其中每一个点都被匹配，且匹配的区间包含于 $[l, r]$。这时候不可能有新的区间匹配到 $[l, r]$ 里。将这段区间里的点标记。那么，如果一次增广得到的新点全部被标记，就不需要进一步增广了，因为接下来无论如何增广都逃不出被标记的点。在此之前，每一次增广都会使得将被标记的点至少多一个，这意味着无效增广最多 $O(n)$ 次。用并查集维护每个点右侧下一个没被标记的点，即可做到 $O(n \log n)$ 总复杂度。

这算法看上去就是乱搞，但是根据 [arXiv:1707.06063](https://arxiv.org/abs/1707.06063) [cs.DS]，增广路的总长是 $O(n \log^2 n)$，这意味着算法的总时间复杂度是 $O(n \log^3 n)$。注意到那篇文章的推导不依赖于区间连边这个性质，所以可能可以进一步改进分析。但是我不会。

## 实现

这个算法虽然理论复杂度优秀，但是因为大常数和本题的小数据范围，和 $O(n^2)$ 的算法拉不开差距，不过还能勉强抢下最优解。

:::info[代码]

```cpp
#include <iostream>
#include <algorithm>
#include <span>
#include <ranges>
#include <tuple>
#include <numeric>
using namespace std;
int const N = 5005;
int n, ans, tp, R, ufds[N];
pair<int, int> stk[N];
struct pirate {
  int l, r, c;
  int t;
} p[N];
struct node {
  int lmn, rmx, space;
} tr[5 * N];
void pushup(int x) {
  tr[x].lmn = p[tr[2 * x].lmn].l < p[tr[2 * x + 1].lmn].l ? tr[2 * x].lmn : tr[2 * x + 1].lmn;
  tr[x].rmx = p[tr[2 * x].rmx].r > p[tr[2 * x + 1].rmx].r ? tr[2 * x].rmx : tr[2 * x + 1].rmx;
  tr[x].space = tr[2 * x].space ? tr[2 * x].space : tr[2 * x + 1].space;
}
void maketree(int x, int l, int r) {
  if (l == r) {
    tr[x].lmn = tr[x].rmx = N - 1;
    tr[x].space = l;
  } else {
    int mid = l + (r - l) / 2;
    maketree(2 * x, l, mid);
    maketree(2 * x + 1, mid + 1, r);
    pushup(x);
  }
}
typedef tuple<int, int, int> tiii;
tiii bind_(const tiii& a, const tiii& b) {
  return {p[get<0>(a)].l < p[get<0>(b)].l ? get<0>(a) : get<0>(b), 
          p[get<1>(a)].r > p[get<1>(b)].r ? get<1>(a) : get<1>(b), 
          get<2>(a) ? get<2>(a) : get<2>(b)};
}
tiii query(int ql, int qr, int x, int l, int r) {
  if (qr < l || ql > r) return {N - 1, N - 1, 0};
  if (ql <= l && qr >= r) return {tr[x].lmn, tr[x].rmx, tr[x].space};
  int mid = l + (r - l) / 2;
  return bind_(query(ql, qr, 2 * x, l, mid), query(ql, qr, 2 * x + 1, mid + 1, r));
}
tiii query(int ql, int qr) {
  return query(ql, qr, 1, 1, R);
}
void update(int q, int pos, int x, int l, int r) {
  if (l == r) {
    tr[x].lmn = tr[x].rmx = pos;
    tr[x].space = 0;
    return;
  }
  int mid = l + (r - l) / 2;
  q <= mid ? update(q, pos, 2 * x, l, mid) : update(q, pos, 2 * x + 1, mid + 1, r);
  pushup(x);
}
void update(int q, int pos) {
  return update(q, pos, 1, 1, R);
}
int fnd(int x) {
  return ufds[x] == x ? x : (ufds[x] = fnd(ufds[x]));
}
bool covered(int ql, int qr) {
  return fnd(ql) > qr;
}
void cover(int ql, int qr) {
  for (int x = fnd(ql); x <= qr; ufds[x] = x + 1, x = fnd(x + 1)) continue;
}
int main() {
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin >> n;
  span crew(p, p + n);
  for (auto& t: crew) {
    cin >> t.l >> t.r >> t.c;
    t.r--;
  }
  R = ranges::max(crew | views::transform(&pirate::r));
  p[N - 1].l = N;
  p[N - 1].r = 0;
  maketree(1, 1, R);
  iota(ufds, ufds + N, 0);
  ranges::sort(crew, greater{}, &pirate::c);
  for (int i = 0; i < n; i++) {
    int l = p[i].l, r = p[i].r;
    stk[0] = make_pair(i, i);
    tp = 1;
    for (;;) {
      auto [llpos, rrpos, okt] = query(l, r);
      if (okt) {
        while (tp) {
          tp--;
          int pos = (okt < p[i].l ? stk[tp].first : stk[tp].second);
          update(okt, pos);
          swap(okt, p[pos].t);
        }
        ans += p[i].c;
        break;
      }
      int ll = p[llpos].l, rr = p[rrpos].r;
      if (ll < l && covered(ll, l - 1)) ll = l;
      if (rr > r && covered(r + 1, rr)) rr = r;
      if (ll == l && rr == r) {
        cover(l, r);
        break;
      } else {
        stk[tp++] = make_pair(llpos, rrpos);
        l = ll;
        r = rr;
        continue;
      }
    }
  }
  cout << ans << endl;
}
```
:::
