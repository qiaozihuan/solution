可以看成按 $dep$ 一层一层的走，走完同层的所有点才能走下一层，下一个点和这个点的距离不能超过 $K$，求走完所有点的方案。

首先注意到要想答案不为 $0$，这个 $K$ 至少得满足每一层能够走完吧，考虑每一层的最大跨度，找到这一层所有点的 lca 处，显然至少有一次跳跃会跨过这个 lca，所以**无论某一层按什么顺序走，这层最大跨度是一定的**，至于最大跨度就是这一层最小 dfn 序和最大 dfn 序对应节点的距离。

设 $D$ 为每一层最大跨度的最大值，显然 $K<D$ 时答案 $0$，$K>D$ 时，可以证明任意结点都可以走到下一层的任意结点，所以这个答案就是每一层的点数阶乘乘起来。

考虑 $K=D$，感觉有很多种做法，可以考虑一个 DP，$f_u$ 表示走完 $u$ 所在层的所有点，最后停在 $u$，往下转移，如果 $K$ 不等于当前层最大跨度，那么就可以任意走到下一层的所有点。否则显然只有 lca 中 $u$ 所在子树的所有点能够被更新，在 lca 的下面的点上面记个桶就好了。

时间 $O(n \log n)$，精细实现可以 $O(n)$。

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
    const int mod=1000000007;
    ll Pow(ll x,ll y){
        ll ans=1,push=x;
        while(y){
            if(y&1)ans=ans*push%mod;
            push=push*push%mod;
            y>>=1;
        }
        return ans;
    }
    const int N=500005;
    int T;
    int n,Q;
    struct edge{
        int to;
        int next;
    }ed[N<<1];
    int cnt;
    int h[N];
    void add(int x,int y){
        ed[++cnt]={y,h[x]};
        h[x]=cnt;
    }
    int dep[N],st[25][N],up[25][N];
    int dfn[N],tim;
    int L[N],R[N];
    int D;
    int get(int x,int y){return dep[x]<dep[y]?x:y;}
    int bl[N],c[N],sz[N];
    vector<int>vec[N];
    void dfs(int x,int fa){
        dep[x]=dep[fa]+1,dfn[x]=++tim;
        bl[tim]=x;
        st[0][dfn[x]]=fa,up[0][x]=fa;
        if(dep[x]>D){
            D=dep[x];
            L[D]=R[D]=dfn[x];
        }
        L[dep[x]]=min(L[dep[x]],dfn[x]),R[dep[x]]=max(R[dep[x]],dfn[x]),++c[dep[x]];
        vec[dep[x]].push_back(x);
        sz[x]=1;
        for(int i=h[x];i;i=ed[i].next){
            int v=ed[i].to;
            if(v==fa)continue;
            dfs(v,x);
            sz[x]+=sz[v];
        }
    }
    void init(){
        for(int j=1;(1<<j)<=n;j++){
            for(int i=1;i+(1<<j)-1<=n;i++)st[j][i]=get(st[j-1][i],st[j-1][i+(1<<j-1)]);
        }
        for(int j=1;j<=20;j++){
            for(int i=1;i<=n;i++)up[j][i]=up[j-1][up[j-1][i]];
        }
    }
    int lca(int x,int y){
        if(x==y)return x;
        int l=dfn[x],r=dfn[y];
        if(l>r)swap(l,r);
        int p=__lg(r-l++);
        return get(st[p][l],st[p][r-(1<<p)+1]);
    }
    int dis(int x,int y){
        return dep[x]+dep[y]-2*dep[lca(x,y)];
    }
    int climb(int x,int f){
        for(int i=20;i>=0;i--)if(dep[up[i][x]]>dep[f])x=up[i][x];
        return x;
    }
    ll P[N],inv[N];
    ll f[N];
    signed main(){
        double Stim=clock();
        P[0]=1;
        for(int i=1;i<N;i++)P[i]=P[i-1]*i%mod;
        
        T=read();
        while(T--){
            n=read(),Q=read();
            for(int i=1;i<n;i++){
                int x=read(),y=read();
                add(x,y),add(y,x);
            }
            D=0;
            dfs(1,0);
            init();
            ll ans=1;
            int mxd=0;
            for(int i=1;i<=D;i++){
                mxd=max(mxd,dis(bl[L[i]],bl[R[i]]));
                ans=ans*P[c[i]]%mod;
            }
            f[1]=1;
            for(int i=1;i<=D;i++){
                static ll t[N];
                int nd=dis(bl[L[i]],bl[R[i]]);
                ll sum=0;
                for(int j:vec[i])sum=(sum+f[j])%mod;
                if(vec[i].size()>1){
                    for(int j:vec[i])f[j]=(sum-f[j]+mod)*P[vec[i].size()-2]%mod;
                }
                if(i<D){
                    ll all=0;
                    for(int j:vec[i])all=(all+f[j])%mod;
                    if(nd!=mxd){//任意转移
                        for(int j:vec[i+1])f[j]=all;
                    }else{
                        int l=lca(bl[L[i]],bl[R[i]]);
                        for(int j:vec[i]){
                            int pos=climb(j,l);
                            t[pos]=(t[pos]+f[j])%mod;
                        }
                        for(int j:vec[i+1]){
                            int pos=climb(j,l);
                            f[j]=(f[j]+t[pos])%mod;
                        }
                        for(int j:vec[i]){
                            int pos=climb(j,l);
                            t[pos]=0;
                        }
                    }
                }
            }
            ll res=0;
            for(int j:vec[D])res=(res+f[j])%mod;
            while(Q--){
                int x=read();
                if(x<mxd)cout<<0<<' ';
                else if(x>mxd)cout<<ans<<' ';
                else cout<<res<<' ';
            }
            cout<<'\n';


            for(int i=0;i<=n;i++)h[i]=dep[i]=dfn[i]=L[i]=R[i]=bl[i]=sz[i]=c[i]=f[i]=0,vec[i].clear();
            for(int j=0;j<=20;j++){
                for(int i=0;i<=n;i++)st[j][i]=up[j][i]=0;
            }
            cnt=tim=D=0;
        }

        double Ttim=clock();
        cerr<<(Ttim-Stim)/1000<<"\n";
        return 0;
    }
}
signed main(){
    Manaka_Ao::main();
    return 0;
}
```
