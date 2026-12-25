考虑从联通块角度计算贡献，对于联通块 $f(l,r)$ 我们考察其对询问的贡献到底是怎么一回事。

首先如果 $f(l,r)=f(l',r'),[l',r'] \subseteq [l,r]$ 那么 $f(l,r)$ 是不会对询问有贡献的，考虑什么样的 $f(l,r)$ 会导致这个事情，你发现如果 $f(l,r)$ 的叶子不包含 $l$ 或者是 $r$，那么就可以将区间缩小而保持联通块形态不变，所以有贡献的一个条件是叶子必须包含 $l$ 和 $r$。

你发现对于满足这个限制的 $f(l,r)$ 而言，其必定只会与 $[l,r] \subseteq [l',r']$ 的 $f(l',r')$ 相同，因为但凡 $[l',r']$ 不包含 $l$ 或者 $r$ 我们都可以通过剥叶子将联通块缩小。

因此找出所有满足此条件的 $l,r$ 对，询问就是问 $L_i \leq l \leq r \leq R_i$ 的 $l,r$ 对数目，这个可以简单历史和线段树加扫描线。

所以只有一个问题，如何找出所有满足要求的二元对，你发现其数量可能会很多，所以考虑在扫描线的过程中增量维护。

距离而言对于每个 $r$ 维护 $S(r)$ 表示满足条件的 $l$ 数量，为了增量维护我们将与 $r$ 有关的限制 “$r$ 必须是叶子” 先去除，也就是只要求 $l$ 必须是叶子，不难发现有 $S(r)=S(r-1) \backslash (S(r-1) \cap \text{path}(r,r-1)) \cup \{r\}$，显然一个点只会被加入一次，考虑暴力找出所有 $r$ 到 $r-1$ 路径上的点删除即可。

考虑重剖，对于每条重链开个 set 维护存在的点，显然一条路径上至多一条重链与路径交是区间，其余均为前缀。对于是前缀的先 $O(1)$ 判断是否存在可以被删去的元素（也就是 set 最小值）再暴力删除元素即可，对于是区间的用 set 不断找出后继删掉即可，时间复杂度 $O(n \log n)$。

最后的问题是 $r$ 也要是叶子的限制，找到删去 $r$ 后分裂出的联通块中不包含 $r-1$ 的联通块中编号小于 $r$ 的编号最大点 $lim$，$[lim+1,r] \cap S(r)$ 中的点就是所有合法的 $l$。也就是只用给 $[lim+1,r]$ 中的点进行历史和操作。用 dfn 序刻画联通块限制并再开一棵线段树维护编号最大点即可。

总复杂度 $O((n+q) \log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 5e5+114;
int sz[maxn],son[maxn],top[maxn];
vector<int> E[maxn];
int n,q;
int dfn[maxn];
int R[maxn];
int dfncnt;
int node[maxn];
set<int> S[maxn];
int fa[maxn],dep[maxn];
void dfs1(int u){
    dep[u]=dep[fa[u]]+1;
    sz[u]=1;
    for(int v:E[u]){
        if(v!=fa[u]){
            fa[v]=u;
            dfs1(v);
            sz[u]+=sz[v];
            if(sz[v]>sz[son[u]]) son[u]=v;
        }
    }
}
void dfs2(int u,int tp){
    dfn[u]=++dfncnt;
    node[dfncnt]=u;
    top[u]=tp;
    if(son[u]!=0){
        dfs2(son[u],tp);
        for(int v:E[u]){
            if(v!=son[u]&&v!=fa[u]) dfs2(v,v);
        }
    }
    R[u]=dfncnt;
}
int tr[maxn<<2],sum[maxn<<2],tag[maxn<<2];//历史和 当前和 子树历史和+=tag倍当前和
void pushup(int cur){
    tr[cur]=tr[cur<<1]+tr[cur<<1|1];
    sum[cur]=sum[cur<<1]+sum[cur<<1|1];
}
void pushdown(int cur){
    if(tag[cur]!=0){
        tag[cur<<1]+=tag[cur];
        tr[cur<<1]+=tag[cur]*sum[cur<<1];
        tag[cur<<1|1]+=tag[cur];
        tr[cur<<1|1]+=tag[cur]*sum[cur<<1|1];
        tag[cur]=0;
    }
}
void upd(int cur,int lt,int rt,int pos,int c){
    if(lt==rt){
        sum[cur]=c;
        return ;
    }
    int mid=(lt+rt)>>1;
    pushdown(cur);
    if(pos<=mid) upd(cur<<1,lt,mid,pos,c);
    else upd(cur<<1|1,mid+1,rt,pos,c);
    pushup(cur);
}
void add(int cur,int lt,int rt,int l,int r){
    if(rt<l||r<lt) return ;
    if(l<=lt&&rt<=r){
        tag[cur]++;
        tr[cur]+=sum[cur];
        return ;
    }
    int mid=(lt+rt)>>1;
    pushdown(cur);
    add(cur<<1,lt,mid,l,r);
    add(cur<<1|1,mid+1,rt,l,r);
    pushup(cur);
}
int ask(int cur,int lt,int rt,int l,int r){
    if(rt<l||r<lt) return 0;
    if(l<=lt&&rt<=r) return tr[cur];
    int mid=(lt+rt)>>1;
    pushdown(cur);
    return ask(cur<<1,lt,mid,l,r)+ask(cur<<1|1,mid+1,rt,l,r);   
}
void del(int u,int v){
    while(top[u]!=top[v]){
        if(dep[top[u]]<dep[top[v]]) swap(u,v);
        if(S[top[u]].size()>0&&(*S[top[u]].begin())<=dfn[u]){
            while(S[top[u]].size()>0&&(*S[top[u]].begin())<=dfn[u]){
                int x=(*S[top[u]].begin());
                upd(1,1,n,node[x],0);
                S[top[u]].erase(x);
            }
        }
        u=fa[top[u]];
    }
    if(dep[u]<dep[v]) swap(u,v);
    while(S[top[u]].lower_bound(dfn[v])!=S[top[u]].end()){
        int x=(*S[top[u]].lower_bound(dfn[v]));
        if(x>dfn[u]) break;
        upd(1,1,n,node[x],0);
        S[top[u]].erase(x);
    }
}
int ans[maxn];
vector< pair<int,int> > Ask[maxn];
int mx[maxn<<2];
void ins(int cur,int lt,int rt,int pos){
    mx[cur]=max(mx[cur],node[pos]);
    if(lt==rt) return ;
    int mid=(lt+rt)>>1;
    if(pos<=mid) ins(cur<<1,lt,mid,pos);
    else ins(cur<<1|1,mid+1,rt,pos);
}
int query(int cur,int lt,int rt,int l,int r){
    if(rt<l||r<lt||l>r) return 0;
    if(l<=lt&&rt<=r) return mx[cur];
    int mid=(lt+rt)>>1;
    return max(query(cur<<1,lt,mid,l,r),query(cur<<1|1,mid+1,rt,l,r));
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<n;i++){
        int x,y;
        cin>>x>>y;
        E[x].push_back(y);
        E[y].push_back(x);
    }
    for(int i=1;i<=q;i++){
        int l,r;
        cin>>l>>r;
        Ask[r].push_back({l,i});
    }
    dfs1(1);
    dfs2(1,1);
    for(int i=1;i<=n;i++){
        if(i>1) del(i-1,i),S[top[i-1]].insert(dfn[i-1]),upd(1,1,n,i-1,1);
        S[top[i]].insert(dfn[i]),upd(1,1,n,i,1);
        vector<int> vec;
        for(int v:E[i]){
            if(v!=fa[i]) vec.push_back(query(1,1,n,dfn[v],R[v]));
        }
        vec.push_back(max(query(1,1,n,1,dfn[i]-1),query(1,1,n,R[i]+1,n)));
        int lim=0;
        if(i!=1){
            for(int x:vec){
                if(x!=i-1) lim=max(lim,x);
            }
        }
        //lim 到 i 增加历史和
        add(1,1,n,lim+1,i);
        ins(1,1,n,dfn[i]);
        for(pair<int,int> now:Ask[i]) ans[now.second]=ask(1,1,n,now.first,i);
    }
    for(int i=1;i<=q;i++) cout<<ans[i]<<"\n";
    return 0;
}
```
