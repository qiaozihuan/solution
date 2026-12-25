里面的图片来自 jiangly 老师讲课时画的图。

这篇题解的思考路程是顺~的，虽然不确定是不是有些奇怪。

“事实上这样转化后还是很难做。”这句话前面的应该都是 jiangly 老师讲的，后面的是自己补出来的。

tang（二声）题。

---


请先确保你没有读错题目。

每次修改操作会对前缀最小值中后面的一些节点产生影响。而且每次修改，就是找到一个前缀最小值，改为 $x$，之后的所有前缀最小值都向后移一位（最后一个前缀最小值直接移走）。如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/mjsqyzgr.png)

事实不止如此。这些变换，还可能导致出现一些新的前缀最小值。设 $f_i$ 表示 $[1,i-1]$ 中小于 $a_i$ 的数的个数（显然 $f_i = 0$ 时 $a_i$ 就是前缀最小值），每次修改只会导致后面所有 $a_i \le x$ 的 $f_i$ 减一。而且你发现，$x$ 对应到的位置是前缀最小值，所以让所有 $a_i \le x$ 的 $f_i$ 减一也是一样的。

![](https://cdn.luogu.com.cn/upload/image_hosting/r9vn26ev.png)

来梳理一下。我们考虑维护第一层的那些节点（所有前缀最小值的节点），由于是递减的，所以分别维护坐标集合、数值集合即可做到一一对应。

那每次修改：

- 删掉数值集合的最后一个，还插入 $x$。
- $a_i \le x$ 的 $f_i$ 需要减一。先把所有值小于 $x$ 且 $f_i = 1$ 的加入第一层，然后再减。

那每次求答案：

- 求不在第一层的节点的 $[l,r]$ 的和。
- 第一层中，数值集合与坐标集合匹配，把坐标在 $[l,r]$ 中的值加入答案。

事实上这样转化后还是有点难做。

注意到，每次删掉的数值集合的最后一个，就是 $\min\limits_{i=1}^{n}{a_i}$。

如果询问是 $l=1,r=n$，那不就是在 $\{ a_1,a_2,\cdots,a_{n-1},a_{n}\}$ 中加上前面所有操作的 $x$，求集合的前 $n$ 大，权值线段树容易解决。

那正常的询问呢？先用容斥，简化为思考如何处理 $l=1$ 的询问。

然后你突然发现！询问 $[1,r]$ 和询问 $[1,n]$ 不是一样的吗？因为修改操作不存在后面的影响前面的。

然后做完了。建一个可持久化权值线段树一个权值线段树即可，具体见代码。

```cpp
#include <bits/stdc++.h>

using namespace std;
using LL = long long;

const int MAXN = 5e5 + 3;

struct Node{
  int ls, rs, sz;
  LL sum;
}tr[MAXN * 20 * 2];
int tot = 0, root[MAXN], trt, rt;

int n, m;

void Update(int &i, int _i, int l, int r, int p){
  if(!i) i = ++tot;
  if(l == r){
    tr[i].sz = tr[_i].sz + 1, tr[i].sum = tr[_i].sum + l;
    return;
  }
  int mid = (l + r) >> 1;
  if(p <= mid) Update(tr[i].ls, tr[_i].ls, l, mid, p), tr[i].rs = tr[_i].rs;
  else Update(tr[i].rs, tr[_i].rs, mid + 1, r, p), tr[i].ls = tr[_i].ls;
  tr[i].sz = tr[tr[i].ls].sz + tr[tr[i].rs].sz;
  tr[i].sum = tr[tr[i].ls].sum + tr[tr[i].rs].sum;
}
LL Query(int i, int j, int l, int r, int k){
  if(l == r){
    return 1ll * k * l;
  }
  int mid = (l + r) >> 1, sum = tr[tr[i].rs].sz + tr[tr[j].rs].sz;
  if(k <= sum) return Query(tr[i].rs, tr[j].rs, mid + 1, r, k);
  return Query(tr[i].ls, tr[j].ls, l, mid, k -= sum) + tr[tr[i].rs].sum + tr[tr[j].rs].sum;
}

int main(){
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> n >> m;
  for(int i = 1, x; i <= n; i++){
    cin >> x;
    Update(root[i], root[i - 1], 1, n, x);
  }
  rt = 0;
  while(m--){
    int x, l, r; cin >> x >> l >> r;
    trt = rt, rt = 0, Update(rt, trt, 1, n, x);
    cout << Query(root[r], rt, 1, n, r) - Query(root[l - 1], rt, 1, n, l - 1) << "\n";
  }
  return 0;
}
```
