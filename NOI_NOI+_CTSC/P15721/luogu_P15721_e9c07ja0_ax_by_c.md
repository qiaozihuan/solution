观察 $1$ 和 $2$ 不相邻的情况，发现它们之间路径上的点会先变成 $2$ 然后把 $1$ 也变成 $2$，因此需要 $2$ 对应的 $1$ 的子树存在 $3$，而由于 $1$ 会变成 $2$，所以 $1$ 不能有其他子树。

继续观察，发现 $2$ 只能是叶子，否则子树内和子树外都要变成 $2$，就要同时存在 $3$，矛盾。

归纳一下可知合法情况为：

- 从 $1$ 开始不断加入 $2,\dots,x$ 直到不相邻，或加完了所有数。

- 将加入的数看成一个点作为根，则根只能有 $1$ 个子树，不断选择该子树中度数为 $1$ 的点作为 $x+1,x+2,\dots,n$，注意该子树的根不能为 $x+1$。

枚举第一部分和第二部分的分界，需要对每个子树和反子树求无根拓扑序数。

熟知有根拓扑序数为 $\frac{n!}{\prod sz}$，换根即可做到单次 $O(n)$，总时间复杂度 $O(n^2)$。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
#define SZ(x) (int)((x).size())
using namespace std;
namespace c0dE1ng{
constexpr int mod=998244353;
// constexpr int N=3005;
constexpr int N=2005;
inline void inc(int &x,int y){x+=y,x-=x>=mod?mod:0;}
inline void dec(int &x,int y){x-=y,x+=x<0?mod:0;}
inline int ksm(int a,int b,const int p){a%=p;int r=1;while(b){if(b&1)r=r*1ll*a%p;a=a*1ll*a%p,b>>=1;}return r%p;}
inline int inv(const int x){return ksm(x,mod-2,mod);}
int fac[N],finv[N],iv[N];
inline void Init(int n){
    fac[0]=1;rep(i,1,n)fac[i]=fac[i-1]*1ll*i%mod;
    finv[n]=inv(fac[n]);per(i,n,1)finv[i-1]=finv[i]*1ll*i%mod;
    iv[0]=1;rep(i,1,n)iv[i]=finv[i]*1ll*fac[i-1]%mod;
}
int n;vector<int>g[N];
int fa[N],f1[N],f2[N];
void dfs1(int u){for(auto v:g[u])if(v!=fa[u])fa[v]=u,dfs1(v);}
int sz[N],F1[N],F2[N];
void dfs2(int u,int pre){
    sz[u]=F1[u]=1;
    for(auto v:g[u])if(v!=pre)dfs2(v,u),sz[u]+=sz[v],F1[u]=F1[u]*1ll*F1[v]%mod;
    F1[u]=F1[u]*1ll*iv[sz[u]]%mod;
}
int pm[N],sm[N],Fs;
void dfs3(int u,int pre){
    F2[u]=F2[u]*1ll*iv[sz[0]-sz[u]]%mod,inc(Fs,F2[u]*1ll*F1[u]%mod*sz[u]%mod);
    rep(i,0,SZ(g[u])-1)pm[i]=sm[i]=g[u][i]==pre?F2[u]:F1[g[u][i]];
    rep(i,1,SZ(g[u])-1)pm[i]=pm[i]*1ll*pm[i-1]%mod;per(i,SZ(g[u])-2,0)sm[i]=sm[i]*1ll*sm[i+1]%mod;
    rep(i,0,SZ(g[u])-1)F2[g[u][i]]=(i?pm[i-1]:1)*1ll*(i<SZ(g[u])-1?sm[i+1]:1)%mod;
    for(auto v:g[u])if(v!=pre)dfs3(v,u);
}
inline int calc(int u,int pre){return dfs2(u,pre),sz[0]=sz[u],F2[u]=1,Fs=0,dfs3(u,pre),Fs*1ll*fac[sz[0]-1]%mod;}
inline int getf(int x,int y){return y==fa[x]?f2[x]:f1[y];}
void main(){
    cin.tie(0)->sync_with_stdio(0);
    cin>>n,Init(n);rep(_,1,n-1){int x,y;cin>>x>>y;g[x].pb(y),g[y].pb(x);}
    dfs1(1);rep(i,1,n)f1[i]=calc(i,fa[i]);rep(i,2,n)f2[i]=calc(fa[i],i);
    int ans=f1[1];
    rep(i,2,n){
        if(SZ(g[i])==1)continue;inc(ans,f2[i]*1ll*f1[i]%mod);
        if(SZ(g[i])==2){
            int o=g[i][0]^g[i][1]^fa[i];
            dec(ans,f2[i]*1ll*f1[o]%mod);
        }
    }
    rep(i,2,n){
        if(SZ(g[fa[i]])==1)continue;inc(ans,f2[i]*1ll*f1[i]%mod);
        if(SZ(g[fa[i]])==2){
            int o=g[fa[i]][0]^g[fa[i]][1]^i;
            dec(ans,(fa[fa[i]]==o?f2[fa[i]]:f1[o])*1ll*f1[i]%mod);
        }
    }
    cout<<ans<<'\n';
}
}
int main(){
    // [[maybe_unused]]auto bot1=freopen("color.in","r",stdin);
    // [[maybe_unused]]auto bot2=freopen("color.out","w",stdout);
    auto _Tbe=TIME;
    c0dE1ng::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tbe<<'\n';
    return 0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static color.cpp -o color.exe;size color.exe;./color.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined color.cpp -o color.exe;size color.exe;./color.exe
*/
```
:::
