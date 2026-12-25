# [KTSC 2025] 军事基地 / safezone

lxl 这都写不出来，真菜（大雾）。

[[KTSC 2025] 军事基地 / safezone](https://www.luogu.com.cn/problem/P11945)。

::::info[简述题意]

给定平面上 $n$ 个矩形。如果两个矩形有交则连一条边。

求所有极大连通分量。

$n\le 5\times 10^5$。

设第 $i$ 个矩形覆盖的范围为 $\{(x,y)\mid x\in[A_i,C_i],y\in[B_i,D_i]\}$。

子任务：

1. 对于任意的 $i$，有 $A_i\le i\le C_i$ 且 $B_i\le 0\le D_i$。
2. 对于任意的 $i$，有 $B_i\le 0\le D_i$。
3. $n\le 5\times 10^3$。
4. 对于任意的 $i$，有 $A_i=C_i$ 或者 $B_i=D_i$。
5. $n\le 10^5$。
6. 无特殊限制。

::::

逐个子任务考虑。

## Subtask 1&2

由于所有的矩形都覆盖横轴，因此矩形可以直接视为 $[A_i,C_i]$ 的线段。排序后和左右判断连边即可。

## Subtask 3

暴力连边，然后使用并查集求极大联通分量。

## Subtask 4

此时矩形变为一堆横线和竖线。不妨考虑扫描线，维护竖线的出现情况，并用横线连边。

由于一个横线可以将一个区间内的所有的竖线全部合并起来。如果我们对每一个横坐标，维护其对应的竖线所在并查集，那么一个横线事实上只需要遍历区间内的每一个点并连边，最后一个区间覆盖。使用 ODT 维护即可做到 $\mathcal{O}(n\log n)$。

但是我们还需要考虑删除问题。如果一个竖线消失了，我们该怎么办呢？这个比较简单，我们用一个线段树维护每一个横坐标有多少个竖线覆盖了他，那么 ODT 遍历合并的时候，先判断一下这里有没有竖线，有的话再合并。容易发现这是正确的。

## Subtask 5&6

和上面的几乎一样，区别仅在于一个点既可以合并其他的矩形，也可以被其他的矩形合并（即同时充当“横线”和“竖线”的角色）。不再赘述。

::::success[Code]

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=500010;
using ll=long long;
int f[N],len;
int getf(int x){return x==f[x]?x:f[x]=getf(f[x]);}
void add(int x,int y){
    // cout<<"Add: "<<x<<" "<<y<<"\n";
    x=getf(x),y=getf(y);
    if(x!=y)f[y]=x;
}
struct HSH{
    int am[N<<1],ss;
    HSH():ss(0){}
    void push(int x){am[++ss]=x;}
    void build(){
        sort(am+1,am+1+ss);
        ss=unique(am+1,am+1+ss)-am-1;
    }
    int get(int x){return lower_bound(am+1,am+1+ss,x)-am;}
}X,Y;
ll num[N<<3],tag[N<<3];
void pls(int p,ll x,int l,int r){tag[p]+=x,num[p]+=x*(r-l+1);}
void down(int p,int l,int r){
    if(!tag[p])return ;
    int mid=l+r>>1;
    pls(p<<1,tag[p],l,mid);
    pls(p<<1|1,tag[p],mid+1,r);
    tag[p]=0;
}
void insert(int p,int l,int r,int ql,int qr,ll x){
    if(ql<=l&&r<=qr)return pls(p,x,l,r);
    int mid=l+r>>1;
    down(p,l,r);
    if(mid>=ql)insert(p<<1,l,mid,ql,qr,x);
    if(mid<qr)insert(p<<1|1,mid+1,r,ql,qr,x);
    num[p]=num[p<<1]+num[p<<1|1];
}
ll query(int p,int l,int r,int ql,int qr){
    if(ql<=l&&r<=qr)return num[p];
    int mid=l+r>>1;
    ll res=0;
    down(p,l,r);
    if(mid>=ql)res+=query(p<<1,l,mid,ql,qr);
    if(mid<qr)res+=query(p<<1|1,mid+1,r,ql,qr);
    return res;
}
struct node{int l,r,x;};
bool operator<(const node &a,const node &b){return a.l<b.l;}
set<node>s;
using sti=set<node>::iterator;
sti split(int pos){
    sti it=s.lower_bound({pos,0,0});
    if(it!=s.end()&&it->l==pos)return it;
    --it;
    if(it->r<pos)return s.end();
    int l=it->l,r=it->r,x=it->x;
    s.erase(it);
    s.insert({l,pos-1,x});
    return s.insert({pos,r,x}).first;
}
void assign(int l,int r,int x){
    // cout<<l<<" "<<r<<" : "<<x<<"\n";
    sti itr=split(r+1),itl=split(l);
    for(sti it=itl;it!=itr;it++){
        // cout<<it->l<<" "<<it->r<<" "<<it->x<<" : "<<query(
        //     1,1,len,it->l,it->r
        // )<<"\n";
        if(query(1,1,len,it->l,it->r)>0)
            add(it->x,x);
    }
    s.erase(itl,itr);
    s.insert({l,r,x});
}
vector<int>v[N<<1],V[N<<1];
vector<int>find_union(int n,vector<int>A,vector<int>B,vector<int>C,vector<int>D){
    for(int u:A)X.push(u);for(int u:B)Y.push(u);
    for(int u:C)X.push(u);for(int u:D)Y.push(u);
    X.build(),Y.build();
    len=Y.ss;
    for(int &u:A)u=X.get(u);for(int &u:B)u=Y.get(u);
    for(int &u:C)u=X.get(u);for(int &u:D)u=Y.get(u);
    for(int i=0;i<n;i++)f[i]=i;
    for(int i=0;i<n;i++){
        v[A[i]].push_back(i);
        V[C[i]+1].push_back(i);
    }
    s.insert({1,len,0});
    for(int i=1;i<=X.ss;i++){
        for(int u:V[i])insert(1,1,len,B[u],D[u],-1);
        for(int u:v[i])assign(B[u],D[u],u),insert(1,1,len,B[u],D[u],1);
    }
    vector<int>vis(n,-1),ans(n,0);
    for(int i=0,j=0;i<n;i++){
        int t=getf(i);
        if(vis[t]==-1)vis[t]=j++;
        ans[i]=vis[t];     
    }
    return ans;
}
```

::::
