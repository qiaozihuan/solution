## 题目分析

注意到操作几乎全是对链做的，考虑树剖所有操作变为区间操作。发现翻转操作线段树难以实现，直接上平衡树就行。

注意看题目里的那一段小故事（有重要解题信息）——翻转的两个端点具有祖先关系，不需要考虑节点被维护的顺序。所以直接把要翻转的区间分裂出来、拼到一起、翻转、分裂回去、插入原树就可以，这部分比较复杂。

实现细节的话：树剖看自己[【模板】重链剖分/树链剖分](/problem/P3384)的代码就行，平衡树维护序列可以看[【模板】文艺平衡树](/problem/P3391)，下放标记类的东西可以看[【模板】线段树 $1$](/problem/P3372) 和[【模板】线段树 $2$](/problem/P3373)。把这些拼起来其实就可以一遍写对，这里不再细讲如何实现，具体细节也可以对照我的代码调。

时间复杂度 $O(n\log n+q\log^2 n)$。

## 代码实现

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=5e4+1,Inf=0x3f3f3f3f3f3f3f3fll;
mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
uniform_int_distribution<int>rnd(1,Inf);
int n,q,trt,dep[N],siz[N],fa[N],son[N],top[N],id[N],dfn[N],dtot,rt,tot;
vector<int>e[N];
int dfs_info(int u,int fath){
    int maxs=0;
    dep[u]=dep[fa[u]=fath]+1,siz[u]=1;
    for(auto v:e[u]){
        if(v==fath)
            continue;
        siz[u]+=dfs_info(v,u);
        if(siz[v]>maxs)
            maxs=siz[son[u]=v];
    }
    return siz[u];
}
void dfs_chain(int u,int tp){
    top[id[dfn[u]=(++dtot)]=u]=tp;
    if(son[u])
        dfs_chain(son[u],tp);
    for(auto v:e[u]){
        if(v==fa[u]||v==son[u])
            continue;
        dfs_chain(v,v);
    }
    return;
}
struct TreapNode{
    int ls,rs,pri,siz,val,sum,minv,maxv,tagadd,tagrev;
    TreapNode(int val=0):ls(0),rs(0),pri(rnd(rng)),siz(1),val(val),sum(val),minv(val),maxv(val),tagadd(0),tagrev(0){}
}f[N];
void pushup(int cur){
    f[cur].siz=1,f[cur].sum=f[cur].minv=f[cur].maxv=f[cur].val;
    if(f[cur].ls)
        f[cur].siz+=f[f[cur].ls].siz,f[cur].sum+=f[f[cur].ls].sum,
        f[cur].maxv=max(f[cur].maxv,f[f[cur].ls].maxv),
        f[cur].minv=min(f[cur].minv,f[f[cur].ls].minv);
    if(f[cur].rs)
        f[cur].siz+=f[f[cur].rs].siz,f[cur].sum+=f[f[cur].rs].sum,
        f[cur].maxv=max(f[cur].maxv,f[f[cur].rs].maxv),
        f[cur].minv=min(f[cur].minv,f[f[cur].rs].minv);
    return;
}
void addp(int cur,int val){
    f[cur].val+=val,f[cur].sum+=(f[cur].siz)*val,f[cur].minv+=val,f[cur].maxv+=val,f[cur].tagadd+=val;
    return;
}
void revp(int cur){
    f[cur].tagrev^=1;
    swap(f[cur].ls,f[cur].rs);
    return;
}
void pushdown(int cur){
    if(f[cur].tagadd){
        if(f[cur].ls)
            addp(f[cur].ls,f[cur].tagadd);
        if(f[cur].rs)
            addp(f[cur].rs,f[cur].tagadd);
        f[cur].tagadd=0;
    }
    if(f[cur].tagrev){
        if(f[cur].ls)
            revp(f[cur].ls);
        if(f[cur].rs)
            revp(f[cur].rs);
        f[cur].tagrev=0;
    }
    return;
}
void split(int cur,int k,int&x,int&y){
    if(!cur){
        x=y=0;
        return;
    }
    pushdown(cur);
    if((f[cur].ls?f[f[cur].ls].siz:0)+1<=k){
        x=cur;
        split(f[cur].rs,k-(f[cur].ls?f[f[cur].ls].siz:0)-1,f[cur].rs,y);
    }
    else{
        y=cur;
        split(f[cur].ls,k,x,f[cur].ls);
    }
    return pushup(cur);
}
int merge(int x,int y){
    if(!x||!y)
        return x|y;
    int ret;
    if(f[x].pri<=f[y].pri){
        pushdown(x);
        f[x].rs=merge(f[x].rs,y);
        pushup(ret=x);
    }
    else{
        pushdown(y);
        f[y].ls=merge(x,f[y].ls);
        pushup(ret=y);
    }
    return ret;
}
void insert(int pos,int val){
    int a,b;
    split(rt,pos-1,a,b);
    f[++tot]=TreapNode(val);
    rt=merge(merge(a,tot),b);
    return;
}
void add(int l,int r,int val){
    int a,b,c;
    split(rt,l-1,a,b),split(b,r-l+1,b,c);
    addp(b,val);
    rt=merge(merge(a,b),c);
    return;
}
int qsum(int l,int r){
    int a,b,c,ret;
    split(rt,l-1,a,b),split(b,r-l+1,b,c);
    ret=f[b].sum;
    rt=merge(merge(a,b),c);
    return ret;
}
int qmin(int l,int r){
    int a,b,c,ret;
    split(rt,l-1,a,b),split(b,r-l+1,b,c);
    ret=f[b].minv;
    rt=merge(merge(a,b),c);
    return ret;
}
int qmax(int l,int r){
    int a,b,c,ret;
    split(rt,l-1,a,b),split(b,r-l+1,b,c);
    ret=f[b].maxv;
    rt=merge(merge(a,b),c);
    return ret;
}
void invert(vector<pair<int,int> >seg_base){
    vector<pair<pair<int,int>,bool> >seg;
    vector<pair<int,bool> >id;
    for(int i=0,lstr=0;i<=seg_base.size();i++){
        if(i==seg_base.size()){
            if(lstr<n)
                seg.push_back({{lstr+1,n},0});
            break;
        }
        if(lstr+1<seg_base[i].first)
            seg.push_back({{lstr+1,seg_base[i].first-1},0});
        seg.push_back({seg_base[i],1});
        lstr=seg_base[i].second;
    }
    for(auto[place,isrev]:seg){
        auto[l,r]=place;
        int tmp;
        split(rt,r-l+1,tmp,rt);
        id.push_back({tmp,isrev});
    }
    int revseg=0,tmp=0;
    for(auto[ptid,isrev]:id)
        if(isrev)
            revseg=merge(revseg,ptid);
    revp(revseg);
    rt=0;
    for(auto&[ptid,isrev]:id){
        if(isrev)
            split(revseg,(seg[tmp].first.second-seg[tmp].first.first+1),ptid,revseg);
        tmp++;
    }
    for(auto[ptid,isrev]:id)
        rt=merge(rt,ptid);
    return;
}
void addchain(int u,int v,int val){
    while(top[u]!=top[v]){
        if(dep[top[u]]<dep[top[v]])
            swap(u,v);
        add(dfn[top[u]],dfn[u],val);
        u=fa[top[u]];
    }
    if(dep[u]>dep[v])
        swap(u,v);
    add(dfn[u],dfn[v],val);
    return;
}
int qsumchain(int u,int v){
    int ret=0;
    while(top[u]!=top[v]){
        if(dep[top[u]]<dep[top[v]])
            swap(u,v);
        ret+=qsum(dfn[top[u]],dfn[u]);
        u=fa[top[u]];
    }
    if(dep[u]>dep[v])
        swap(u,v);
    ret+=qsum(dfn[u],dfn[v]);
    return ret;
}
int qmaxchain(int u,int v){
    int ret=-Inf;
    while(top[u]!=top[v]){
        if(dep[top[u]]<dep[top[v]])
            swap(u,v);
        ret=max(ret,qmax(dfn[top[u]],dfn[u]));
        u=fa[top[u]];
    }
    if(dep[u]>dep[v])
        swap(u,v);
    ret=max(ret,qmax(dfn[u],dfn[v]));
    return ret;
}
int qminchain(int u,int v){
    int ret=Inf;
    while(top[u]!=top[v]){
        if(dep[top[u]]<dep[top[v]])
            swap(u,v);
        ret=min(ret,qmin(dfn[top[u]],dfn[u]));
        u=fa[top[u]];
    }
    if(dep[u]>dep[v])
        swap(u,v);
    ret=min(ret,qmin(dfn[u],dfn[v]));
    return ret;
}
void invertchain(int u,int v){
    vector<pair<int,int> >op0,op1,op;
    while(top[u]!=top[v]){
        if(dep[top[u]]<dep[top[v]]){
            op1.push_back({dfn[top[v]],dfn[v]});
            v=fa[top[v]];
        }
        else{
            op0.push_back({dfn[top[u]],dfn[u]});
            u=fa[top[u]];
        }
    }
    for(auto v:op0)
        op.push_back(v);
    op.push_back({min(dfn[u],dfn[v]),max(dfn[u],dfn[v])});
    for(auto it=op1.rbegin();it!=op1.rend();it++)
        op.push_back(*it);
    return invert(op);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(nullptr),cout.tie(nullptr);
    cin>>n>>q>>trt;
    for(int i=1,u,v;i<n;i++){
        cin>>u>>v;
        e[u].push_back(v),
        e[v].push_back(u);
    }
    dfs_info(trt,0),dfs_chain(trt,trt);
    for(int i=1;i<=n;i++)
        insert(i,0);
    for(int u,v,w;q;--q){
        string op;
        cin>>op>>u>>v;
        if(op=="Increase"){
            cin>>w;
            addchain(u,v,w);
        }
        else if(op=="Sum")
            cout<<qsumchain(u,v)<<'\n';
        else if(op=="Major")
            cout<<qmaxchain(u,v)<<'\n';
        else if(op=="Minor")
            cout<<qminchain(u,v)<<'\n';
        else if(op=="Invert")
            invertchain(u,v);
        else
            cout<<"H17 NOIP RP++\n";
    }
    return 0;
}
```
