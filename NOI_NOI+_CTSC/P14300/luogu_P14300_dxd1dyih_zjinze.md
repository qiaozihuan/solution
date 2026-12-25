一种不需要特判 $w = 1$ 的决策单调性优化 dp 写法。

考虑 dp。发现每次一定会尽可能取到 $w$ 个再回到车站 $1$，所以状态与货物数量限制无关。令 $dp_{i,j}$ 表示前若干回中，在最后一回经过 $i$ 号点，当前走了 $j$ 步的最大价值。易推出转移：

$dp_{i,j}=\max_{k=0}^{i-1}dp_{k,j-2\times(i-1)}+V(k+1,i)$

其中 $V(l,r)$ 表示 $[l,r]$ 的前 $w$ 大值之和。

证明决策单调性：

对于 $dp_{i,j}$，$j-2\times(i-1)$ 一定小于 $j$，考虑从小到大枚举步数 $step$。令 $i-1$ 时的最优决策点为 $k$，对于所有的 $x$ 满足 $1\le x<k$，则 $dp_{x,step}+V(x+1,i-1)\le dp_{k,step}+V(k+1,i-1)$。

考虑加入 $i$，发现上面的不等式只有 $V(x+1,i-1)$ 变成了 $V(x+1,i)$，和 $V(k+1,i-1)$ 变成了 $V(k+1,i)$，令 $\Delta x$ 表示 $V(x+1,i)-V(x+1,i-1)$，$\Delta y$ 表示 $V(k+1,i)-V(k+1,i-1)$，可以证出 $\Delta x \le \Delta y$。

令 $[x+1,i-1]$ 中第 $w$ 大的值为 $a$，$[k+1,i-1]$ 中第 $w$ 大的值为 $b$，对于一个值 $c$ 若能成为新的最大值，$\Delta x=c-a$，$\Delta y=c-b$，因为 $a\ge b$，所以 $\Delta x \le \Delta y$。

所以 $dp_{x,step}+V(x+1,i)\le dp_{k,step}+V(k+1,i)$。所以 $i$ 的最优决策点一定不在 $i-1$ 的最优决策点的左边，证毕。

```code
#include <bits/stdc++.h>
using namespace std;
const int kN = 452;
int n, w, d, dp[kN][kN * kN] , a[kN], b[kN], f[kN][kN], ans = 0;
bool cmp(int x, int y){return x > y;}
int V(int l, int r){ 
  if(f[l][r] != -1) return f[l][r];
  int len = r - l + 1;
  for(int i = 1; i <= len; i++) b[i] = a[l + i - 1];
  sort(b + 1, b + len + 1, cmp);
  int ans = 0;
  for(int i = 1; i <= min(w, len); i++) ans += b[i];
  return f[l][r] = ans;
}
void solve(int step, int l, int r, int pl, int pr){
  int mid = (l + r) / 2, p = pl;
  for(int i = pl; i <= min(pr, mid - 1); i++){
    if(dp[i][step] + V(i + 1, mid) > dp[mid][step + 2 * (mid - 1)]){
      dp[mid][step + 2 * (mid - 1)] = dp[i][step] + V(i + 1, mid);
      p = i;
    }
  }
  if(l < mid) solve(step, l, mid - 1, pl, p);
  if(mid < r) solve(step, mid + 1, r, p, pr); 
}
signed main(){
  cin >> n >> w >> d;
  for(int i = 2; i <= n; i++) cin >> a[i];
  memset(f, -1, sizeof(f));
  for(int _ = 0; _ <= d; _ += 2){
    solve(_, 2, n, 1, n);
  }
  for(int i = 2; i <= n; i++){
    for(int j = 1; j <= d; j++){  
      ans = max(ans, dp[i][j]);
    }
  }
  cout << ans;
  return 0;
}
```
