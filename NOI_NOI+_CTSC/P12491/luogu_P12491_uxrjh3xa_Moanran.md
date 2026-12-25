# P12491 [集训队互测 2024] 串联 题解

## 前置知识

哈夫曼合并

## 思路解析
首先为什么这道题需要使用点分治，因为涉及到静态路径，从包含根和不包含根节点两种路径，使用点分治递归处理，现在的问题就变成了，我已经得到了若干儿子的答案，怎么合并，怎么回答题目答案。

对于最小值的限制我们并不好处理，一个比较常见的技巧是按照从小到大或者从大到小的顺序去完成，使得要么最小值是你固定过的位置，要么是正在枚举的位置，那么路径中的答案就转变成 $$\min{a_1,a_2} \times (b_1 +b_2) \ge V$$， 并求出最小的 $$b_1 + b_2$$ 满足条件。

此处我们按照 $$a$$ 降序排序，使得我们要找到最小满足条件的另一个 $$b$$， 更具体的，我们现在已经枚举到 $$a$$ 的较小值，那么我们就是要找到第一个大于等于 $$\lceil \frac{V}{a} \rceil - b_1$$ 的值，我们维护一个当前被合并儿子的离散化 $$b$$ 数组，对于查询操作就相当于进行线段树上二分，那么现在只需要每次选择两个儿子合并就行了。

此时我们如果直接去做的话复杂度不一定对，考虑一个菊花，每次都需要完整遍历所有已经合并过的儿子，复杂度会变成 $$n^2$$ 的，我们按照一个贪心的顺序选择，使用优先队列每次选择两个最小的儿子合并，合并过程对应一个二叉树，总代价就是叶子深度与权值乘积的和。

最后分析下复杂度，每个节点最多被遍历 $$\log$$ 次，每次选择两个儿子合并，因为需要维护线段树，会有一个合并的 $$\log$$ 总复杂度依旧是 $$O(n  \log^2 n)$$ 的。

**需要注意在菊花图上的一些常数影响**

## 参考代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
typedef long long ll;
typedef pair<int,ll> pl;
typedef pair<int,int> pi;
int n,a[N],siz[N],vis[N],minn,rt,tot,len;
ll b[N],V,ans=1e18,lsh[N];
vector<int> G[N];
vector<pl> blk[N];
pl tmp[N];
ll read(){
    ll x=0;
    char ch=getchar();
    while(!isdigit(ch)) ch=getchar();
    while(isdigit(ch)) x=x*10+ch-'0',ch=getchar();
    return x;
}
struct node{
    int l,r,v;
}t[2][N<<2];
inline void build(int g,int p,int l,int r){
    t[g][p].l=l,t[g][p].r=r,t[g][p].v=0;
    if(l==r) return;
    int mid=l+r>>1;
    build(g,p<<1,l,mid),build(g,p<<1|1,mid+1,r);
    return;
}
inline void modify(int g,int p,int x,int d){
    if(t[g][p].l==t[g][p].r){
        t[g][p].v+=d;
        return;
    }
    int mid=t[g][p].l+t[g][p].r>>1;
    if(x<=mid) modify(g,p<<1,x,d);
    else modify(g,p<<1|1,x,d);
    t[g][p].v=max(t[g][p<<1].v,t[g][p<<1|1].v);
    return;
}
inline int query(int g,int p,int x){
    if(t[g][p].r<x||t[g][p].v==0) return -1;
    if(t[g][p].l==t[g][p].r) return t[g][p].l;
    int res=query(g,p<<1,x);
    if(res!=-1) return res;
    return query(g,p<<1|1,x);
}
inline void DFS1(int u,int fa){
    siz[u]=1;
    for(auto v:G[u]){
        if(v==fa||vis[v])continue;
        DFS1(v,u);
        siz[u]+=siz[v];
    }
    return;
}
inline void DFS2(int u,int fa,int st){
    int cur=siz[st]-siz[u];
    for(auto v:G[u]){
        if(v==fa||vis[v])continue;
        cur=max(cur,siz[v]);
        DFS2(v,u,st);
    }
    if(cur<minn) minn=cur,rt=u;
    return;
}
inline void DFS3(int u,int fa,int cmi,ll curw){
    tmp[++tot]={cmi,curw};
    for(auto v:G[u]){
        if(v==fa||vis[v])continue;
        DFS3(v,u,min(cmi,a[v]),curw+b[v]);
    }
    return;
}
inline int get_id(ll x){
    return lower_bound(lsh+1,lsh+len+1,x)-lsh;
}
vector<pl> merge(int i,int j,int r){
    vector<pl> mg;
    vector<int> c[2];
    int x=0,y=0,g;
    pl cur;
    while(x<blk[i].size()||y<blk[j].size()){
        if(y>=blk[j].size()) g=0;
        else if(x>=blk[i].size()) g=1;
        else g=(blk[i][x].first>=blk[j][y].first) ? 0:1;
        if(g==0) cur=blk[i][x],x++;
        else cur=blk[j][y],y++;
        ll need=(V+cur.first-1)/cur.first-b[r]-cur.second;
        int pos=get_id(need);
        if(pos<=len){
            int res=query(1-g,1,pos);
            if(res!=-1) ans=min(ans,b[r]+cur.second+lsh[res]);
        }
        int id=get_id(cur.second);
        modify(g,1,id,1);
        c[g].push_back(id);
        mg.push_back(cur);
    }
    for(auto z:c[0]) modify(0,1,z,-1);
    for(auto z:c[1]) modify(1,1,z,-1);
    return mg;
}
void calc(int r){
    if(1ll*a[r]*b[r]>=V) ans=min(ans,b[r]);
    int k=0;
    blk[k].clear();
    blk[k].push_back({a[r],0});
    k++;
    for(auto v:G[r]){
        if(vis[v]) continue;
        tot=0;
        DFS3(v,r,min(a[r],a[v]),b[v]);
        sort(tmp+1,tmp+tot+1,[](const pl&x,const pl&y){return x.first>y.first;});
        blk[k].clear();
        for(int i=1;i<=tot;i++) blk[k].push_back(tmp[i]);
        k++;
    }
    len=0;
    for(int i=0;i<k;i++){
        for(auto e:blk[i]) lsh[++len]=e.second;
    }
    sort(lsh+1,lsh+len+1);
    len=unique(lsh+1,lsh+len+1)-lsh-1;
    build(0,1,1,len);
    build(1,1,1,len);
    priority_queue<pi,vector<pi>,greater<pi>>Q;
    for(int i=0;i<k;i++) Q.push({blk[i].size(),i});
    while(Q.size()>=2){
        int i=Q.top().second;
        Q.pop();
        int j=Q.top().second;
        Q.pop();
        if(blk[i].size()<blk[j].size()) swap(i,j);
        blk[i]=merge(i,j,r);
        blk[j].clear();
        Q.push({blk[i].size(),i});
    }
    return;
}
void solve(int u){
    DFS1(u,0);
    minn=1e9,rt=u;
    DFS2(u,0,u);
    int r=rt;
    vis[r]=1;
    calc(r);
    for(auto v:G[r]){
        if(!vis[v]) solve(v);
    }
    return;
}
int main(){
    n=read(),V=read();
    for(int i=1;i<=n;i++) a[i]=read(),b[i]=read();
    for(int i=1;i<n;i++){
        int u,v;
        u=read(),v=read();
        G[u].push_back(v),G[v].push_back(u);
    }
    solve(1);
    if(ans==1e18) ans=-1;
    cout<<ans<<'\n';
    return 0;
}
```
