记 $f_s=[x^s]F(x),g_s=[x^s]G(x)$，根据题意，有 $g_{\empty}=f_{\empty}^{-1}$，对于 $v \not = \empty$ 有 $\sum_{s \subseteq v} f_s \times g_{v-s} = 0$，我们从这个式子出发按照 $v$ 从小往大递推 $g_v$，具体而言就是 $g_v = -(\sum_{s \subsetneq v} g_s \times f_{v-s}) \times f_{\empty}^{-1}$，注意到这是一个半在线卷积的形式，[套用一个 $O(2^n n^2)$ 的半在线卷积即可。](https://www.luogu.com.cn/article/yije9dff)

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 998244353;
//g[v] = (-\sum_{s 是 v 的真子集} g[s]*f[v-s])/f[0]
//g[0]=1/f[0]
int qpow(int a,int b){
    if(b==0) return 1;
    if(b==1) return a;
    int res=qpow(a,b>>1);
    res=res*res%mod;
    if(b&1) res=res*a%mod;
    return res;
}
const int maxv = 1<<20;
int f[maxv],g[maxv],n;
int G[maxv],trG[21][maxv],F[21][maxv],popc[maxv];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int v=0;v<(1<<n);v++) cin>>f[v];
    for(int i=1;i<(1<<n);i++) popc[i]=popc[i>>1]+(i&1);
    int invf0=qpow(f[0],mod-2);
    g[0]=invf0;
    for(int v=1;v<(1<<n);v++){
        F[popc[v]][v]=f[v];
    }
    for(int i=1;i<=n;i++){
        for(int j=0;j<n;j++){
            for(int v=0;v<(1<<n);v++){
                if((1<<j)&v) F[i][v]=(F[i][v]+F[i][v-(1<<j)])%mod;
            }
        }
    }
    for(int v=0;v<(1<<n);v++) G[v]=g[0];
    for(int i=1;i<=n;i++) 
        for(int v=0;v<(1<<n);v++) trG[i][v]=(trG[i][v]+G[v]*F[i][v])%mod;
    for(int i=1;i<=n;i++){
        for(int v=0;v<(1<<n);v++){
            G[v]=trG[i][v];
        }
        for(int j=0;j<n;j++){
            for(int v=0;v<(1<<n);v++){
                if((1<<j)&v) G[v]=(G[v]+mod-G[v-(1<<j)])%mod;
            }
        }
        for(int v=0;v<(1<<n);v++){
            if(popc[v]==i) g[v]=(mod-G[v])*invf0%mod;
        }
        for(int v=0;v<(1<<n);v++){
            if(popc[v]==i) G[v]=g[v];
            else G[v]=0;
        }
        for(int j=0;j<n;j++){
            for(int v=0;v<(1<<n);v++){
                if((1<<j)&v) G[v]=(G[v]+G[v-(1<<j)])%mod;
            }
        }
        for(int j=1;j+i<=n;j++){
            for(int v=0;v<(1<<n);v++){
                trG[i+j][v]=(trG[i+j][v]+G[v]*F[j][v])%mod;
            }
        }
    }
    for(int i=0;i<(1<<n);i++) cout<<g[i]<<" ";
    return 0;
}
```
