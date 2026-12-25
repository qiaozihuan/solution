在最后一步与其他题解处理不同。

令 $f_{l,r}$ 表示生成 $P_l\sim P_r$ 的方案数，定义一个断点 $p$ 合法当且仅当 $\max\limits_{i=l}^pP_i<\min\limits_{i=p+1}^rP_i$ 或者 $\min\limits_{i=l}^pP_i>\max\limits_{i=p+1}^rP_i$，于是容易做到 $\mathcal O(n^3)$。观察到如果我们取出一个区间 $[l,r]$ 所有的断点，并切割成若干个区间 $[p_0=l,p_1),[p_1,p_2),\cdots,[p_{m},p_{m+1}=r+1)$，接下来递归下去的区间要么为 $[p_i,p_j)$，要么 $\subseteq [p_i,p_{i+1})$。于是转移变成了 $f_{l,r}=c_m\prod\limits_{i=0}^{m}f_{p_i,p_{i+1}-1}$，其中 $c_m=\sum\limits_{i=1}^{m}c_{i-1}c_{m-i}$，容易发现是卡特兰数。

接下来只要能快速计算所有断点就好了。发现如果有 $[l_1,r_1]\subseteq [l,r]$，且 $[P_{l_1}<P_{r_1}]\not=[P_l<P_r]$，那么断点不可能 $\in (l_1,r_1]$。所以我们启发式分裂。每次两头同时找断点，如果当前考虑的区间 $[l_1,r_1]$ 满足上面的条件，断点不可能在内部，直接往下递归。否则如果找不到断点，报告无解。复杂度为 $f(n)=f(n-i)+f(i)+\min(n-i,i)$，即 $\mathcal O(n\log n)$。

```cpp
bool chk(int l, int p, int r) {
  if (a[l] < a[r])
    return mx(l, p) < mn(p + 1, r);
  return mn(l, p) > mx(p + 1, r);
}

int solve(int l, int r) {
  if (l == r) return 1;
  
  bool flg = a[l] < a[r];
  
  int res = 1, cnt = 0;
  while ((a[l] < a[r]) == flg) {
    if (l == r) break;

    bool in = 0;
    for (int i = 0; l + i <= r - i - 1; i ++)
      if (chk(l, l + i, r)) {
        cnt ++, in = 1, (res *= solve(l, l + i)) %= P;
        l += i + 1; break;
      } else if (chk(l, r - i - 1, r)) {
        cnt ++, in = 1, (res *= solve(r - i, r)) %= P;
        r -= i + 1; break;
      }
    
    if (!in) break;
  }

  if (!cnt) cout << 0, exit(0);
  if (l <= r && (a[l] < a[r]) != flg)
    (res *= solve(l, r)) %= P;
  
  return res * c[cnt] % P;
}
```
