做了 1.5h，还是我数数太菜了。/ll

考虑到一个愚蠢的序列 $a$ 的形态，注意到序列中不可能存在连续两个 $>1$ 的数，因为一个 $>1$ 相邻必定有一个位置会在的数对应的位置必定发动了一次操作，两个 $>1$ 相邻必定有一个位置会在另一个位置之后发动操作。

进而，我们发现一个 $1$ 和一个 $>1$ 的数不可能相邻，因为假如 $1$ 的位置没被做操作，那么 $>1$ 的数的位置做了操作必定会将 $1$ 变为 $0$。假如做了那么就回到上一种情况了。

那么也就是说，一个序列中相邻的两个数必定满足以下二者之一：

- 其中一个为 $0$。
- 两个都为 $1$。

但是真的对吗？考虑这样一个 hack：假如最终的序列为 $[0,1,1,0,3]$，这个序列是满足上述条件的。我们显然可以把序列搞成 $[1,1,0,0,3]$，但却无法进一步变成 $[0,1,1,0,3]$，因为我们无法移动连续两个 $1$。

于是我们发现，假如连续两个数 $a_i,a_{i+1}$ 要为 $1$，需要满足 $\sum_{i=1}^i a_i=i$，这样才不会让这两个 $1$ 是移动过来的。

于是我们就得出了愚蠢的序列的充要条件。

于是就可以开始 dp 了，考虑从前往后填数，设 $dp_{i,j,0/1/2}$ 为我们已经填了前 $i$ 个数，$\sum_{k\le i} a_k=j$，$a_{i-1}$ 的状态（$0$ 表示 $=0$，$1$ 表示 $=1$，$2$ 表示 $>1$）。

dp 转移根据上面的条件是显然的：

- $dp_{i,j,0}=dp_{i-1,j,0}+dp_{i-1,j,1}+dp_{i-1,j,2}$
- $dp_{i,j,1}=(dp_{i-1,j-1,0})\times x_i$，特别的 $dp_{i,i,1}=(dp_{i-1,i-1,0}+dp_{i-1,i-1,1})\times x_i$。
- $dp_{i,j,2}=\sum_{k=1}^{i-2} dp_{i-1,k} \times {x_i}^{j-k}$。

这是 $O(n^3\log n)$ 的，因为还要快速幂，考虑优化上面 $2$ 的转移。

容易发现，转移式子等价于 $dp_{i,j,2}={x_i}^j\sum_{k=1}^{i-2} dp_{i-1,k} \times {x_i}^{-k}$。而 $j,k$ 是 $O(n)$ 的，所以我们可以在每个 $i$ 先预处理出 ${x_i}^j$ 和 ${x_i}^{-j}$，然后前缀和 $dp_{i-1,j}\times {x_i}^{-j}$ 即可做到 $O(n(n+\log mod))$。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=8005,mod=1e9+7;
int ksm(int x,int y){
    int res=1;
    while(y){
        if(y&1) res=1ll*res*x%mod;
        x=1ll*x*x%mod;
        y>>=1;
    }
    return res;
}
int n,x[N];
int f[2][N][3];
int fc[N],ifc[N];

signed main(){
	ios::sync_with_stdio(0),cin.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++) cin>>x[i];
    f[0][0][0]=1;
    for(int i=1;i<=n;i++){
        memset(f[i&1],0,sizeof f[i&1]);
        int inv=ksm(x[i],mod-2);
        fc[0]=1;
        for(int j=1;j<=n;j++) fc[j]=1ll*fc[j-1]*x[i]%mod;
        ifc[0]=1;
        for(int j=1;j<=n;j++) ifc[j]=1ll*ifc[j-1]*inv%mod;
        for(int j=0;j<=n;j++){
            f[i&1][j][0]=(1ll*f[(i-1)&1][j][0]+f[(i-1)&1][j][1]+f[(i-1)&1][j][2])%mod;
            if(j){
                if(j==i) f[i&1][j][1]=(1ll*f[(i-1)&1][j-1][0]+f[(i-1)&1][j-1][1])%mod*x[i]%mod;
                else f[i&1][j][1]=1ll*f[(i-1)&1][j-1][0]*x[i]%mod;
            }
        }
        for(int j=0;j<=n;j++){
            f[(i-1)&1][j][0]=1ll*f[(i-1)&1][j][0]*ifc[j]%mod;
            if(j) (f[(i-1)&1][j][0]+=f[(i-1)&1][j-1][0])%=mod;
        }
        for(int j=0;j<=n;j++){
            if(j) f[i&1][j][2]=1ll*fc[j]*f[(i-1)&1][j-2][0]%mod;
        }
    }
    cout<<(1ll*f[n&1][n][0]+f[n&1][n][1]+f[n&1][n][2])%mod;
	return 0;
}
```
