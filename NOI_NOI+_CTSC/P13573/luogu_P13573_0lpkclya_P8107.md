为什么场上没几个人过这个题？

考虑如果 $x$ 使得 $y$ 变小就连 $x\to y$，然后构成若干条链。那么我们还可以发现这条链的点一定填满一个区间 $[l,r]$，且这条链的每个后缀都是一段区间。

于是我们可以设 $g_{l,r}$ 表示 $[l,r]$ 内消成一个点的方案数，区间 dp 从 $g_{l+1,r},g_{l,r-1}$ 转移过来即可。第一个被消掉的元素消去时间没有算，只要晚于第二个即可，就是 $\times (r-l)$。

特例是 $l=1$ 或者 $r=n$，对于区间 $[1,i]$，如果元素 $1$ 向左开空枪后第一个被消去，则它可以早于第二个的时间。观察到此时 $[1,i]$ 能被消成只剩一个元素当且仅当这些位置均为 $\texttt L$，那么找到这些区间 $g\leftarrow g+1$ 即可。另一侧同理。

然后设 $f_{i,j}$ 表示前缀 $i$ 选 $j$ 个区间，转移系数是 $g_{l+1,r}\times \dbinom rl$，就做完了。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 510;
int n;
char s[N];
typedef long long ll;
const ll P = 998244353;
ll f[N][N], g[N][N], C[N][N];

int main(){
  scanf("%d%s", &n, s + 1);
  C[0][0] = 1;
  for(int i = 1; i <= n; ++ i){
    C[i][0] = 1;
    for(int j = 1; j <= n; ++ j){
      C[i][j] = (C[i-1][j] + C[i-1][j-1]) % P;
    }
  }
  for(int i = 1; i < n; ++ i){
    for(int l = 1; l + i <= n; ++ l){
      int r = l + i;
      if(i == 1){
        if(s[l] == 'R' && s[r] == 'L'){
          g[l][r] = 2;
        } else if(s[l] == 'R' || s[r] == 'L'){
          g[l][r] = 1;
        }
      } else {
        if(s[l] == 'R'){
          g[l][r] = (g[l][r] + g[l+1][r]) % P;
        }
        if(s[r] == 'L'){
          g[l][r] = (g[l][r] + g[l][r-1]) % P;
        }
      }
    }
  }
  for(int i = 1; i < n; ++ i){
    for(int l = 1; l + i <= n; ++ l){
      int r = l + i;
      g[l][r] = g[l][r] * (r - l) % P;
    }
  }
  int le = 0;
  while(le < n && s[le+1] == 'L'){
    ++ le;
    ++ g[1][le];
  }
  int ri = n + 1;
  while(ri > 1 && s[ri-1] == 'R'){
    -- ri;
    ++ g[ri][n];
  }
  f[0][0] = 1;
  for(int i = 1; i <= n; ++ i){
    for(int j = 0; j <= n; ++ j){
      for(int k = 0; k < i; ++ k){
        f[i][j] = (f[i][j] + f[k][j-1] * g[k+1][i] % P * C[i][k]) % P;
      }
    }
  }
  for(int i = 1; i <= n; ++ i){
    printf("%lld ", f[n][i]);
  }
  puts("");
  return 0;
}
```
