考虑 prufer，叶子很明显在 prufer 序列中不会出现，那么叶子数量就等于 $[2,n]$ 中没有在 prufer 序列中出现的个数。

写出 $g_i$ 为恰好有 $i$ 个没有出现，$f_i$ 为钦定了 $i$ 个没有出现，有：

$$
f_i = (n-i)^{n-2} \binom{n-1}{i}
$$

则有：

$$
g_i = \sum_{j \ge i} (-1)^{j-i} \binom{j}{i} f_j
$$

带回答案式，记 $m = \lfloor \frac{n}{2} \rfloor +1$，答案为：

$$
\begin{align*}

  ans &= \sum_{i=m}^{n-1} g_i  \\
      &= \sum_{i=m}^{n-1} \sum_{j=i}^{n-1} (-1)^{j-i} \binom{j}{i}f_j \\
      &= \sum_{j=m}^{n-1} (n-j)^{n-2} \binom{n-1}{j} \sum_{i=m}^j (-1)^{j-i}\binom{j}{i} \\
      &= \sum_{j=m}^{n-1} (n-j)^{n-2} \binom{n-1}{j} (-1)^{j-m} \binom{j-1}{m-1}

\end{align*}
$$

至于最后的那个 $\sum_{i=m}^j (-1)^{j-i}\binom{j}{i} = (-1)^{j-m} \binom{j-1}{m-1}$ 可以归纳证明，可以直接计算。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
using namespace std;
namespace Manaka_Ao{
    #define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
    char buf[1<<20],*p1=buf,*p2=buf;
    inline int read(){
        int ans=0,w=1;
        char ch=getchar();
        while(ch<48||ch>57){
           if(ch=='-')w=-1;
           ch=getchar();
        }
        while(ch>=48&&ch<=57){
           ans=(ans<<1)+(ans<<3)+ch-48;
           ch=getchar();
        }
        return w*ans;
    }
    const int N=100005;
    const int mod=998244353;
    ll Pow(ll x,ll y){
        ll ans=1,push=x;
        while(y){
            if(y&1)ans=ans*push%mod;
            push=push*push%mod;
            y>>=1;
        }
        return ans;
    }
    ll P[N],inv[N];
    ll C(int x,int y){
        if(x<0||y<0||y>x)return 0;
        return P[x]*inv[y]%mod*inv[x-y]%mod;
    }
    int T,n;
    signed main(){
        P[0]=1;for(int i=1;i<N;i++)P[i]=P[i-1]*i%mod;
        inv[N-1]=Pow(P[N-1],mod-2);for(int i=N-2;i>=0;i--)inv[i]=inv[i+1]*(i+1)%mod;
        T=read();
        while(T--){
            n=read();
            if(n==1){
                cout<<1<<'\n';
                continue;
            }
            ll ans=0;
            for(int i=n/2+1;i<n;i++){
                ll now=Pow(n-i,n-2)*C(n-1,i)%mod*C(i-1,n/2)%mod;
                if((i-(n/2+1))&1)ans=(ans-now+mod)%mod;
                else ans=(ans+now)%mod;
            }
            cout<<ans<<'\n';
        }
        return 0;
    }
}
signed main(){
    Manaka_Ao::main();
    return 0;
}
```
