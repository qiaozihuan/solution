从下午一直写到了晚上。

首先不难发现假若连边 $a_i \to i$ 那么原图构成了基环树森林，考虑每个连通块要么是树要么是基环树。

假若是树，考虑设计状态 $dp_{u,i}$ 表示点 $u$ 取 $i$ 且它的子树内的关系被满足的最小花费，有 $dp_{u,i} = \sum_{v} \min(dp_{v,j})(j \geq i) + [i \not= h_u] \times c_u$。

最后的一项可以最后提出来做区间加区间维护，前面的合并与转移过程中维护一个最小的后缀最小值，但是鉴于这题只有单点修改和全局加的特性，我们提供一个全新的思路。

考虑假若没有最后一项，那么我们的 $dp_{u}$ 一定是一个单调的数组，就只用维护区间最小值即可，但是加入最后一项后，区间 $[1,h_u]$ 内的单调性会被打破，考虑这时直接用后缀最小值数组替换原数组，等价于 $[1,h_u]$ 内的 $dp_{u,j}$ 与 $dp_{u,h_u}$ 取最小值，考虑在线段树上维护矩阵或者变换 $x \to \min(x+a,b)$ 即可。

最后考虑基环树，不妨将环上所有点合并产生新的树去做转移，发现只有根处转移式的最后一项变成了多项，考虑维护合并前取到环上不同的点的不同贡献即可。

最后我们就在时空 $O(n \log n)$ 的复杂度内解决了这个问题。

顺带一提，合并带标记的线段树时要是某个点同时没有左右儿子就需要把它的标记合并到另一个点上。

还有，这题卡空间，注意实现。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 2e5+114;
const long long inf = 1e15+114;
const int maxv = 1e9+114;
struct Node{
    int ls,rs;
    long long Min,getMin,tag;
    Node(){
        Min=getMin=inf;
        ls=rs=tag=0;
    }
}tr[maxn*70];
int tot;
void pushup(int cur){
    tr[cur].Min=min(tr[tr[cur].ls].Min,tr[tr[cur].rs].Min);
}
void pushdown(int cur){
    if(tr[cur].ls==0) tr[cur].ls=++tot;
    if(tr[cur].rs==0) tr[cur].rs=++tot;
    tr[tr[cur].ls].Min+=tr[cur].tag;
    tr[tr[cur].ls].tag+=tr[cur].tag;
    tr[tr[cur].ls].getMin+=tr[cur].tag;
    tr[tr[cur].ls].getMin=min(tr[tr[cur].ls].getMin,tr[cur].getMin);
    tr[tr[cur].ls].Min=min(tr[tr[cur].ls].Min,tr[cur].getMin);
    tr[tr[cur].rs].Min+=tr[cur].tag;
    tr[tr[cur].rs].tag+=tr[cur].tag;
    tr[tr[cur].rs].getMin+=tr[cur].tag;
    tr[tr[cur].rs].getMin=min(tr[tr[cur].rs].getMin,tr[cur].getMin);
    tr[tr[cur].rs].Min=min(tr[tr[cur].rs].Min,tr[cur].getMin);
    tr[cur].tag=0;
    tr[cur].getMin=inf;
    return ;
}
int merge(int u,int v,int lt,int rt){
    if(lt==rt){
        tr[u].Min=tr[u].Min+tr[v].Min;
        return u;
    }
    if(tr[u].ls==0&&tr[u].rs==0){
        tr[v].Min+=tr[u].Min;
        tr[v].tag+=tr[u].Min;
        tr[v].getMin+=tr[u].Min;
        tr[v].getMin=min(tr[v].getMin,inf);
        return v;
    }
    if(tr[v].ls==0&&tr[v].rs==0){
        tr[u].Min+=tr[v].Min;
        tr[u].tag+=tr[v].Min;
        tr[u].getMin+=tr[v].Min;
        tr[u].getMin=min(tr[u].getMin,inf);
        return u;
    }
    pushdown(u);
    pushdown(v);
    int mid=(lt+rt)>>1;
    tr[u].ls=merge(tr[u].ls,tr[v].ls,lt,mid);
    tr[u].rs=merge(tr[u].rs,tr[v].rs,mid+1,rt);
    pushup(u);
    return u;
}
void getMin(int cur,int lt,int rt,int l,int r,long long c){
    if(rt<l||r<lt) return ;
    if(l<=lt&&rt<=r){
        tr[cur].Min=min(tr[cur].Min,c);
        tr[cur].getMin=min(tr[cur].getMin,c);
        return ;
    }
    int mid=(lt+rt)>>1;
    pushdown(cur);
    getMin(tr[cur].ls,lt,mid,l,r,c);
    getMin(tr[cur].rs,mid+1,rt,l,r,c);
    pushup(cur);
}
void add(int cur,int lt,int rt,int l,int r,long long c){
    if(rt<l||r<lt) return ;
    if(l<=lt&&rt<=r){
        tr[cur].Min+=c;
        tr[cur].tag+=c;
        tr[cur].getMin+=c;
        return ;
    }
    pushdown(cur);
    int mid=(lt+rt)>>1;
    add(tr[cur].ls,lt,mid,l,r,c);
    add(tr[cur].rs,mid+1,rt,l,r,c);
    pushup(cur);
}
long long ask(int cur,int lt,int rt,int l,int r){
    if(rt<l||r<lt) return inf;
    if(l<=lt&&rt<=r) return tr[cur].Min;
    pushdown(cur);
    int mid=(lt+rt)>>1;
    return min(ask(tr[cur].ls,lt,mid,l,r),ask(tr[cur].rs,mid+1,rt,l,r));
}
vector<int> E[maxn];
long long C[maxn];
int root[maxn];
int H[maxn],n;
vector<int> edge[maxn],Fedge[maxn];
vector< pair<int,long long> > other[maxn];
long long sum[maxn];
void DP(int u,int fa){
    root[u]=++tot;
    getMin(root[u],1,maxv,1,maxv,0);
    for(int v:E[u]){
        DP(v,u);
        long long val=ask(root[v],1,maxv,H[v],H[v]);
        getMin(root[v],1,maxv,1,H[v],val);
        root[u]=merge(root[u],root[v],1,maxv);
    }
    add(root[u],1,maxv,1,maxv,C[u]+sum[u]);
    add(root[u],1,maxv,H[u],H[u],-C[u]);
    for(pair<int,int> v:other[u]) add(root[u],1,maxv,v.first,v.first,-v.second);
}
vector<int> rt;
int In[maxn],Out[maxn];
int vis[maxn];
int fa[maxn];
int found(int u){
    return fa[u]=(fa[u]==u?u:found(fa[u]));
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        int fa;
        cin>>fa>>H[i]>>C[i];
        if(i==fa) continue;
        edge[fa].push_back(i);
        Fedge[i].push_back(fa);
        In[i]++;
        Out[fa]++;
    }
    queue<int> q;
    for(int i=1;i<=n;i++){
        if(Out[i]==0){
            q.push(i);
        }
    }
    while(q.size()>0){
        int u=q.front();
        q.pop();
        vis[u]=1;
        for(int v:Fedge[u]){
            Out[v]--;
            if(Out[v]==0) q.push(v);
        }
    }
    for(int i=1;i<=n;i++){
        if(vis[i]==0||In[i]==0) rt.push_back(i);
    }

    for(int x:rt) fa[x]=x;
    for(int u:rt){
        for(int v:edge[u]){
            if(vis[u]==0&&vis[v]==0){
                if(found(u)!=found(v)){
                    fa[found(v)]=found(u);
                }
            }
        }
    }
    for(int x:rt){
        if(found(x)!=x){
            other[found(x)].push_back(make_pair(H[x],C[x]));
            sum[found(x)]+=C[x];
        }
    }
    for(int u=1;u<=n;u++){
        for(int v:edge[u]){
            if(vis[u]==0&&vis[v]==1) E[found(u)].push_back(v);
            else if(vis[u]==1||vis[v]==1) E[u].push_back(v);
        }
    }
    for(int x:rt) if(found(x)==x) DP(x,0);
    long long ans=0;
    for(int x:rt){
        if(found(x)==x) ans+=tr[root[x]].Min;
    }
    cout<<ans<<'\n';
    return 0;
}
```
