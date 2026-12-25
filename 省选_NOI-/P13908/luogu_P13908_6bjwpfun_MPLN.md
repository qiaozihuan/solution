赛时并查集忘了写路径压缩没查出来，~~以为是出题人卡常~~，痛失 100pts。

这题不需要过于复杂的数据结构，这里提供一种并查集+线段树做法。

首先看题意就知道我们肯定是要删掉所有边，并且需要求出来删除序列的。

## 删边序列

怎么删最优？这里直接摆结论：每次删边权最大的，相同边权删编号小的。

证明较为简单，对于某两条边权不一样的边，你可以推一下两种顺序分别的贡献，作差后大部分项约掉，即可找到规律。

那疲劳值怎么办？发现越往后面越容易疲劳，就更是要优先处理权值大的了，然后字典序用于处理同边权即可。

排序之后得到的边的顺序就是删除序列。

## 维护点权

到这里各种数据结构就出现了。

题目虽然要求在线，但是删边序列在我们手里，可以正难则反。

把删边变成加边即可并查集维护每次删边时两边连通块的大小。

但是光这样不够，还需要实时维护每个点的点权。

如果我们能构造一个 $1$ 到 $n$ 的排列，保证删边过程中**任何一个时刻出现的任意一个连通块**的点都在排列上是连续段，就可以线段树对两个当前连通块的连续段分别加 $|V_Lc_{e_i}|$ 和 $|V_Rc_{e_i}|$ 了，然后再按照要求单点修改，最后查询就是所有点权的和。

因为并查集只能合并的特性，这个构造是完全可能的，只需要用单向链表维护每个集合的首尾，合并的时候连接即可。

注：这个树状数组也可以做。

到这里就做完了，时间复杂度 $O(n\operatorname{log}n)$，瓶颈在于排序。

代码也不算难写吧，基本就是线段树模版。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n;
int fa[100010],dsusz[100010],fr[100010],bk[100010];
int sz[2][100010],frr[2][100010],bkk[2][100010];
int l[100010],p[100010];
struct edge{
    int u,v,w,id;
    bool operator<(const edge &x)const{
        if(x.w!=w) return w>x.w;
        return id<x.id;
    }
}m[100010];
struct segt{
    int l,r,val,laz;
}t[400010];
int find(int x){return fa[x]=fa[x]==x?x:find(fa[x]);}
void pushdown(int p){
    t[p<<1].val+=t[p].laz*(t[p<<1].r-t[p<<1].l+1);
    t[p<<1|1].val+=t[p].laz*(t[p<<1|1].r-t[p<<1|1].l+1);
    t[p<<1].laz+=t[p].laz;
    t[p<<1|1].laz+=t[p].laz;
    t[p].laz=0;
}
void pushup(int p){
    t[p].val=t[p<<1].val+t[p<<1|1].val;
}
void build(int p,int l,int r){
    t[p].l=l;t[p].r=r;
    if(l==r){
        t[p].val=0;
        return;
    }
    int m=(l+r)>>1;
    build(p<<1,l,m);
    build(p<<1|1,m+1,r);
    pushup(p);
}
void add(int p,int l,int r,int k){
    if(l<=t[p].l&&t[p].r<=r){
        t[p].val+=k*(t[p].r-t[p].l+1);
        t[p].laz+=k;
        return;
    }
    pushdown(p);
    int m=(t[p].l+t[p].r)>>1;
    if(l<=m) add(p<<1,l,r,k);
    if(r>m) add(p<<1|1,l,r,k);
    pushup(p);
}
int query(int p,int l,int r){
    if(l<=t[p].l&&t[p].r<=r) return t[p].val;
    pushdown(p);
    int m=(t[p].l+t[p].r)>>1,ans=0;
    if(l<=m) ans+=query(p<<1,l,r);
    if(r>m) ans+=query(p<<1|1,l,r);
    return ans;
}
signed main(){
    cin>>n;
    for(int i=1,x,y,z;i<n;i++){
        scanf("%lld%lld%lld",&x,&y,&z);
        m[i]={x,y,z,i};
    }
    sort(m+1,m+n);
    for(int i=1;i<=n;i++){
        fa[i]=fr[i]=bk[i]=i;
        dsusz[i]=1;
    }
    for(int i=n-1;i>=1;i--){
        int fx=find(m[i].u),fy=find(m[i].v);
        //getval
        sz[0][i]=dsusz[fx],sz[1][i]=dsusz[fy];
        frr[0][i]=fr[fx],frr[1][i]=fr[fy];
        bkk[0][i]=bk[fx],bkk[1][i]=bk[fy];
        //unite
        fa[fx]=fy;
        dsusz[fy]+=dsusz[fx];
        l[bk[fx]]=fr[fy];
        fr[fy]=fr[fx];
    }
    int rt=fr[find(1)];
    for(int i=1;i<=n;i++){
        p[rt]=i;
        rt=l[rt];
    }
    int lst=0,fans=0;
    build(1,1,n);
    for(int i=1,x,w;i<n;i++){
        scanf("%lld%lld",&x,&w);
        x^=lst,w^=lst;
        int sz1=sz[0][i],sz2=sz[1][i];
        add(1,p[frr[0][i]],p[bkk[0][i]],sz2*m[i].w);
        add(1,p[frr[1][i]],p[bkk[1][i]],sz1*m[i].w);
        add(1,p[x],p[x],w-query(1,p[x],p[x]));
        fans^=t[1].val;
        lst=t[1].val;
    }
    cout<<fans;
    return 0;
}
```
