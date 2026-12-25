**前言：**

本题可以认为是插入标记回收算法做函数复合历史和的一个典例。

不熟悉插入标记回收算法的可以学习：

- [P11622 [Ynoi Easy Round 2025] TEST_176](https://www.luogu.com.cn/problem/P11622)

---

维护出 $c_i$ 表示 $a_{i-1}\le a_i 2^k$ 的最小 $k$，可以为负。

那么，从前往后可以推出来 $S_i=\max(0,S_{i-1}+c_i)$。

我们需要维护这个，最后答案就是 $\sum S_i$。

考虑能否插入标记回收算法，用平衡树维护值域。

操作是 $x=\max(x+c,0)$，需要维护的是历史和。

对于 $x\ge -c$ 的，我们就是直接平移。

对于 $x<-c$ 的，我们需要把它拍平，然后全放到 $0$ 的位置。

对于平移的部分，我们直接平移完之后，打矩阵标记，累加历史和。

对于拍平的部分，由于是结果 $0$，我们此时也不需要累加历史和，直接做就好了。（不过这里如果要累加也没有什么问题）

最后再把两部分合并起来。（这里应该是无交并，大部分插入标记回收算法的题都是有交的）

但是有一个问题，tag 最终累加到标记上才是合理的，不然历史和求的不正确，不过这里我们显然不能用 pushdown 来完成。

我们直接考虑在节点被合并的时候，用 tag 把差值直接贡献过去，然后清零。

也就是如果 $x$ 要合并 $y$ 节点，记此时它们累计的历史和分别为 $h_x,h_y$ ，我们考虑使用带权并查集把 $h_y-h_x$ 放到并查集的边上，实现一个转移的过程。

拍平的时候我们新建一个权值为 $0$ 的节点，然后把其它节点都在并查集指向它，边权就是历史和。

复杂度 $O(n\log n)$。

回收答案的时候，我们把路径上的 tag 都放下来，把并查集路径上的权值算入答案，把节点上的权值也算入。

---

笔者纯口胡，代码见 Deepseek 生成。（~~我的码风~~）

::::info[Deepseek 代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define pli pair<ll,int>
#define LG(x) (31^__builtin_clz(x))
#define x first
#define y second
namespace Fastio{
    #define SIZIO (1<<22)
    #define gc() (rp1==rp2&&(rp2=(rp1=buf)+fread(buf,1,SIZIO,stdin))==rp1?EOF:*rp1++)
    char buf[SIZIO+1],*rp1,*rp2;
    inline ll read(){
        ll d=0,f=0;char ch=gc();
        while(!isdigit(ch)) f|=(ch=='-'),ch=gc();
        while(isdigit(ch)) d=(d<<1)+(d<<3)+ch-'0',ch=gc();
        return f?-d:d;
    }
};using namespace Fastio;
const int N=250005;
int n,q,fa[N];
ll a[N],d[N],ans[N];
int find(int u){
    if(fa[u]==u) return u;
    int v=fa[u];
    fa[u]=find(v),d[u]+=d[v];
    return fa[u];
}
namespace FHQ_Treap{
    mt19937 rnd(time(0));
    int rt;
    struct Node{int ls,rs,fa,pri;ll val,h,tA,tB,tC;}t[N];
    #define ls(u) t[u].ls
    #define rs(u) t[u].rs
    #define fa(u) t[u].fa
    inline int New(int u,ll val){t[u]={0,0,0,(int)(rnd()>>1),val,0,0,0,0};return u;}
    inline void apply_trans(int u,ll A,ll B,ll C){
        if(!u) return;
        ll v=t[u].val;
        t[u].val+=A,t[u].h+=B*v+C;
        ll a=t[u].tA,b=t[u].tB,c=t[u].tC;
        t[u].tA=a+A,t[u].tB=b+B,t[u].tC=c+B*a+C;
    }
    inline void pushdown(int u){
        if(!u) return;
        if(t[u].tA||t[u].tB||t[u].tC){
            apply_trans(ls(u),t[u].tA,t[u].tB,t[u].tC);
            apply_trans(rs(u),t[u].tA,t[u].tB,t[u].tC);
            t[u].tA=t[u].tB=t[u].tC=0;
        }
    }
    inline void pushup(int u){if(ls(u)) fa(ls(u))=u;if(rs(u)) fa(rs(u))=u;}
    void split(int p,ll key,int &lp,int &rp){
        if(!p) {lp=rp=0;return;}
        pushdown(p);
        if(t[p].val<=key) lp=p,split(rs(p),key,rs(p),rp);
        else rp=p,split(ls(p),key,lp,ls(p));pushup(p);
    }
    int merge(int u,int v){
        if(!u||!v) return u|v;
        pushdown(u),pushdown(v);
        if(t[u].pri>t[v].pri) return rs(u)=merge(rs(u),v),pushup(u),u;
        return ls(v)=merge(u,ls(v)),pushup(v),v;
    }
    ll get_h(int u){
        static int stk[N];
        int tp=0,v=u;
        while(v) stk[++tp]=v,v=fa(v);
        while(tp) pushdown(stk[tp--]);
        return t[u].h;
    }
    vector <int> vec;
    void dfs(int u){
        if(!u) return;
        pushdown(u);
        dfs(ls(u)),vec.push_back(u),dfs(rs(u));
    }
};using namespace FHQ_Treap;
vector <pair<int,int>> qry[N];
signed main(){
    n=read(),q=read();
    for(int i=1;i<=n;i++) a[i]=read();
    for(int i=1,l,r;i<=q;i++) l=read(),r=read(),qry[r].push_back({l,i});
    rt=New(1,0),fa[1]=1,d[1]=0;
    for(auto v:qry[1]){
        int u=find(v.x);
        ans[v.y]=get_h(u)+d[v.x];
    }
    for(int i=2;i<=n;i++){
        ll c;int k=0;
        if(a[i-1]<=a[i]){
            while(a[i-1]*(1LL<<(k+1))<=a[i]) ++k;
            c=-k;
        }
        else{
            while(a[i-1]>a[i]*(1LL<<k)) ++k;
            c=k;
        }
        if(c>=0) apply_trans(rt,c,1,c);
        else{
            ll v=-c;int L,R;
            split(rt,v-1,L,R);
            if(L) fa(L)=0;
            if(R) fa(R)=0;
            apply_trans(R,c,1,c),vec.clear(),dfs(L);
            int p=0;
            if(!vec.empty()){
                p=vec[0];
                for(int u:vec) if(u!=p) fa[u]=p,d[u]=t[u].h-t[p].h;
                ls(p)=rs(p)=0,fa(p)=0,t[p].val=0;
            }
            int R0,R1;
            split(R,0,R0,R1);
            if(R0) fa(R0)=0;
            if(R1) fa(R1)=0;
            if(R0){
                int u=R0;
                if(p) fa[u]=p,d[u]=t[u].h-t[p].h;
                else p=u,ls(p)=rs(p)=0,fa(p)=0;
            }
            if(p) ls(p)=rs(p)=0,fa(p)=0,rt=merge(p,R1);else rt=R1;
            if(rt) fa(rt)=0;
        }
        {
            int L,R;
            split(rt,0,L,R);
            if(L) fa(L)=0;
            if(R) fa(R)=0;
            if(L){
                int p=L;
                fa[i]=p,d[i]=-t[p].h,rt=merge(L,R);
                if(rt) fa(rt)=0;
            }
            else{
                New(i,0),fa[i]=i,d[i]=0,rt=merge(i,R);
                if(rt) fa(rt)=0;
            }
        }
        for(auto v:qry[i]){
            int u=find(v.x);
            ans[v.y]=get_h(u)+d[v.x];
        }
    }
    for(int i=1;i<=q;i++) printf("%lld\n",ans[i]);
    return 0;
}
```
::::
