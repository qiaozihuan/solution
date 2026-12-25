### 前言
既然权值线段树可以在一定程度上取代普通平衡树，而且权值线段树有着很好的性质：可持久化，所以我们可以选择使用主席树来完成本题。

## 算法介绍

在本题中，可持久化权值线段树的作用在于处理某版本的集合中的数在任意区间 $[l, r]$ 内出现的次数。

由于需要处理不同版本的答案，所以需要对此进行可持久化操作。

我们先复习一下权值线段树如何解决全局第 $k$ 大，与求数 $x$ 在其中的排名。

全局第 $k$ 大我们可以利用线段树上二分解决：

```cpp
// l：当前节点的左端点，r：当前节点的右端点。
// x：要求的当前节点内的第 x 大。
int ls[N], rs[N], sum[N];
int kth(int k, int l, int r, int x){
  if(l == r) return l;
  int mid = l + r >> 1;
  int lsiz = sum[ls[k]];
  if(lsiz >= x) return kth(ls[k], l, mid, x); // x 比左儿子节点拥有的数的个数要小，说明答案在左节点中
  else return kth(rs[k], mid + 1, r, x - lsiz);// 此情况说明答案在右儿子节点中，且为右儿子节点中的第 x - sum[ls[k]] 大。
}
```

数 $x$ 在全局中的排名也可以在树上做二分，比较简单。

```cpp
int rnk(int k, int l, int r, int x){
  if(l == r) return 1;
  int mid = l + r >> 1;
  if(x <= mid) return rnk(ls[k], l, mid, x);
  else return rnk(rs[k], mid + 1, r, x) + sum[ls[k]];
}
```

然后我们再看可持久化操作。

有且仅有往版本 $v$ 中加（或删）数 $x$（详见注释）：

```cpp
// k 表示当前版本在区间 [l, r] 的节点编号
// pre 表示原版本在区间 [l, r] 的节点编号
// x 表示要删或是要添加的数
// v = 1 表示要添加，v = -1 表示要删
// 其实跟主席树板子区别不大
void modify(int &k, int pre, int l, int r, int x, int v){
  k = ++num; ls[k] = ls[pre], rs[k] = rs[pre], sum[k] = sum[pre] + v;
  if(l == r) return;
  int mid = l + r >> 1;
  if(x <= mid) modify(ls[k], ls[pre], l, mid, x, v);
  else modify(rs[k], rs[pre], mid + 1, r, x, v);
}
```

然后就只剩下操作 5 和操作 6 没有处理了。

我们思考一下数 $x$ 的前驱和后继在集合中的排名应该是什么？

我们令 $x$ 的排名为 $p$，则 $x$ 的前驱的排名是 $p - 1$。

我们令 $x + 1$ 的排名为 $p'$，则 $x$ 的后继排名就是 $p'$。想想为什么。

注意判断能不能取到后继，即条件： $p'$ 要小于所求版本中的数的个数，或是 $p$ 要大于 $0$。

这样我们就讲完了所有的操作。

## 正确性证明：

权值线段树的操作是严格 $O(\log A)$ 的，其中 $A$ 表示值域大小，在本题中 $A = 2\times 10^9$，所以我们可以在 $O(n\log A)$ 的时间复杂度下完成所有的操作。

至于空间复杂度，由于使用了动态开点，每次最多开 $\log A$ 个节点，所以空间复杂度是最坏 $O(n\log A)$ 的。

## 代码实现

发现题目中有负数，所以我们在存储数的时候可以都加上 $10^9 + 1$（同时避免 $0$ 的出现），然后涉及到取出树中的数时，只要减去 $10^9 + 1$ 就行了。

参考代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 5e5 + 5, maxn = 1e9 + 1;

int rt[N];
int ls[N << 6], rs[N << 6], sum[N << 6], num;

//已在前文明确这些函数

void modify(int &k, int pre, int l, int r, int x, int v);

int rnk(int k, int l, int r, int x);

int kth(int k, int l, int r, int x);

int query(int k, int l, int r, int x){ //数 x 出现的次数，用于在删除时判断是否存在这个数
  if(l == r) return sum[k];
  int mid = l + r >> 1;
  if(x <= mid) return query(ls[k], l, mid, x);
  else return query(rs[k], mid + 1, r, x);
}

void solve(){
  int n; cin >> n;
  for(int i = 1; i <= n; i++){
    int id, op, x; cin >> id >> op >> x;
    if(op == 1) {
      modify(rt[i], rt[id], 1, maxn * 2, x + maxn, 1);
    } else if(op == 2) {
      rt[i] = rt[id]; if(query(rt[i], 1, maxn * 2, x + maxn) == 0) continue;
      modify(rt[i], rt[id], 1, maxn * 2, x + maxn, -1);
    } else if(op == 3) {
      rt[i] = rt[id]; cout << rnk(rt[i], 1, maxn * 2, x + maxn) << '\n';
    } else if(op == 4) {
      rt[i] = rt[id]; cout << kth(rt[i], 1, maxn * 2, x) - maxn << '\n';
    } else if(op == 5) {
      rt[i] = rt[id]; int rk = rnk(rt[i], 1, maxn * 2, x + maxn) - 1;
      if(rk == 0) cout << -(1ll << 31) + 1 << '\n';
      else cout << kth(rt[i], 1, maxn * 2, rk) - maxn << '\n';
    } else {
      rt[i] = rt[id]; int rk = rnk(rt[i], 1, maxn * 2, x + maxn + 1) - 1;
      if(rk == sum[rt[i]]) cout << (1ll << 31) - 1 << '\n';
      else cout << kth(rt[i], 1, maxn * 2, rk + 1) - maxn << '\n';
    }
  }
}

signed main(){
  int t = 1;
  //cin >> t;
  while(t--){
    solve();
  }
  return 0;
}
```
