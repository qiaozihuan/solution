# $O(3^nn)$

先预处理出 $w_S$ 表示 $2^{|S|}$，时间复杂度 $O(2^nn^2)$。

再考虑计算出 $g_S$ 表示 $S$ 为一个连通块的方案数。我们对于每个 $S$ 枚举子集 $T$，将 $(T,S\setminus T)$ 不连通的情况减去。考虑如何不重不漏，我们只对 $T$ 连通时计数，且 $T$ 的最小位置和 $S$ 一致。

$$g_S=w_S-\sum_{T\subsetneq S,\operatorname{lowbit}(S)=\operatorname{lowbit}(T)}g_T\times w_{S\setminus T}$$

然后就可以直接 DP 了，设 $f_{S,i}$ 表示集合 $S$ 包含 $i$ 个连通块的方案数，则转移方程为

$$f_{s,i}=\sum_{T\subset S,\operatorname{lowbit}(S)=\operatorname{lowbit}(T)}f_{S\setminus T,i-1}\times g_T$$

答案就是

$$\sum_{i=1}^nf_{U,i}\times i!$$

其中 $U$ 表示全集。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 20
#define MAXM 20*20
#define MAXS 1<<20
#define Mod 998244353
inline int md(int x){
    return x>=Mod?x-Mod:x;
}
int n,m,u[MAXM],v[MAXM];
int w[MAXS],g[MAXS];
int f[MAXS][MAXN+1];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    For(i,0,m-1){
        cin>>u[i]>>v[i];
        u[i]--;v[i]--;
    }
    For(s,0,(1<<n)-1){
        w[s]=1;
        For(i,0,m-1){
            if(((s>>u[i])&1)&&((s>>v[i])&1)){
                w[s]=1ll*w[s]*2%Mod;
            }
        }
    }
    For(s,1,(1<<n)-1){
        g[s]=w[s];
        for(int t=s;t;t=(t-1)&s){
            if(t==s||(t&-t)!=(s&-s)) continue;
            g[s]=md(g[s]-1ll*g[t]*w[s^t]%Mod+Mod);
        }
    }
    f[0][0]=1;
    For(s,1,(1<<n)-1){
        for(int t=s;t;t=(t-1)&s){
            if((t&-t)!=(s&-s)) continue;
            For(i,1,__builtin_popcount(s)){
                f[s][i]=md(f[s][i]+1ll*f[s^t][i-1]*g[t]%Mod);
            }
        }
    }
    int ans=0,fra=1;
    For(i,1,n){
        fra=1ll*fra*i%Mod;
        ans=md(ans+1ll*fra*f[(1<<n)-1][i]%Mod);
    }
    cout<<ans<<endl;
    return 0;
}
```
:::
期望得分 $60$。

# $O(3^n)$

考虑优化掉 $f_{S,i}$ 的第二维，发现连通块个数的阶乘就是把 $i$ 个连通块按顺序排列的方案数。所以考虑不记录加入连通块的顺序，即 $f$ 转移时不钦定最小元素位置，即可优化到 $O(3^n)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 20
#define MAXM 20*20
#define MAXS 1<<20
#define Mod 998244353
inline int md(int x){
    return x>=Mod?x-Mod:x;
}
int n,m,u[MAXM],v[MAXM];
int w[MAXS],g[MAXS];
int f[MAXS];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    For(i,0,m-1){
        cin>>u[i]>>v[i];
        u[i]--;v[i]--;
    }
    For(s,0,(1<<n)-1){
        w[s]=1;
        For(i,0,m-1){
            if(((s>>u[i])&1)&&((s>>v[i])&1)){
                w[s]=1ll*w[s]*2%Mod;
            }
        }
    }
    For(s,1,(1<<n)-1){
        g[s]=w[s];
        for(int t=s;t;t=(t-1)&s){
            if(t==s||(t&-t)!=(s&-s)) continue;
            g[s]=md(g[s]-1ll*g[t]*w[s^t]%Mod+Mod);
        }
    }
    f[0]=1;
    For(s,1,(1<<n)-1){
        for(int t=s;t;t=(t-1)&s){
            f[s]=md(f[s]+1ll*f[s^t]*g[t]%Mod);
        }
    }
    cout<<f[(1<<n)-1]<<endl;
    return 0;
}
```
:::

# $O(2^nn^2)$

考虑使用集合幂级数相关科技对其优化，以做到 $O(2^nn^2)$ 的时间复杂度。

因为

$$w=\exp g$$

则

$$g=\ln w$$

因为

$$f=1+f\times g$$

则

$$f=\text{inv}(1-g)$$

所以我们就可以做到 $O(2^nn^2)$ 的时间复杂度，本题相对卡常，用一个快一点的模版即可通过。

:::success[Code]
```cpp
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    For(i,0,m-1){
        cin>>u[i]>>v[i];
        u[i]--;v[i]--;
    }
    For(s,0,(1<<n)-1){
        f[s]=1;
        For(i,0,m-1){
            if(((s>>u[i])&1)&&((s>>v[i])&1)){
                f[s]=1ll*f[s]*2%Mod;
            }
        }
    }
    Poly::Ln(n,f);
    For(s,0,(1<<n)-1){
        if(s==0) f[s]=md(1+Mod-f[s]);
        else f[s]=Mod-f[s];
    }
    Poly::Inv(n,f);
    cout<<f[(1<<n)-1]<<endl;
    return 0;
}
```

:::
