~~非常好卡常，使我破防。~~

注意到树有根，考虑树上启发式合并。

考虑质因数分解以后将贡献放到对应的质因数上进行计算，此时发现会算重。如果有两个数的最大公因数不为 $1$，会导致它们的贡献被统计若干次。

怎么去处理呢？

我们可以改为将贡献放到因数 $d$ 上，然后进行容斥，容易想到容斥项系数为 $(-1)^{\pi(d)}$，其中 $\pi(d)$ 表示 $d$ 的质因数个数。紧接着，我们发现对于 $a_i=4$ 没有产生贡献。我们让每一个数的分解形式的指数都为 $1$，就解决了这个问题。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=2e5+3,M=5e5+3,P=998244353;
inline int ad(int x,ll y){return x+y>=P?x+y-P:x+y;}
inline int dt(int x,ll y){return x-y<0?x-y+P:x-y;}
inline int read(){
    int x=0;char c=getchar();
    while(c<'0'||c>'9')c=getchar();
    while(c>='0'&&c<='9')x=(x<<3)+(x<<1)+(c^48),c=getchar();
    return x;
}
vector<int>e[N],d[N];
int sz[N],son[N],cnt[M],p[M],dfn[N],id[N],tmp[M],a[N],b[N];
int n,tot,tim,res;
bool vis[M];
void add(int u,int v){
    e[u].push_back(v);
    e[v].push_back(u);
}
void dfs1(int x,int f){
    sz[x]=1;dfn[x]=++tim;id[tim]=x;
    for(auto y:e[x])if(y^f){
        dfs1(y,x);
        sz[x]+=sz[y];
        if(sz[son[x]]<sz[y])son[x]=y;
    }
}
void clear(int x,int f){
    int len=dfn[x]+sz[x]-1;
    for(int k=dfn[x];k<=len;++k){
        int x=id[k];
        for(auto y:d[x])tmp[y]=dt(tmp[y],a[x]);
    }
}
void ins1(int x,int f){
    int len=dfn[x]+sz[x]-1;
    for(int k=dfn[x];k<=len;++k){
        int x=id[k];
        for(auto y:d[x])
        if(cnt[y]&1)res=ad(res,1ll*tmp[y]*a[x]%P);
        else res=dt(res,1ll*tmp[y]*a[x]%P);
    }
}
void ins2(int x,int f){
    int len=dfn[x]+sz[x]-1;
    for(int k=dfn[x];k<=len;++k){
        int x=id[k];
        for(auto y:d[x])tmp[y]=ad(tmp[y],a[x]);
    }
}
void solve(int x,int f){
    res=0;
    for(auto y:e[x])
        if(y!=f&&y!=son[x])
            solve(y,x),clear(y,x);
    if(son[x])solve(son[x],x);
    res=0;
    for(auto y:e[x])
        if(y!=f&&y!=son[x])
            ins1(y,x),ins2(y,x);
    for(auto y:d[x]){
        if(cnt[y]&1)res=ad(res,1ll*tmp[y]*a[x]%P);
        else res=dt(res,1ll*tmp[y]*a[x]%P);
        tmp[y]=ad(tmp[y],a[x]);
    }
    b[x]=res;
}
int main(){
    int u,v,w,x,y,z;
    for(int i=2;i<M;++i){
        if(!vis[i])p[++tot]=i;
        for(int j=1;j<=tot&&p[j]*i<M;++j){
            vis[i*p[j]]=1;
            if(i%p[j]==0)break;
        }
    }
    for(int i=1;i<M;++i){
        int k=i;
        for(int j=1;p[j]*p[j]<=k;++j)
            while(k%p[j]==0)++cnt[i],k/=p[j];
        if(k>1)++cnt[i];
    }
    n=read();
    for(int i=1;i<=n;++i){
        a[i]=read();int k=a[i];vector<int>l;
        for(int j=1;p[j]*p[j]<=k;++j)
            if(k%p[j]==0){
                l.push_back(p[j]);
                while(k%p[j]==0)k/=p[j];
            }
        if(k>1)l.push_back(k);
        int len=l.size();
        for(int s=1;s<1<<len;++s){
            int k=1;
            for(int i=0;i<len;++i)
                if(s&(1<<i))k*=l[i];
            d[i].push_back(k);
        }
    }
    for(int i=1;i<n;++i)add(read(),read());
    dfs1(1,0);solve(1,0);
    for(int i=1;i<=n;++i)printf("%d\n",b[i]);
    return 0;
}
```
