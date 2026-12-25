格路计数。

发现最终每一种含有 $i$ 个右括号的情况出现概率均相同，所以枚举最终右括号数量，答案为

$$ans=\sum_{i=1}^{n}P_iE_i$$

考虑 DP 概率，设 $f_{i,j}$ 表示减了 $i$ 次 $k$，目前有 $j$ 个右括号的概率。

$$f_{i,y}=\sum_{x=y-1}^{n}f_{i-1,x}\times\dfrac{x!}{(y-1)!}\times\dfrac{n-y+1}{n^{x-y+2}}$$

$$=\dfrac{n-y+1}{(y-1)!}\times n^y\times\sum_{x=y-1}^{n}f_{i-1,x}\times x!\times\dfrac{1}{n^{x+2}}$$

$$P_i=f_{k,i}$$

后缀和优化即可，时间复杂度 $O(nk)$。

设 $f(i,j)$ 表示若最终有 $i$ 个右括号，至少有 $j$ 个已匹配的括号对的方案数，则

$$E_i=\dfrac{2}{\binom{n}{i}}\sum_{j=1}^{\min(i,n-i)}f(i,j)$$

认为左括号代表 $(x,y)\to (x+1,y)$，右括号代表 $(x,y)\to (x,y+1)$，则至少匹配了 $j$ 给括号对的方案数等价于从 $(0,0)$ 走到 $(n-i,i)$，且不接触 $y=x+(i-j)+1$ 的方案数。

反射容斥，则

$$f(i,j)=\binom{n}{i}-\binom{n}{j-1}$$

汇总一下

$$ans=\sum_{i=1}^{n}f_{k,i}\times\dfrac{2}{\binom{n}{i}}\sum_{j=1}^{\min(i,n-i)}\left(\binom{n}{i}-\binom{n}{j-1}\right)$$

时间复杂度 $O(nk)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
namespace Math{
    #define N 10000
    #define MAXN (N+5)
    #define Mod 998244353
    inline int md(int x){
        return x>=Mod?x-Mod:x;
    }
    inline void add(int &x,int k){
        x=md(x+k);
    }
    int Pow(int x,int y){
        int ans=1;
        while(y){
            if(y&1){
                ans=1ll*ans*x%Mod;
            }
            x=1ll*x*x%Mod;
            y>>=1;
        }
        return ans;
    }
    int fra[MAXN],dfra[MAXN],pw[MAXN],dpw[MAXN];
    void init(int n){
        fra[0]=1;
        For(i,1,N){
            fra[i]=1ll*fra[i-1]*i%Mod;
        }
        dfra[N]=Pow(fra[N],Mod-2);
        dFor(i,N-1,0){
            dfra[i]=1ll*dfra[i+1]*(i+1)%Mod;
        }
        pw[0]=1;
        For(i,1,N){
            pw[i]=1ll*pw[i-1]*n%Mod;
        }
        dpw[N]=Pow(pw[N],Mod-2);
        dFor(i,N-1,0){
            dpw[i]=1ll*dpw[i+1]*n%Mod;
        }
    }
    inline int C(int n,int m){
        if(m>n||m<0||n<0) return 0;
        else return 1ll*fra[n]*dfra[m]%Mod*dfra[n-m]%Mod;
    }
}
using namespace Math;
int n,k,f[MAXN][MAXN],suf[MAXN];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>k;
    init(n);
    f[0][0]=1;
    For(i,1,k){
        dFor(j,n,0){
            suf[j]=md(suf[j+1]+1ll*f[i-1][j]*fra[j]%Mod*dpw[j+2]%Mod);
        }
        For(j,1,n){
            f[i][j]=1ll*(n-j+1)*dfra[j-1]%Mod*pw[j]%Mod*suf[j-1]%Mod;
        }
    }
    int ans=0;
    For(i,1,n){
        int m=min(i,n-i);
        int now=0;
        For(j,0,m-1){
            add(now,C(n,j));
        }
        now=md(m-1ll*now*Pow(C(n,i),Mod-2)%Mod+Mod);
        add(ans,1ll*f[k][i]*2%Mod*now%Mod);
    }
    cout<<ans<<endl;
    return 0;
}
```

:::
