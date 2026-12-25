很板。

以下的 $t_i$ 为题面中的 $x_{i-1}$。

---

设 $dp_{i,x}$ 表示填到第 $i$ 个位置，且这个位置填 $x$ 的合法方案数。则只有 $t_i|x$ 的 $dp_{i,x}$ 才是非 $0$ 的，因此转移的实际有效状态数是可接受（$n\log n$）的。

转移就很板了。

容易得朴素转移
$$
dp_{i,x}=\sum_{y=1}^m[\gcd(x,y)=t_i]dp_{i-1,y}
$$
将 $\gcd$ 等号右边改成 $1$ 方便处理
$$
=\sum_{y=1}^{\frac{m}{t_i}}[\gcd(\frac{x}{t_i},y)=1]dp_{i-1,t_iy}
$$
莫反
$$
=\sum_{y=1}^{\frac{m}{t_i}}dp_{i-1,t_iy}\sum_{d|y,d|\frac{x}{t_i}}\mu(d)
$$
交换枚举顺序
$$
=\sum_{d|\frac{x}{t_i}}\mu(d)\sum_{y=1}^{\frac{m}{t_id}}dp_{i-1,t_idy}
$$
然后枚举 $d$，对能造成贡献的 $x$ 转移即可。

时间复杂度为
$$
\sum_{i=1}^m\sum_{d=1}^{\frac{m}{i}}\frac{m}{id}\\
=m\sum_{i=1}^m\frac{1}{i}\sum_{d=1}^{\frac{m}{i}}\frac{1}{d}
$$
就是 $O(m\log^2m)$ 的了，并且跑不满。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5,mod=998244353;
int n,m,t[N],dp[N],tmp[N];
int p[N],tot,mu[N];
bool f[N];
inline void add(int &a,int b){a+=b,a=(a>=mod?a-mod:a);}
void init(){
    mu[1]=1;
    for(int i=2;i<=m;i++){
        if(!f[i]) p[++tot]=i,mu[i]=-1;
        for(int j=1,k;j<=tot&&(k=p[j]*i)<=m;j++){
            f[k]=1;
            if(i%p[j]==0){mu[k]=0;break ;}
            mu[k]=-mu[i];
        }
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    init();
    for(int i=2;i<=n;i++) cin>>t[i];
    for(int i=1;i<=m;i++) dp[i]=1;
    t[1]=1;
    for(int i=2;i<=n;i++){
        for(int j=t[i-1];j<=m;j+=t[i-1]) tmp[j]=dp[j],dp[j]=0;
        int L=m/t[i];
        for(int d=1;d<=L;d++){
            int s=0,L1=L/d;
            for(int y=1;y<=L1;y++) add(s,tmp[t[i]*d*y]);
            s=s*(mod+mu[d])%mod;
            for(int x=d;x<=L;x+=d) add(dp[x*t[i]],s);
        }
        for(int j=t[i-1];j<=m;j+=t[i-1]) tmp[j]=0;
    }
    int ans=0;
    for(int i=1;i<=m;i++) add(ans,dp[i]);
    cout<<ans<<'\n';
    return 0;
}/*
*/
```
:::
