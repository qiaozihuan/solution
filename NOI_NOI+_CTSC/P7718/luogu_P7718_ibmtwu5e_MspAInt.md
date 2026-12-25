先差分。现在一次操作是选定 $0\le l<n$，$1\le r\le n$，$x$，然后令 $a_l\gets a_l-x,a_r\gets a_r+x$，要求是除 $a_0,a_n$ 外所有数变成 0。

考虑把一次操作连边 $(l,r,x)$，明显不允许重边。最后会得出一片森林，因为任何一个环上删去一条边都仍能调整合法且更优。

一个森林中的一棵树什么时候合法：

* 若树中点权和为 $0$，容易构造边权使操作后全树点权为 $0$ 且每条边恰好操作一次。由于是加法，操作有交换律。
* 若一棵树中包含 $0$ 或 $n$ 一点，直接合法。构造同理。

由于时间复杂度只允许 $\Theta(3^{n-1})$，我们先抛去 $0,n$。

考虑最优化操作数，即最小化边数，即最大化连通块数：设 $f_S$ 表示尚有点集 $S$ 未加入森林时，最大的连通块数；$g_S$ 表示对应方案数。枚举 $T\subseteq S$，若该子集权值和为 $0$，有 $|T|^{|T|-2}$ 种方案构造一棵树（prufer 有标号树计数）。由此可转移。

实际上森林会被 dp 以不同顺序构造 $f_S!$ 次，因此 $g_S\gets\dfrac{g_S}{f_S!}$。

最后枚举 $S,T\subseteq S$，在 $T$ 额外加入 $n$，$\complement_S T$ 额外加入 $0$，分别再构造两棵树（最优解中 $0,n$ 必然不在一棵树，因为全局加没用）。向答案转移二元组 $(n-f_S,(n-f_S)!(|T|+1)^{|T|-1}(|\complement_S T|+1)^{|\complement_S T|-1}g_S)$ 即可。

:::success
```cpp
#include<bits/stdc++.h>
#define LL long long
#define fi first
#define se second
using namespace std;

const int N=20,mod=1e9+7;
int n,a[N],f[1<<17],g[1<<17],pw[N],inv[N],ans,cnt;
LL h[1<<17];

int qpow(int x,int y){
    int ret=1;
    while(y){
        if(y&1)ret=1ll*ret*x%mod;
        y>>=1;x=1ll*x*x%mod;
    }
    return ret;
}

signed main(){
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    scanf("%d",&n);
    for(int i=1;i<=n;i++)scanf("%d",&a[i]);
    for(int i=0;i<=n;i++)a[i]-=a[i+1];
    //-1 -1 -1 3
    n--;
    inv[0]=1;
    for(int i=1;i<=n+1;i++){
        inv[i]=1ll*inv[i-1]*qpow(i,mod-2)%mod;
        pw[i]=1;
        for(int j=1;j<=i-2;j++)pw[i]=1ll*pw[i]*i%mod;
    }
    int S=(1<<n)-1;
    for(int i=1;i<=S;i++)
        for(int j=1;j<=n;j++)if(i>>j-1&1)h[i]+=a[j];
    memset(f,-0x3f,sizeof(f));
    f[S]=0;g[S]=1;
    for(int i=S;i;i--)
        for(int j=i;j;j=(j-1)&i)if(!h[j]){
            int c=__builtin_popcount(j);
            if(f[i^j]<f[i]+1)f[i^j]=f[i]+1,g[i^j]=1ll*g[i]*pw[c]%mod;
            else if(f[i^j]==f[i]+1)g[i^j]=(g[i^j]+1ll*g[i]*pw[c])%mod;
        }
    ans=1e9,cnt=0;
    for(int i=0;i<=S;i++){
        // printf("%d %d %d\n",i,f[i],g[i]);
        // if(g[i])printf("%d--------------------\n",i);
        if(n-f[i]>ans)continue;
        int j=i,p=__builtin_popcount(i),q,x;
        while(1){
            q=__builtin_popcount(j);
            x=1ll*g[i]*inv[f[i]]%mod*pw[q+1]%mod*pw[p-q+1]%mod;
            if(n-f[i]<ans)ans=n-f[i],cnt=x;
            else cnt=(cnt+x)%mod;
            if(!j)break;
            j=(j-1)&i;
        }
    }
    printf("%d\n%d\n",ans,1ll*cnt*qpow(inv[ans],mod-2)%mod);
    return 0;
}
```
:::
