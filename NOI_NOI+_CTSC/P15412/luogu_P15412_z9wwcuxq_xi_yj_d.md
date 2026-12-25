### 题目描述
维护一个初始为空的序列 $A$，有 $m$ 次操作。

在序列末尾插入 $x$，并计算下式对 $998244353$ 取模的结果：

$$\sum_{i=1}^n \left[\max_{j=i}^nA_j\neq A_i\right]\left[\min_{j=i}^nA_j\neq A_i\right]\left[\max_{j=i}^nA_j\neq A_n\right]\left[\min_{j=i}^nA_j\neq A_n\right]A_i.$$

同时支持回溯，强制在线。
### 算法 1
观察题面，发现对于每次插入操作，若 $A_i$ 可以产生贡献，需要满足 $A_i$ 和 $A_n$ 既不是区间 $[i,n]$ 的最大值也不是最小值。

- 对于插入操作，直接从后往前枚举 $i$，计算后缀最大最小值，然后按照题意计算答案。
- 对于回溯操作，我们可以在每次操作完毕后直接把数组存下来，回溯时直接复制。

时间复杂度 $O(m^2)$，空间复杂度 $O(m^2)$，期望得分 $12$。
### 算法 2
考虑如何高效处理插入操作。

计算合法的 $A_i$ 比较困难，所以我们尝试计算非法的 $A_i$ 之和。显然若 $A_i$ 非法，需要满足以下条件之一：

- $A_i$ 是区间 $[i,n]$ 的最大值或最小值。
- $A_n$ 是区间 $[i,n]$ 的最大值或最小值。

先考虑怎么处理第一条限制。我们开两个元素单调不增/单调不减的单调栈，如果 $A_i$ 在栈内，说明它一定是区间 $[i,n]$ 的最大/最小值。通过在单调栈上计算前缀和，可以 $O(1)$ 求出某点之前非法值之和。

再考虑怎么处理第二条限制。显然从最后一个严格大于/小于 $A_n$ 的元素到 $A_n$ 这段区间都是非法的，单调栈上二分后简单容斥就可以求出答案，读者可以自行画图理解。

因为上述算法是在线的，所以可以通过特殊性质 A。

时间复杂度 $O(m\log m)$，空间复杂度 $O(m)$，期望得分 $24$。
### 算法 3
接下来考虑特殊性质 B。

我们把每个状态抽象为点，使用并查集维护相同版本。对于第 $i$ 个操作：
- 如果 $op_i=2$，将 $i$ 加入 $x_i$ 所在集合。
- 否则由 $i$ 向 $i-1$ 所在集合连边。

于是我们就建出了操作树，在操作树上 dfs，就相当于把回溯操作改为了撤销操作。

需要注意的是直接撤销总复杂度为 $O(mn)$，这是因为单调栈的插入最坏是 $O(n)$ 的。所以我们要考虑优化插入的过程。

但其实我们在弹出栈顶的时候，只关心栈顶位置，不用真的删除栈顶后面的元素，所以二分栈顶，随后修改即可。

这么做单次插入的时间复杂度就是 $O(\log n)$ 的。因为我们每次只会修改 $O(1)$ 个值，所以用另一个栈记录操作就可以单次 $O(1)$ 撤销。

时间复杂度 $O(m\log m)$，空间复杂度 $O(m)$，期望得分 $44$。
### 算法 4
考虑继续优化算法 3。

因为题目要求在线进行回溯操作，所以我们要使用可持久化数据结构维护算法 3 的操作。

具体来说，我们需要实现如下操作：

- 单点修改。
- 查询某个值的前驱后继。
- 查询某个位置的值。

使用可持久化线段树并二分的时间复杂度 $O(m\log ^2m)$，空间复杂度 $O(m\log m)$，期望得分 $12\sim36$。

使用可持久化线段树上二分或可持久化平衡树的时间复杂度 $O(m\log m)$，空间复杂度 $O(m\log m)$，期望得分 $36\sim76$。

上述算法代码复杂，时空常数较大，难以通过此题。
### 算法 5
我们试着从另一个角度优化算法 3。

算法 3 之所以无法强制在线，是因为它修改了上一个版本的值，我们重新考虑要实现的操作：

- 删除某个位置后的所有值，随后在末尾插入一个数。
- 查找最后一个满足某条件的位置。
- 可持久化。

既然需要可持久化，那么我们考虑插入一个点时向在上个版本查询到的前驱连边，如此即可对每个单调栈建立操作树，从树根到某节点的路径就是任意版本的单调栈了。

然而这么做会导致我们无法在单调栈上二分。

但其实没有关系，因为很多时候二分和倍增是可以相互替代的，所以我们只需要使用树上倍增就可以了。

时间复杂度 $O(m\log m)$，空间复杂度 $O(m\log m)$，期望得分 $100$。
### 算法 6
「斜二倍增」是树上算法的“新优选”。

可以把空间优化到 $O(m)$，~~而且跑得飞快~~，期望得分 $100$。

```
#include<bits/stdc++.h>
using namespace std;
const int mod = 998244353;
const int N = 1e6 + 6;
const int K = 3;
int f[N], pre[2][N][K], sum[3][N], a[N];
int get(int x) {
  return f[x] == x ? f[x] : f[x] = get(f[x]);
}
template<typename T>
int blift(int pre[][K], int x, T&&check) {
  int lst = -1;
  auto chk = [&](int x) {
    if(lst == x) return 0;
    if(check(x)) return 1;
    lst = x; return 0;
  };
  while(!chk(x)) {
    if(!chk(pre[x][1])) x = pre[x][1];
    else x = pre[x][0];
  }
  return x;
}
void init(int pre[][K], int x, int fa) {
  pre[x][0] = fa;
  if(pre[fa][2] == pre[pre[fa][1]][2]) {
    pre[x][1] = pre[pre[fa][1]][1];
    pre[x][2] = pre[fa][2] + 1;
  } else pre[x][1] = fa, pre[x][2] = 1;
}
int main() {
  cin.tie(0) -> sync_with_stdio(0);
  int m, o, lastans = 0, fa = 0; cin >> m >> o;
  for(int i = 1; i <= m; i++) {
    int op, x; cin >> op >> x; x ^= o * lastans;
    if(op == 1) {
      a[i] = x, sum[2][i] = (sum[2][fa] + x % mod) % mod;
      auto link = [&](auto pre, auto sum, auto&&chk) {
        init(pre, i, blift(pre, fa, chk)), sum[i] = (sum[pre[i][0]] + x % mod)%mod;
      };
      link(pre[0], sum[0], [&](int y){return y == 0 || a[y] >= x;});
      link(pre[1], sum[1], [&](int y){return y == 0 || a[y] <= x;});
      int p[2];
      p[0] = blift(pre[0], i, [&](int y){return y == 0 || a[y] > x;});
      p[1] = blift(pre[1], i, [&](int y){return y == 0 || a[y] < x;});
      bool t = p[0] < p[1];
      p[t] = blift(pre[t], i, [&](int y){return y <= p[!t];});
      cout << (lastans = (0ll + sum[2][p[!t]] + mod - sum[0][p[0]] + mod - sum[1][p[1]]) % mod) << '\n';
      fa = f[i] = i;
    } else fa = f[i] = get(x);
  }
  return 0;
}
```
