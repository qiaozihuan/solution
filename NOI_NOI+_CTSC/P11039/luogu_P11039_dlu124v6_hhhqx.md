啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊啊……

---


> 见原题。

即要求 $T$ 和 $T'$ 中集合 $S$ 的虚树相同。一个虚树是合法的，需要每个节点要么在 $S$ 中，要么有两个子树中有 $S$ 中的点。

考虑通过 $T$ 的虚树来计算答案，设虚树有 $m$ 个节点。

- 第一类：考虑虚树上相邻两点之间的部分，一种树的权值是节点个数。
- 第二类：考虑其它部分，虚树上每个点可以悬挂一些子树。
- 虚树的根的外面还能有，实际上把这放到第一类即可。

设 $i \in [0,n-m]$ 个节点是第一类，选 $i$ 个的方案数为 $\dbinom{n-m}{i}$，考虑顺序插入……诶不对，算不出来啊→啊↑啊↓啊→啊↑啊↓啊→啊↑啊↓啊→啊↑啊↓啊→啊↑啊↓啊→啊↑啊↓啊→啊↑啊↓啊→啊↑啊↓啊→啊↑啊↓。

**不妨修改分类方式，把第一类改成，虚树上相邻两点之间的链上的点。**

第一类选 $i$ 个的方案数为 $\dbinom{n-m}{i}$，考虑顺序插入，方案数为 $(m-1)^{\bar{i}}$。

那么剩下 $n-m-i$ 个节点是第二类，转成图联通方案数问题，有一个大小 $m+i$ 的联通块和 $n-m-i$ 个大小 $1$ 的联通块，方案数为 $(m+i)n^{n-m-i-1}$。但是这样无法计算树根不同的情况，这样只计算了虚树根为根的情况，再枚举 $n-M$ 中的点作为虚树根即可。

显然这题不用真建出虚树，计算虚树大小 $m$ 即可（不会的话说明你没看这篇题解的第一句话），好爽啊→啊↑啊↓啊→啊↑啊↓啊→啊↑啊↓啊→啊↑啊↓啊→啊↑啊↓啊→啊↑啊↓啊→啊↑啊↓啊→啊↑啊↓啊→啊↑啊↓。

```cpp
#include <bits/stdc++.h>

using namespace std;
using LL = long long;

const LL mod = 998244353;
const int MAXN = 2e6 + 3;

LL qpow(LL A, LL B){
  LL ret = 1;
  while(B > 0){
    if(B & 1) ret = ret * A % mod;
    A = A * A % mod, B >>= 1;
  }
  return ret;
}

LL fac[MAXN], ifac[MAXN];

LL C(int A, int B){ return fac[B] * ifac[A] % mod * ifac[B - A] % mod; }

int n, m, M = 0, sz[MAXN];
vector<int> eg[MAXN];

void m_dfs(int x){
  int cc = (sz[x] > 0 ? 2 : 0);
  for(int nxt : eg[x]){
    m_dfs(nxt), sz[x] += sz[nxt], cc += sz[nxt] > 0;
  }
  if(cc >= 2) M++;
} 

int main(){
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> n >> m;
  for(int i = 2, f; i <= n; i++){
    cin >> f, eg[f].push_back(i);
  }
  for(int i = 1, x; i <= m; i++){
    cin >> x, sz[x]++;
  }
  m_dfs(1);
  fac[0] = 1;
  for(int i = 1; i <= 2e6; i++) fac[i] = fac[i - 1] * i % mod;
  ifac[int(2e6)] = qpow(fac[int(2e6)], mod - 2);
  for(int i = 2e6 - 1; i >= 0; i--) ifac[i] = ifac[i + 1] * (i + 1) % mod;
  // =============================================================================
  LL ANS = 0;
  for(int i = 0; i <= n - M; i++){
    LL ans = C(i, n - M) * fac[M + i - 2] % mod * ifac[M - 2] % mod;
    if(n - M - i - 1 >= 0) ans = ans * (M + i) % mod * qpow(n, n - M - i - 1) % mod;
    ANS = (ANS + ans) % mod;
  }
  if(M < n){
    M++;
    for(int i = 0; i <= n - M; i++){
      LL ans = C(i, n - M) * fac[M + i - 2] % mod * ifac[M - 2] % mod;
      if(n - M - i - 1 >= 0) ans = ans * (M + i) % mod * qpow(n, n - M - i - 1) % mod;
      ANS = (ANS + LL(n - M + 1) * ans % mod) % mod;
    }
  }
  cout << ANS;
  return 0;
}
/*
4 2
1 1 2
1 3
26
*/
```
