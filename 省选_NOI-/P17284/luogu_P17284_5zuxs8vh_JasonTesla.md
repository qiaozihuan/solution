分析一下 $p$ 是愚蠢的条件：

1. $\sum_{i=1}^n p_i = n$。
2. 每次操作相邻位置会变成 $0$，所以若相邻两位置均为正数则必然都是 $1$。
3. 相邻两个 $1$ 意味着两位置都没有被操作。左右两边被天然划分开来，有  
   $$p_i=p_{i+1}=1 \Longrightarrow \sum_{j=1}^{i-1}p_j=i-1,\quad \sum_{j=i+2}^{n}p_j=n-i-1.$$

根据条件设计计数 dp：我们只关心数位和以及相邻位置是否为 $0$ 或 $1$，设 $f_{0,j}, f_{1,j}, f_{2,j}$ 分别表示数位和为 $j$，目前位置上的值为 $0$、等于 $1$、或大于等于 $2$ 的方案数。分类讨论：

1. 当前位置 $i$ 填 $0$，对上一个位置没有任何要求，直接转移：  
   $$f'_{0,s}=f_{0,s}+f_{1,s}+f_{2,s}.$$

2. 当前位置 $i$ 填 $1$，上一个位置只能是 $0$ 或 $1$。填 $1$ 要满足数位和为 $i$，有：  

   $$f'_{1,s}=x_if_{0,s-1}+x_if_{1,s-1}[s=i]$$

4. 当前位置 $i \ge 2$，上一个位置为 $0$。枚举当前位置的取值，有：  
   $$f'_{2,s}=\prod_{k=2}^{s} x_i^k f_{0,s-k}.$$

直接写复杂度为 $O(n^3)$，可得 $45$ 分。

考虑进一步优化，瓶颈在于计算 $\ge 2$ 的转移。考虑把它变成 $O(1)$ 计算的形式。观察到 $f'_{2,s}$ 与 $f'_{2,s-1}$ 后半部分只差 $f_{0,s-2}$。将其补上，并配好系数不难得到：  
$$f'_{2,s}=x_i f'_{2,s-1}+x_i^2 f_{0,s-2}.$$

这样就可以 $O(n^2)$ 转移了，可以通过。

参考代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=8003,M=1e9+7;
int mod(int x){
    return x<0?x+M:x>=M?x-M:x;
}
int n,x[N],f[3][N],tmp[3][N];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++)cin>>x[i];
    f[0][0]=1;
    for(int i=1;i<=n;i++){
        for(int j=0;j<=n;j++){
            tmp[0][j]=mod(mod(f[0][j]+f[1][j])+f[2][j]);
            if(j){
                tmp[1][j]=1ll*x[i]*f[0][j-1]%M;
                if(j==i)tmp[1][j]=mod(tmp[1][j]+1ll*x[i]*f[1][j-1]%M);
            }
            if(j>1)tmp[2][j]=mod(1ll*x[i]*tmp[2][j-1]%M+1ll*x[i]*x[i]%M*f[0][j-2]%M);
        }
        for(int j=0;j<3;j++){
            for(int k=0;k<=n;k++)f[j][k]=tmp[j][k];
        }
    }
    cout<<mod(mod(f[0][n]+f[1][n])+f[2][n]);
    return 0;
}
```
