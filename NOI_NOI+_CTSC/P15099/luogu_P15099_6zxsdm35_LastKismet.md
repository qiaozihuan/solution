考虑一个区间合法的判定，对于其中所有 b 类点 $x$，区间内要么存在 s 类点 $x$，要么存在 s 类点 $y,z$ 满足树上 $y\to z$ 的简单路径经过了 $x$，只需 $y,z$ 在 $x$ 的不同子树内即可，利用 DFS 序不同子树是容易直接判定的。

于是直接关注操作序列，对于所有 b 类点 $x$ 找出其左右各一对序列上距其最近的位于其不同子树的 s 类点，以及最近的 s 类点 $x$，找到这些信息后容易将 $x$ 的限制变为至多两个形如“对于左端点在 $[lq,rq]$ 内的区间，其右端点应在 $[lm,rm]$ 之外”的限制，转换后就是平凡的离线扫描线线段树区间覆盖状物。

考虑找要求的点，正反各扫一遍，线段树维护各个 DFS 序位置最近的序列下标，对每个点维护其各子树 DFS 序信息，容易实现。具体限制转化是繁琐但平凡的，可以参见代码部分。

```cpp
const int N=1e5+5;

int n,m;
vec<int> g[N];

int fa[N],sz[N],dp[N],son[N];
void dfs0(int x){
    sz[x]=1;dp[x]=dp[fa[x]]+1;
    for(auto y:g[x])if(y!=fa[x])fa[y]=x,dfs0(y),sz[x]+=sz[y],sz[y]>sz[son[x]]&&(son[x]=y);
}
int dcnt,dfn[N],tp[N];
vec<int> vs[N];
void dfs1(int x,int top){
    dfn[x]=++dcnt;tp[x]=top;
    if(son[x])dfs1(son[x],top);
    for(auto y:g[x])if(y!=fa[x]&&y!=son[x])dfs1(y,y);
    if(dfn[x]>1)vs[x].pub(dfn[x]-1);vs[x].pub(dfn[x]);
    if(son[x])vs[x].pub(dfn[son[x]]+sz[son[x]]-1);
    for(auto y:g[x])if(y!=fa[x]&&y!=son[x])vs[x].pub(dfn[y]+sz[y]-1);
    if(vs[x].back()<n)vs[x].pub(n);
}

namespace s1{
    int dat[N<<2];
    void modify(int k,int v,int x=1,int l=1,int r=n){
        if(l==r)return dat[x]=v,void();
        int m=l+r>>1;k<=m?modify(k,v,x<<1,l,m):modify(k,v,x<<1|1,m+1,r);
        dat[x]=max(dat[x<<1],dat[x<<1|1]);
    }
    int query(int lq,int rq,int x=1,int l=1,int r=n){
        if(lq>rq)return 0;
        if(lq<=l&&r<=rq)return dat[x];
        int m=l+r>>1,res=0;
        if(lq<=m)chmax(res,query(lq,rq,x<<1,l,m));
        if(m<rq)chmax(res,query(lq,rq,x<<1|1,m+1,r));
        return res;
    }
    int queryf(int lq,int rq){return max(query(1,lq-1),query(rq+1,n));}
    void build(int x=1,int l=1,int r=n){
        dat[x]=0;if(l==r)return ;
        int m=l+r>>1;build(x<<1,l,m),build(x<<1|1,m+1,r);
    }
}

char ch[N];int id[N];

int lfi[N],lse[N],lm[N];
int rfi[N],rse[N],rm[N];

namespace s2{
    int dat[N<<2],laz[N<<2];
    il void push(int x){
        dat[x<<1]+=laz[x],dat[x<<1|1]+=laz[x];
        laz[x<<1]+=laz[x],laz[x<<1|1]+=laz[x];
        laz[x]=0;
    }
    void modify(int lq,int rq,int v,int x=1,int l=1,int r=m){
        if(lq<=l&&r<=rq)return dat[x]+=v,laz[x]+=v,void();
        int m=l+r>>1;push(x);
        if(lq<=m)modify(lq,rq,v,x<<1,l,m);
        if(m<rq)modify(lq,rq,v,x<<1|1,m+1,r);
        dat[x]=min(dat[x<<1],dat[x<<1|1]);
    }
    int query(int x=1,int l=1,int r=m){
        if(dat[x])return 0;
        if(l==r)return l;
        int m=l+r>>1;push(x);
        if(!dat[x<<1|1])return query(x<<1|1,m+1,r);
        else return query(x<<1,l,m);
    }
}

void INIT(){}
void MAIN(){
	read(n);
    rep(i,2,n){sto int u,v;read(u,v);g[u].pub(v);g[v].pub(u);}
    dfs0(1),dfs1(1,1);
    read(m);rep(i,1,m)read(ch[i],id[i]);
    rep(i,1,m){int x=id[i];
        if(ch[i]=='s')s1::modify(dfn[x],i);
        else{
            lm[i]=s1::query(dfn[x],dfn[x]);
            lfi[i]=s1::queryf(dfn[x],dfn[x]);
            if(!lfi[i])continue;
            int t=lower_bound(vs[x].begin(),vs[x].end(),dfn[id[lfi[i]]])-vs[x].begin();
            if(!t||vs[x][t]>dfn[x]+sz[x]-1)lse[i]=s1::query(dfn[x]+1,dfn[x]+sz[x]-1);
            else lse[i]=max({s1::query(1,dfn[x]-1),s1::query(dfn[x]+1,vs[x][t-1]),s1::query(vs[x][t]+1,n)});
        }
    }
    s1::build();
    per(i,m,1){int x=id[i];
        if(ch[i]=='s')s1::modify(dfn[x],m-i+1);
        else{
            rm[i]=s1::query(dfn[x],dfn[x]);
            rfi[i]=s1::queryf(dfn[x],dfn[x]);
            if(!rfi[i])continue;
            int t=lower_bound(vs[x].begin(),vs[x].end(),dfn[id[m-rfi[i]+1]])-vs[x].begin();
            if(!t||vs[x][t]>dfn[x]+sz[x]-1)rse[i]=s1::query(dfn[x]+1,dfn[x]+sz[x]-1);
            else rse[i]=max({s1::query(1,dfn[x]-1),s1::query(dfn[x]+1,vs[x][t-1]),s1::query(vs[x][t]+1,n)});
        }
    }
    rep(i,1,m)rfi[i]=m-rfi[i]+1,rse[i]=m-rse[i]+1,rm[i]=m-rm[i]+1;
    sto struct node{int lq,rq,lm,rm;}ns[N<<1];int cnt(0);
    rep(i,1,m)if(ch[i]=='b'){int x=id[i];
        if(lfi[i]>lm[i]){
            int rlim=rfi[i];
            if(rlim<=m){
                int t1=lower_bound(vs[x].begin(),vs[x].end(),dfn[id[lfi[i]]])-vs[x].begin();
                int t2=lower_bound(vs[x].begin(),vs[x].end(),dfn[id[rfi[i]]])-vs[x].begin();
                if(t1==t2||(!t1||vs[x][t1]>dfn[x]+sz[x]-1)&&(!t2||vs[x][t2]>dfn[x]+sz[x]-1))rlim=rse[i];
            }chmin(rlim,rm[i]);
            ns[++cnt]={max(lse[i],lm[i])+1,lfi[i],i,rlim-1};
        }ns[++cnt]={max(lfi[i],lm[i])+1,i,i,min(rm[i],rse[i])-1};
    }
    sto vec<pii> v1[N],v2[N];
    rep(i,1,cnt)v1[ns[i].lq].pub(ns[i].lm,ns[i].rm),v2[ns[i].rq+1].pub(ns[i].lm,ns[i].rm);
    rep(i,1,m){
        for(auto [l,r]:v1[i])s2::modify(l,r,1);
        for(auto [l,r]:v2[i])s2::modify(l,r,-1);
        put(s2::query()-i+1);
    }
}
```
