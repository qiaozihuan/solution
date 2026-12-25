先考虑从 $r$ 走到 $l(l<r)$ 的最小步数应该怎么计算。

发现问题形式与 [国旗计划](https://www.luogu.com.cn/problem/P4155) 基本相同，问题都可以抽象为：

对于每个点 $i$，能到达的区间为 $[l_i,r_i]$，问从 $l$ 走到 $r$ 的最小步数。

对于这种题，只需要倍增算出第 $i$ 个点走 $2^j$ 步能到达的最远的点即可。

在倍增前，需要找出走不同步数所能到达的最远的点的关系。

对于国旗计划这道题，如果从第 $i$ 个点开始走 $j$ 步所能到达的点为 $k$，那么走 $j+1$ 步所能到达的点为为 $\max_{p=i}^{k}r_p$。

但是此题与国旗计划不同的是，每个点 $i$ 与可达区间建立的是双向边，因此可以通过往回跳使得可达的点更远，所以我们需要找到一个点 $i$ 能向后跳一步所能走到的最远的点 $I$，其中 $I$ 为满足 $l_I \leq i$ 的最大值。

因此，如果从第 $i$ 个点开始走 $j$ 步所能到达的点为 $k$，那么走 $j+1$ 步所能到达的点为为 $\min_{p=k}^{I}l_p$。

接着考虑如何处理区间最小步数之和。

定义 $ans_{i,j}$ 表示第 $i$ 个点走到点集 ${k|f_{i,j} \leq k \leq i}$ 的最小步数之和，其中 $f_{i,j}$ 表示第 $i$ 个点走 $2^j$ 步所能到达的最远位置。

那么在倍增求 $f_{i,j}$ 时就可以一并求出 $ans_{i,j}$，其中 $f_{i,j}=f_{f_{i,j-1},j-1},ans_{i,j}=ans_{i,j-1}+ans_{f_{i,j-1},j-1}+2^{j-1}\times (f_{i,j-1}-f_{i,j})$。$2^{j-1}\times (f_{i,j-1}-f_{i,j})$ 表示的是 $f_{i,j-1}$ 到 $f_{i,j}$ 这些点都需要多走 $2^{j-1}$ 步。

那么计算一个点 $x$ 到一个区间 $l,r$ 的最小步数和，只需要求出 $x$ 到 $l$ 的步数之和减去 $x$ 到 $r+1$ 的步数之和。

考虑得到 $f$ 和 $ans$ 后如何计算以 $x$ 为起点，到区间  $[x,y]$ 的步数之和。

首先，第一步比较特殊，需要特殊处理。第一步能到达的最远位置只能为 $l_x$，对于区间 $[l_x,x]$，贡献就为 $x-l_x$。

再记录当前已经走的步数 $step$，如果倍增跳 $2^j$ 步，总步数就会增加 $step \times (s-f_{s,j}) +ans_{s,j}$。

代码：

```cpp
  #include<bits/stdc++.h>
  using namespace std;
  const int N=3e5+5,M=25;
  int n,m,l[N];
  int f[N][M],ans[N][M];
  int solve(int s,int t){
      if(l[s]<=t){
          return s-t;
      }
      int res=s-l[s],now=1;
      s=l[s];
      for(int j=20;j>=0;j--){
          if(f[s][j]>t){
              res+=now*(s-f[s][j])+ans[s][j];
              now+=(1<<j);
              s=f[s][j];
          }
      }
      return res+(s-t+now*(s-t));
  }
  signed main(){
      scanf("%d",&n);
      l[1]=1;
      for(int i=2;i<=n;i++){
          scanf("%d",&l[i]);
      }
      f[n+1][0]=n+1;
      for(int i=n;i>=1;i--){
          f[i][0]=min(f[i+1][0],l[i]);
          ans[i][0]=i-f[i][0];
      }
      for(int j=1;(1<<j)<=n;j++){
          for(int i=(1<<j);i<=n;i++){
              f[i][j]=f[f[i][j-1]][j-1];	
              ans[i][j]=ans[i][j-1]+ans[f[i][j-1]][j-1]+(1<<j-1)*(f[i][j-1]-f[i][j]);
          }
      }
      scanf("%d",&m);
      for(int i=1,l,r,x;i<=m;i++){
          scanf("%d %d %d",&l,&r,&x);
          int len=r-l+1;
          int res=solve(x,l)-solve(x,r+1);
          int g=__gcd(len,res);
          printf("%d/%d\n",res/g,len/g);		
      }
      return 0;
  }
```
