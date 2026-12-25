二合一卡常题。我一年前咋不会？

## 1

本质上是拓展白色连通块，每次带权选蓝点拓展。

贡献拆到每个蓝点上，求它被选中的概率。

即首次选到它子树时选了它，即 $\frac{a_u}{sum_u}$。

于是容易写出 $O(nm\log P)$ 暴力。

## 2

设 $\text{lca}(x,y)=g$。

则 $g$ 的祖先取子树外 $sum$，$g$ 子树内不在路径上的点和子树外其他点取子树内 $sum$。

设 $p_u=\frac{a_u}{Isum_u},q_u=\frac{a_{fa_u}}{Osum_u}$，则只需要维护 $p,q$ 的全局和与链和。

一次操作只交换相邻 $a$，即只有一个点的 $Isum,Osum$ 改变。

于是就转化为了单点修改和给一个点的所有儿子乘一个值。

考虑重剖，对于链顶的修改可以在父亲处打标记跳链查询，其余部分可以用 dfn BIT 维护。

于是可以做到 $O(m(\log n+\log P))$。

## 3

逆元是比较慢的，尽量记忆化吧。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
using namespace std;
constexpr int MB=1<<20;struct FastIO{
	char ib[MB+100],*p,*q;char ob[MB+100],*r,stk[128];int tp;FastIO(){p=q=ib,r=ob,tp=0;}~FastIO(){fwrite(ob,1,r-ob,stdout);}
	char read_char(){if(p==q){p=ib,q=ib+fread(ib,1,MB,stdin);if(p==q)return 0;}return *p++;}template<typename T>void read_int(T& x){char c=read_char(),l=0;for(x=0;!isdigit(c);c=read_char())l=c;for(;isdigit(c);c=read_char())x=x*10-'0'+c;if(l=='-')x=-x;}
    void write_char(char c){if(r-ob==MB)r=ob,fwrite(ob,1,MB,stdout);*r++=c;}template<typename T>void write_int(T x){if(x<0)write_char('-'),x=-x;do stk[++tp]=x%10+'0';while(x/=10);while(tp)write_char(stk[tp--]);}
}IO;
constexpr int mod=1e9+7,N=5e5+5;
inline int red(int x){return x>=mod?x-mod:x;}
inline void inc(int &x,int y){x=red(x+y);}
inline void dec(int &x,int y){x=red(x+mod-y);}
inline int ksm(int a,int b,int p){a%=p;int r=1;while(b){if(b&1)r=1ll*r*a%p;a=1ll*a*a%p,b>>=1;}return r%p;}
inline int inv(int x){return ksm(x,mod-2,mod);}
struct BIT{
    inline int lb(int x){return x&(-x);}
    int n,tr[N];inline void Init(int nn){rep(i,1,n=nn)tr[i]=0;}
    inline void add(int i,int z){for(;i<=n;i+=lb(i))inc(tr[i],z);}
    inline int ask(int i){int z=0;for(;i;i-=lb(i))inc(z,tr[i]);return z;}
}tp,tq;
int n,m,eu[N],ev[N],a[N];vector<int>g[N];
int fa[N],de[N],lt[N],sz[N],sn[N];
int sum[N],p[N],q[N],ml[N];
void dfs1(int u){
    sum[u]=a[u],sz[u]=1;
    const int x=u,y=lt[x],z=lt[y],t=de[x]+de[z]==de[y]<<1?z:x;
    for(auto v:g[u])if(v!=fa[u]){
        fa[v]=u,de[v]=de[u]+1,lt[v]=t;
        dfs1(v),inc(sum[u],sum[v]),sz[u]+=sz[v];
        if(sz[v]>sz[sn[u]])sn[u]=v;
    }
}
inline int lca(int x,int y){
    if(de[x]>de[y])swap(x,y);while(de[x]<de[y])y=de[x]<=de[lt[y]]?lt[y]:fa[y];
    while(x!=y)lt[x]==lt[y]?(x=fa[x],y=fa[y]):(x=lt[x],y=lt[y]);return x;
}
int top[N],Tim,Tl[N],Tr[N];
void dfs2(int u,int tp){
    Tl[u]=++Tim,top[u]=tp;if(sn[u])dfs2(sn[u],tp);
    for(auto v:g[u])if(v!=fa[u]&&v!=sn[u])dfs2(v,v);Tr[u]=Tim;
}
int Is[N],Ids[N];
int main(){
    IO.read_int(n),IO.read_int(m);rep(i,1,n)IO.read_int(a[i]);
    rep(i,1,n-1)IO.read_int(eu[i]),IO.read_int(ev[i]),g[eu[i]].pb(ev[i]),g[ev[i]].pb(eu[i]);
    de[1]=1,dfs1(1),dfs2(1,1);
    int ps=0;tp.Init(n),tq.Init(n);rep(i,1,n){
        Is[i]=inv(sum[i]),Ids[i]=inv(red(sum[1]+mod-sum[i]));
        p[i]=1ll*a[i]*Is[i]%mod,q[i]=1ll*a[fa[i]]*Ids[i]%mod;
        inc(ps,p[i]),tp.add(Tl[i],p[i]),tp.add(Tr[i]+1,mod-p[i]);
        if(top[i]!=i)tq.add(Tl[i],q[i]),tq.add(Tr[i]+1,mod-q[i]);
    }
    rep(i,0,n)ml[i]=1;
    while(m--){
        int o;IO.read_int(o);
        if(o==1){
            int k;IO.read_int(k);int x=eu[k],y=ev[k];if(fa[y]==x)swap(x,y);
            int wx=0,wy=0,wz;
            inc(sum[x],red(a[y]+mod-a[x])),swap(a[x],a[y]);
            Is[x]=inv(sum[x]),Ids[x]=inv(red(sum[1]+mod-sum[x]))%mod;
            dec(wx,p[x]),p[x]=1ll*a[x]*Is[x]%mod;
            dec(wy,p[y]),p[y]=1ll*a[y]*Is[y]%mod;
            inc(wx,p[x]),inc(ps,wx),tp.add(Tl[x],wx),tp.add(Tr[x]+1,mod-wx);
            inc(wy,p[y]),inc(ps,wy),tp.add(Tl[y],wy),tp.add(Tr[y]+1,mod-wy);
            int t=1ll*a[x]*inv(a[y])%mod,s;
            ml[x]=1ll*ml[x]*t%mod,ml[y]=1ll*ml[y]*inv(t)%mod;
            s=sn[x];if(s){
                wz=0,dec(wz,q[s]),q[s]=1ll*a[x]*Ids[s]%mod;
                inc(wz,q[s]),tq.add(Tl[s],wz),tq.add(Tr[s]+1,mod-wz);
            }
            s=sn[y];if(s!=x){
                wz=0,dec(wz,q[s]),q[s]=1ll*a[y]*Ids[s]%mod;
                inc(wz,q[s]),tq.add(Tl[s],wz),tq.add(Tr[s]+1,mod-wz);
                q[x]=1ll*a[y]*Ids[x]%mod*inv(ml[y])%mod;
            }
            else{
                wz=0,dec(wz,q[x]),q[x]=1ll*a[y]*Ids[x]%mod;
                inc(wz,q[x]),tq.add(Tl[x],wz),tq.add(Tr[x]+1,mod-wz);
            }
        }
        if(o==2){
            int x,y;IO.read_int(x),IO.read_int(y);int g=lca(x,y),res=ps;
            dec(res,tp.ask(Tl[x])),dec(res,tp.ask(Tl[y])),inc(res,tp.ask(Tl[g]));
            inc(res,tq.ask(Tl[g]));for(int t=top[g];t;t=top[fa[t]])inc(res,1ll*q[t]*ml[fa[t]]%mod);
            IO.write_int(res),IO.write_char('\n');
        }
    }
    return 0;
}
/*
ulimit -v 1048576;ulimit -s 1048576
g++ -O2 -std=c++14 -static A.cpp -o %;size %;time ./% A.cpp < A.in > A.out
ulimit -s 1048576
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o %;size %;time ./% A.cpp < A.in > A.out
*/
```
