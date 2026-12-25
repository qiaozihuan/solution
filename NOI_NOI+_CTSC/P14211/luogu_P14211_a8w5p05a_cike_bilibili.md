首先我们分讨一下两条路径的位置，并把每个路径先挂到 LCA 上。

+ 两条路径有相同的 LCA。

我们枚举这个 LCA，对挂在上面的路径端点建虚树。我们不妨枚举那个路径交的一个端点，维护这个子树内的那些路径伸出去的另一个端点，并维护两两之间深度最大的 LCA，我们可以证明只需要按照 dfs 序排序，然后维护相邻的两个的 LCA 即可，这个可以用线段树合并做到 $O((n+k) \log n)$。

+ 两条路径的 LCA 呈祖先后代关系。

这时两个路径的交一定是一条祖先后代链，考虑 dfs 时记录祖先往下伸进去的点，按照 dfs 序排序，枚举挂着的路径的每个端点，找到 dfs 序的前驱和后继即可更新。

实际上不建虚树也可以，看实现吧。

总时间复杂度 $O((n+k) \log n)$。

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
    const int N=200005;
    int n,K;
    vector<int>e[N],g[N];
    int dfn[N],sz[N],up[N],dep[N],bl[N],st[25][N],tim;
    int get(int x,int y){return dep[x]<dep[y]?x:y;}
    int gd(int x,int y){if(!x||!y)return x|y;return dep[x]>dep[y]?x:y;}
    void dfs(int x,int fa){
        dfn[x]=++tim;
        bl[dfn[x]]=x,sz[x]=1,up[x]=fa,dep[x]=dep[fa]+1,st[0][dfn[x]]=fa;
        for(int v:e[x])if(v!=fa)dfs(v,x),sz[x]+=sz[v];
    }
    void init(){
        for(int j=1;(1<<j)<=n;j++)for(int i=1;i+(1<<j)-1<=n;i++)st[j][i]=get(st[j-1][i],st[j-1][i+(1<<j-1)]);
    }
    int lca(int x,int y){
        if(x==y)return x;
        int l=dfn[x],r=dfn[y];
        if(l>r)swap(l,r);
        int p=__lg(r-l++);
        return get(st[p][l],st[p][r-(1<<p)+1]);
    }
    int dis(int x,int y){if(!x||!y)return -1;return dep[x]+dep[y]-2*dep[lca(x,y)];}
    bool on(int u,int v,int x){return dis(u,x)+dis(x,v)==dis(u,v);}
    struct Path{
        int u,v;
        bool operator<(const Path &a)const{return dis(u,v)<dis(a.u,a.v);}
    }p[N];
    vector<int>vec[N];
    struct Segment_tree{
        #define ls tree[i].lson
        #define rs tree[i].rson
        struct tree{
            int lson,rson;
            int L,R,u;
        }tree[N*100];
        int tim;
        void pushup(int i){
            tree[i].L=min(tree[ls].L,tree[rs].L),tree[i].R=max(tree[ls].R,tree[rs].R);
            tree[i].u=0;
            tree[i].u=gd(tree[ls].u,tree[rs].u);
            if(tree[ls].R&&tree[rs].L!=n+1)tree[i].u=gd(tree[i].u,lca(bl[tree[ls].R],bl[tree[rs].L]));//拼接一下
        }
        void add(int &i,int l,int r,int pos){
            if(!i)i=++tim,tree[i]={0,0,n+1,0,0};
            if(l==r){
                if(tree[i].R)tree[i].u=bl[l];
                else tree[i].L=tree[i].R=l;
                return;
            }
            int mid=l+r>>1;
            if(mid>=pos)add(ls,l,mid,pos);
            else add(rs,mid+1,r,pos);
            pushup(i);
        }
        int merge(int i,int j,int l,int r){
            if(!i||!j)return i|j;
            if(l==r){
                if((tree[i].R&&tree[j].R)||tree[i].u||tree[j].u)tree[i].L=tree[i].R=l,tree[i].u=bl[l];
                else if(tree[i].R||tree[j].R)tree[i].L=tree[i].R=l,tree[i].u=0;
                return i;
            }
            int mid=l+r>>1;
            ls=merge(ls,tree[j].lson,l,mid),rs=merge(rs,tree[j].rson,mid+1,r);
            return pushup(i),i;
        }
    }T;
    int Root[N];
    vector<int>tmp[N];
    Path dpv(int x){
        Root[x]=0;Path ans={0,0};
        for(int v:g[x])ans=max(ans,dpv(v)),Root[x]=T.merge(Root[x],Root[v],1,n);
        for(int i:tmp[x])T.add(Root[x],1,n,dfn[i]);
        ans=max(ans,{x,T.tree[Root[x]].u});
        return ans;
    }
    Path solve1(){
        Path ans={0,0};
        for(int i=1;i<=n;i++){
            static int k[N<<1];int top=0;
            for(int j:vec[i])k[++top]=p[j].u,k[++top]=p[j].v;
            sort(k+1,k+1+top,[&](int x,int y){return dfn[x]<dfn[y];});top=unique(k+1,k+1+top)-k-1;
            for(int j=1,t=top;j<t;j++)k[++top]=lca(k[j],k[j+1]);
            sort(k+1,k+1+top,[&](int x,int y){return dfn[x]<dfn[y];});top=unique(k+1,k+1+top)-k-1;
            for(int j=2;j<=top;j++)g[lca(k[j-1],k[j])].push_back(k[j]);
            for(int j:vec[i])tmp[p[j].u].push_back(p[j].v),tmp[p[j].v].push_back(p[j].u);
            ans=max(ans,dpv(i));
            for(int j=1;j<=top;j++)g[k[j]].clear(),tmp[k[j]].clear(),Root[k[j]]=0,k[j]=0;
            T.tim=0;
        }
        return ans;
    }
    set<int>s;
    bool in[N];
    Path solve2(int x,int fa){
        Path ans={0,0};
        vector<int>now;
        for(int i:vec[x])now.push_back(p[i].u),now.push_back(p[i].v);
        for(int i:now){
            auto it=s.lower_bound(dfn[i]);
            if(it!=s.end()&&*it>=dfn[x]&&*it<dfn[x]+sz[x])ans=max(ans,{x,lca(bl[*it],i)});
            if(it!=s.begin()){
                auto pr=prev(it);
                if(*pr>=dfn[x]&&*pr<dfn[x]+sz[x])ans=max(ans,{x,lca(bl[*pr],i)});
            }
        }
        vector<int>er;
        for(int i:now)if(!in[i])er.push_back(i),s.insert(dfn[i]),in[i]=1;
        for(int v:e[x])ans=max(ans,solve2(v,x));
        for(int i:er)in[i]=0,s.erase(dfn[i]);
        return ans;
    }
    signed main(){
        n=read(),K=read();
        T.tree[0].L=n+1;
        for(int i=2;i<=n;i++){
            int x=read();e[x].push_back(i);
        }
        for(int i=1;i<=K;i++)p[i].u=read(),p[i].v=read();
        dfs(1,0);init();
        for(int i=1;i<=K;i++)vec[lca(p[i].u,p[i].v)].push_back(i);
        Path res=max(solve1(),solve2(1,0));
        if(dis(res.u,res.v)>=1){
            int id1=0,id2=0;
            for(int i=1;i<=K;i++)if(on(p[i].u,p[i].v,res.u)&&on(p[i].u,p[i].v,res.v)){
                if(id1){id2=i;break;}else id1=i;
            }
            cout<<dis(res.u,res.v)<<'\n'<<id1<<' '<<id2<<'\n';
        }else cout<<0<<'\n'<<1<<' '<<2<<'\n';
        return 0;
    }
}
signed main(){
    Manaka_Ao::main();
    return 0;
}
//60241 87748
```
