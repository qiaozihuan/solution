首先假装给出边和入边分别染红色蓝色（由于最后没有重边自环所以除掉一个 $4^n$ 即可），然后如果没有重边自环那么答案是显然的：$2n!$，让所有出边匹配入边即可。

考虑**同时**对重边和自环容斥，具体而言钦定若干重边会形如若干段和若干置换环，不妨设有 $x$ 个点因为重边构成了 $y$ 段（这里要求每段长度 $\geq 2$），同时有 $z$ 个点因为重边变成了若干置换环（这里**可以**有大小为 $1$ 的自环，但是注意自环可能因为可以被容斥自环的过程钦定带来而额外系数），同时我们枚举在**剩下的点**中钦定了 $w$ 个自环（我们认为剩下的点中钦定的自环**不构成**重边，同时有重边和自环的钦定或者钦定了两个自环导致的重边在前面关于 $z$ 的枚举中计算贡献）。我们考虑求出 $g_{x,y},f_z$ 分别表示对应的方案数（关于 $w$ 的方案数可以用组合数直接算）。

现在唯一的问题是 $f_z$ 的 dp 过程中一个大小为 $1$ 的置换环到底带多少系数，考虑有哪些钦定会导致出现大小为 $1$ 的置换环：只钦定重边，钦定重边和一个自环，钦定重边和两个自环，钦定两个自环。

可以发现前三种情况的贡献会恰好消除（$1-2+1=0$），所以只剩下第三种情况的贡献也就是 $2$。

直接枚举 $x,y,z,w$ 是 $O(n^4)$ 的，枚举 $x,y,z$ 将贡献挂到 $x+z,y$ 上分步转移即可做到 $O(n^3)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,mod;
const int maxn = 514;
int C[maxn][maxn];
int fac[maxn<<1];
int f[maxn];
int g[maxn][maxn];
int dp[maxn][maxn];
int _pow[maxn<<1];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>mod;
    C[0][0]=1;
    for(int i=1;i<=n;i++){
        C[i][0]=1;
        for(int j=1;j<=i;j++){
            C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
        }
    }
    fac[0]=1;
    for(int i=1;i<=2*n;i++) fac[i]=fac[i-1]*i%mod;
    f[0]=1;
    _pow[0]=1;
    for(int i=1;i<=2*n;i++) _pow[i]=_pow[i-1]*2%mod;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=i;j++){
            f[i]=(f[i]+f[i-j]*C[i-1][j-1]%mod*(j==1?mod-1:fac[j-1]))%mod;
        }
    }
    g[0][0]=1;
    for(int i=2;i<=n;i++){
        for(int j=1;j<=i;j++){
            for(int k=2;k<=i;k++){
                g[i][j]=(g[i][j]+g[i-k][j-1]*C[i-1][k-1]%mod*fac[k])%mod;
            }
        }
    }
    int ans=0;
    for(int x=0;x<=n;x++){
        for(int y=0;y<=x;y++){
            for(int z=0;z+x<=n;z++){
                dp[x+z][y]=(dp[x+z][y]+C[n][x]*g[x][y]%mod*C[n-x][z]%mod*f[z]%mod*_pow[x-y+z]%mod*((x-y+z)&1?mod-1:1))%mod;
            }
        }
    }
    for(int a=0;a<=n;a++){
        for(int b=0;b<=a;b++){
            for(int w=0;w<=n-a;w++){
                ans=(ans+dp[a][b]*C[n-a][w]%mod*fac[2*(n-a+b)-w]%mod*_pow[2*w]%mod*(w&1?mod-1:1))%mod;
            }
        }
    }
    for(int i=1;i<=n;i++){
        ans=ans*((mod+1)/2)%mod*((mod+1)/2)%mod;
    }
    cout<<ans<<"\n";
    return 0;
}
```
