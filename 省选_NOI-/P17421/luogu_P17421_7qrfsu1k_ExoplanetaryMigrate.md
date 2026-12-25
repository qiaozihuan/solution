这题的题意翻译成人话就是给你一个序列 $a$ 和一个 $01$ 矩阵 $m$，对于其中的子序列 $b$，要求对于任意合法的 $i$ 与 $i+1$ 有 $m_{b_i,b_{i+1}}=1$。求所有合法的 $b$ 的出现次数的立方之和，即 $\sum \limits _b cnt_b^3$。

这个数据范围大概是需要三次方或者四次方左右的复杂度。~~然后我就不会了。~~

这个求三次方的和有点奇怪，它应该是不可能真要算所有合法的子序列的出现次数的三次方的和。~~通过看题解~~可以知道这个 $cnt_b^3$ 可以换一种理解方式：三个人在三个独立的序列取合法的子序列，取的子序列相同的方案数。因为每个人都有 $cnt_b$ 种方案。

然后就能 dp 了。设 $f_{i,j,k}$ 为第一个人取的最后一个是第 $i$ 个，第二个人是第 $j$ 个，第三个人是第 $k$ 个的方案数。

转移就是 $f_{i,j,k}=1+\sum \limits _{i'<i}\sum \limits _{j'<j} \sum \limits _{k'<k} f_{i',j',k'}m_{a_{i'},a_{i}}$。注意只有 $a_i=a_j=a_k$ 才有值。直接做是 $O(n^6)$ 的，不行。

考虑优化。首先这个 $m$ 是只与 $i$ 和 $i'$ 有关的，后面两维可以算前缀和。设 $sum_{i,j,k}$ 为固定 $i$ 的 $\sum \limits _{j'\leq j} \sum \limits _{k' \leq k} f_{i',j',k'}$，转移变成 $f_{i,j,k}=1+\sum \limits _{i'<i}sum_{i,j-1,k-1}m_{a_{i'},a_i}$。

这样就优化到了 $O(n^4)$，我也不知道能不能过。还是继续优化吧。

考虑交换枚举顺序，固定 $j,k$ 枚举 $i$。

$$
\sum \limits _{i'<i}sum_{i,j-1,k-1}m_{a_{i'},a_i}
$$

如果当前状态合法那么 $a_i=a_j$，可以写成 $\sum \limits _{i'<i}sum_{i,j-1,k-1}m_{a_{i'},a_j}$。然后这个就与 $i$ 没啥关系了，再弄个前缀和就能优化到 $O(n^3)$。

可以滚掉第一维但是不滚也能过。

代码挺短，但是真的很难想。有个思路相似的题 [P1758](https://www.luogu.com.cn/problem/P1758)，但是你不需要弄优化。

:::info[代码]
```cpp
#include <bits/stdc++.h>

#define fr for
#define int long long

using namespace std;

inline int read(){
  int x=0,f=0;char ch=getchar();
  while(ch<'0'||ch>'9'){f|=ch=='-';ch=getchar();}
  while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
  return f?-x:x;
}

const int N=207,md=1e9+7;

int f[N][N][N],sum[N][N][N];

int a[N],m[N][N];
 

signed main(){
  int T=read();
  while(T--){
    memset(f,0,sizeof f);memset(sum,0,sizeof sum);
    int n=read();
    fr(int i=1;i<=n;i++){
      a[i]=read();
    }
    fr(int i=1;i<=n;i++){
      fr(int j=1;j<=n;j++){
        char ch;scanf(" %c",&ch);m[i][j]=ch-'0';
      }
    }
    int ans=0;
    fr(int j=1;j<=n;j++){
      fr(int k=1;k<=n;k++){
        int ssum=0;
        fr(int i=1;i<=n;i++){
          int cnt=0;
          if(a[i]==a[j]&&a[i]==a[k]){
            cnt=(ssum+1)%md;
          }
          
          sum[j][k][i]=((cnt+sum[j-1][k][i]+sum[j][k-1][i]-sum[j-1][k-1][i])%md+md)%md;
          (ans+=cnt)%=md;
          if(m[a[i]][a[j]]==1){
            (ssum+=sum[j-1][k-1][i])%=md;
          }
        }
      }
    }
    printf("%lld\n",ans);
  }
  return 0;
}

```

:::
