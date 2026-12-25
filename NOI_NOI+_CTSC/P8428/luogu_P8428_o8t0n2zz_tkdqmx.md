写个没有怎么动脑子的魔怔题解。

首先和其它题解一样贪心优先处理深度最深的羊，在能到它的最浅节点放置牧羊人。

怎么求能到一只羊的最浅节点呢？

我们可以先通过换根 DP 求出来到每个点的最近的羊的距离 $d$，然后就可以对于 $x$ 树剖往上跳找到最浅的 $y$ 满足 $dep_y+d_y=d_x$，具体地，如果当前链头的父亲满足条件就可以直接跳到链头的父亲，否则因为当前的点一定是满足条件的，我们可以通过在这条重链上二分找到最浅的满足条件的点。

但是如果一只羊之前已经被覆盖到是不需要进行操作的，我们怎么判断一只羊是否已经被覆盖到了呢？

我们可以维护每个点在当前已经设置的牧羊人下最多能在往外扩展多少记为 $mx$，每次设置一个牧羊人只需要更新他到根节点路径上的信息即可，因为其它节点的信息一定会涵盖在当中。

查询的时候判断羊到根节点路径上的 $\max\{mx_x+dep_x\}$ 是否大于等于羊的 $dep$ 即可。

考虑用数据结构维护路径 $\max\{mx_x+dep_x\}$，发现在往上传递的时候这个值每传递一下会减去 $2$，所以可以树剖后线段树维护每次区间对公差为 $2$ 的等差数列取 $max$，查询时树剖加区间最值即可。

时间复杂度 $O(n\log^2 n)$，代码量相比贪心加 BFS 略大。

不过作者模拟赛场上真的没想出来那样怎么做，所以只能写这个做法的代码了：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=500005,INF=0x3f3f3f3f;
vector<int> ans,in[N],v[N];
int n,k,smn[N],dmn[N],dep[N],fl[N];
int dfn,pre[N],sz[N],son[N],top[N],dfl[N],dy[N];
struct Segment_tree{
    int mx[N<<1],tag[N<<1],len[N<<1];
    void build(int l=1,int r=n,int p=1){
        if(l==r)  return len[p]=1,void();
        int mid=(l+r)>>1,ls=mid<<1,rs=mid<<1|1;
        build(l,mid,ls),build(mid+1,r,rs),len[p]=len[ls]+len[rs];
    }
    void pushdown(int &p,int &ls,int &rs){
        if(!tag[p])  return;
        work(ls,tag[p]-len[rs]*2),work(rs,tag[p]),tag[p]=0;
    }
    void work(int p,int x){mx[p]=max(mx[p],x),tag[p]=max(tag[p],x);}
    void update(int sl,int sr,int x,int l=1,int r=n,int p=1){
        if(sl<=l&&r<=sr)  return work(p,x);
        int mid=(l+r)>>1,ls=mid<<1,rs=mid<<1|1;pushdown(p,ls,rs);
        if(sr>mid)  update(sl,sr,x,mid+1,r,rs);
        if(sl<=mid)  update(sl,sr,x-max(0,min(r,sr)-mid)*2,l,mid,ls);
        mx[p]=max(mx[ls],mx[rs]);
    }
    int query(int sl,int sr,int l=1,int r=n,int p=1){
        if(sl<=l&&r<=sr)  return mx[p];
        int mid=(l+r)>>1,ls=mid<<1,rs=mid<<1|1;pushdown(p,ls,rs);
        if(sr<=mid)  return query(sl,sr,l,mid,ls);
        if(sl>mid)  return query(sl,sr,mid+1,r,rs);
        return max(query(sl,sr,l,mid,ls),query(sl,sr,mid+1,r,rs));
    }
}SGT;
void dfs1(int x){
    smn[x]=dmn[x]=(fl[x]?0:INF),dep[x]=dep[pre[x]]+1,sz[x]=1;
    if(fl[x])  in[dep[x]].push_back(x);
    for(auto y:v[x]){
        if(y==pre[x])  continue;
        pre[y]=x,dfs1(y),sz[x]+=sz[y];
        int tmp=smn[y]+1;
        if(sz[y]>sz[son[x]])  son[x]=y;
        if(tmp<smn[x])  dmn[x]=smn[x],smn[x]=tmp;
        else  dmn[x]=min(dmn[x],tmp);
    }
}
void dfs2(int x,int sum){
    dfl[x]=++dfn,dy[dfn]=x;
    if(sum<smn[x])  dmn[x]=smn[x],smn[x]=sum;
    else  dmn[x]=min(dmn[x],sum);
    if(son[x]){
        top[son[x]]=top[x];
        dfs2(son[x],(smn[son[x]]+1==smn[x]?dmn[x]:smn[x])+1);
    }
    for(auto y:v[x]){
        if(y==pre[x]||y==son[x])  continue;
        dfs2(top[y]=y,(smn[y]+1==smn[x]?dmn[x]:smn[x])+1);
    }
}
int query(int x,int res=0){
    while(x)  res=max(res,SGT.query(dfl[top[x]],dfl[x])),x=pre[top[x]];
    return res;
}
bool check(int ck,int x){return dep[ck]+smn[ck]==dep[x];}
int find(int x){
    for(int now=x;1;now=pre[now]){
        if(!check(top[now],x)){
            int l=dfl[top[now]],r=dfl[now];
            while(l<r){
                int mid=(l+r)>>1;
                check(dy[mid],x)?r=mid:l=mid+1;
            }
            return dy[l]; 
        }
        if((now=top[now])==1||!check(pre[now],x))  return now;
    }
}
void update(int x){
    ans.push_back(x);
    for(int sum=smn[x];x;x=pre[top[x]]){
        SGT.update(dfl[top[x]],dfl[x],dep[x]+sum);
        sum-=(dfl[x]-dfl[top[x]]+1);
    }
}
int main(){
    ios::sync_with_stdio(false),cin.tie(nullptr),cout.tie(nullptr);
    cin>>n>>k;
    for(int i=1,x,y;i<n;i++)  cin>>x>>y,v[x].push_back(y),v[y].push_back(x);
    for(int i=1,x;i<=k;i++)  cin>>x,fl[x]=1;
    dfs1(1),dfs2(top[1]=1,INF),SGT.build();
    for(int i=n;i>=1;i--)  for(auto x:in[i])  if(query(x)<dep[x])  update(find(x));
    cout<<ans.size()<<"\n";
    for(int i=0;i<ans.size();i++)  cout<<ans[i]<<(i+1==ans.size()?"\n":" ");
}
```
