非常好 counting！

考虑一个紧密相连的边集 $S$，记其贡献为 $W(S)$，其方案数为 $f(S)$，那么答案就是 $\sum_{S} W(S) f(S)$。

直接考虑 $S$ 不好做，考虑子集反演，考虑钦定一个边集 $S$ 满足其一定紧密相连，设其方案数为 $g(S)$，则有 $g(S) = \sum_{S \subseteq T} f(T)$，子集反演得 $f(S) = \sum_{S \subseteq T} (-1)^{|S| - |T|} g(T)$。

把答案写出来：

$$
\begin{align*}
  ans &= \sum_{S} f(S) W(S) \\
  
      &= \sum_{S} \sum_{S \subseteq T} (-1)^{|T| - |S|}W(S)g(T) 
\end{align*}
$$

注意 $W(S)$ 其实是好算的，将边集里面相连的点缩一起，然后就是树上拓扑序，不妨设有 $k$ 个连通块，则就是 $\frac{k!}{ \prod sz_x}$。

考虑把边分类，即为 $S$ 的边和 $T / S$ 的边有以及 $\notin T$ 的边，在树上 DP 时，我们应该要记录联通块数量以及一个 $0/1$ 表示有没有连接过儿子，因为一个点显然只能连接一个儿子。

考虑转移就是分讨三种边的贡献，$T / S$ 边需要乘上 $-1$ 的容斥系数，$\notin T$ 的边需要乘上 $sz_v ^{-1}$，除了 $\notin S$ 的边都需要结算异或和。

最后考虑拆位，只需要记录每一位的带权和即可，做树上背包，时间 $O(n^2 \log V)$，空间可以 $O(n \log V)$。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
using namespace std;
namespace Manaka_Ao{
    #define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
    char buf[1<<20],*p1=buf,*p2=buf;
    inline ull read(){
        ull ans=0,w=1;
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
    struct Mod{
        ll m, p;
        void init(int pp) { m = ((__int128)1 << 64) / pp; p = pp; }
        ll operator ()(ll x)
        {
            return x - ((__int128(x) * m) >> 64) * p;
        }
    } M;
    const int N=1005;
    ll P[N];
    const int B=63;
    ll inv[N];
    int n;
    ull a[N];
    vector<int>e[N];
    basic_string<int>f[N][65][2][2];//f_{i,b,0/1,0/1,j}
    int sz[N];
    void dfs(int x,int fa){
        sz[x]=1;for(int v:e[x])if(v!=fa)dfs(v,x),sz[x]+=sz[v];
    }
    void add(int &x,int y){x+=y;if(x>=mod)x-=mod;}
    void del(int &x,int y){x-=y;if(x<0)x+=mod;}
    void dp(int x,int fa){
        for(int v:e[x])if(v!=fa)dp(v,x);
        for(int i=0;i<=B;i++)for(int j:{0,1})for(int k:{0,1})f[x][i][j][k].resize(sz[x]+5);
        int s=1;
        for(int i=0;i<=B;i++)f[x][i][(a[x]>>i)&1ull][0][1]=1;
        for(int v:e[x])if(v!=fa){
            //S
            static int tf[65][2][2][N];
            memset(tf,0,sizeof tf);
            for(int j=0;j<=B;j++){
                for(int k:{0,1}){
                    for(int p=1;p<=s;p++){
                        if(!f[x][j][k][0][p])continue;
                        for(int q=1;q<=sz[v];q++){
                            add(tf[j][k][1][p+q-1],M(1ll*f[x][j][k][0][p]*f[v][j][0][0][q]));
                            add(tf[j][k][1][p+q-1],M(1ll*f[x][j][k][0][p]*f[v][j][0][1][q]));
                            add(tf[j][!k][1][p+q-1],M(1ll*f[x][j][k][0][p]*f[v][j][1][0][q]));
                            add(tf[j][!k][1][p+q-1],M(1ll*f[x][j][k][0][p]*f[v][j][1][1][q]));
                        }
                    }
                }
            }
            //T-S
            static ll sum[N];
            memset(sum,0,sizeof sum);
            for(int p=0;p<=sz[v];p++){//f[v][i][1][0/1][p]
                for(int j=0;j<=B;j++){
                    sum[p]=M(sum[p]+M((f[v][j][1][0][p]+f[v][j][1][1][p])*((1ull<<j)%mod)));
                }
            }
            for(int j=0;j<=B;j++){
                for(int k:{0,1}){
                    for(int p=1;p<=s;p++){
                        if(!f[x][j][k][0][p])continue;
                        for(int q=1;q<=sz[v];q++){
                            del(tf[j][k][1][p+q-1],M(f[x][j][k][0][p]*sum[q]));//容斥掉
                        }
                    }
                }
            }
            //notin T
            for(int j=0;j<=B;j++){
                for(int k:{0,1}){
                    for(int p=1;p<=s;p++){
                        if(!f[x][j][k][0][p]&&!f[x][j][k][1][p])continue;
                        for(int q=1;q<=sz[v];q++){
                            add(tf[j][k][0][p+q],M(M(f[x][j][k][0][p]*sum[q])*inv[q]));
                            add(tf[j][k][1][p+q],M(M(f[x][j][k][1][p]*sum[q])*inv[q]));
                        }
                    }
                }
            }
            s+=sz[v];
            for(int i=0;i<=B;i++)for(int j:{0,1})for(int k:{0,1})for(int p=1;p<=s;p++)f[x][i][j][k][p]=tf[i][j][k][p];
            for(int i=0;i<=B;i++)for(int j:{0,1})for(int k:{0,1})basic_string<int>().swap(f[v][i][j][k]);
        }
    }
    signed main(){
        M.init(mod);
        P[0]=1;for(int i=1;i<N;i++)P[i]=P[i-1]*i%mod;
        for(int i=0;i<N;i++)inv[i]=Pow(i,mod-2);
        n=read();for(int i=1;i<=n;i++)a[i]=read();
        for(int i=1;i<n;i++){
            int x=read(),y=read();
            e[x].push_back(y),e[y].push_back(x);
        }
        dfs(1,0);
        dp(1,0);
        ll ans=0;
        static ll sum[N];
        for(int i=1;i<=n;i++){
            for(int j=0;j<=B;j++)sum[i]=(sum[i]+(f[1][j][1][0][i]+f[1][j][1][1][i])*((1ull<<j)%mod)%mod)%mod;
            ans=(ans+sum[i]*P[i-1]%mod)%mod;
        }
        cout<<ans<<'\n';
        return 0;
    }
}
signed main(){
    Manaka_Ao::main();
    return 0;
}
```
