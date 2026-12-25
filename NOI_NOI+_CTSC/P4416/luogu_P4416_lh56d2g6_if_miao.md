观察到一维数颜色需要记录前驱，而二维数颜色看起来不好刻画前驱后继的概念，看起来不是很可做。于是我们把目光注意到该题特殊的矩形包含关系上。

分析可知若矩形 $A$ 直接包含矩形 $B$，则矩形 $A$ 的颜色集合包含 $B$ 的颜色集合。将直接包含关系建一条边，观察到形成了一个森林。

对于森林，父亲节点包含儿子节点所有集合的题目是很经典的线段树合并问题。这一部分的复杂度 $O(n\log n)$，默认 $n,q$ 同阶。

考虑如何找到一个节点的父亲节点。

对于坐标系从下往上扫描线，记录一个矩形覆盖区间，发现第一次覆盖时这一段原矩形编号即为这个点的父亲，并且由于区间不会相交这一段只有一种编号。

退出这个矩形时显然它的父亲还没有被删除，直接把自己属于的这一段覆盖成父亲的编号即可。

思考经历还是很顺利的。

```cpp
#include <bits/stdc++.h>
#define lint __int128
#define int long long
#define fi first
#define se second
#define Il inline
#define vec vector
#define pb push_back
#define IT ::iterator
#define p_q priority_queue

using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
typedef double db;
const int N=3e5;
const db eps=1e-9,pi=acos(-1.0);

mt19937 rnd(time(0));
Il int rint(int l,int r){return rnd()%(r-l+1)+l;}

int n,Q,vt[N+5],lsh[N+5],dn=0,qn=0,dc=0,ans[N+5];
vec<int>v[N+5];
struct Node{int xa,ya,xb,yb;}a[N+5],qs[N+5];
struct Op{int ps,lq,rq,c,op;Il bool operator <(const Op &s)const{return (ps^s.ps?ps<s.ps:op>s.op);}}qu[N+5];
int co[(N<<2)+5],tg[(N<<2)+5];
int id=0,sg[N*16+5],ls[N*16+5],rs[N*16+5],rt[N+5];

Il void Disc(){
    for(int i=1;i<=n;i++)lsh[++dn]=a[i].xa,lsh[++dn]=a[i].xb;
    for(int i=1;i<=Q;i++)lsh[++dn]=qs[i].xa;
    sort(lsh+1,lsh+dn+1);dn=unique(lsh+1,lsh+dn+1)-lsh-1;
    for(int i=1;i<=n;i++)a[i].xa=lower_bound(lsh+1,lsh+dn+1,a[i].xa)-lsh,a[i].xb=lower_bound(lsh+1,lsh+dn+1,a[i].xb)-lsh;
    for(int i=1;i<=Q;i++)qs[i].xa=lower_bound(lsh+1,lsh+dn+1,qs[i].xa)-lsh;
    for(int i=1;i<=Q;i++)lsh[i]=qs[i].xb;
    sort(lsh+1,lsh+Q+1);dc=unique(lsh+1,lsh+Q+1)-lsh-1;
    for(int i=1;i<=Q;i++)qs[i].xb=lower_bound(lsh+1,lsh+dc+1,qs[i].xb)-lsh;
    return;
}

Il void pown(int p){
    if(tg[p]<0)return;
    tg[p<<1]=tg[p<<1|1]=co[p<<1]=co[p<<1|1]=tg[p];tg[p]=-1;
    return;
}

Il int qps(int ps,int l,int r,int p){
    if(l==r)return co[p];
    int mid=(l+r)>>1;pown(p);
    if(ps<=mid)return qps(ps,l,mid,p<<1);
    return qps(ps,mid+1,r,p<<1|1);
}

Il void cov(int ql,int qr,int l,int r,int p,int K){
    if(ql<=l&&r<=qr){co[p]=tg[p]=K;return;}
    int mid=(l+r)>>1;pown(p);
    if(ql<=mid)cov(ql,qr,l,mid,p<<1,K);
    if(qr>mid)cov(ql,qr,mid+1,r,p<<1|1,K);
    return;
}

Il void add(int ps,int l,int r,int &p){
    if(!p)p=++id;
    if(l==r){sg[p]=1;return;}
    int mid=(l+r)>>1;
    if(ps<=mid)add(ps,l,mid,ls[p]);
    else add(ps,mid+1,r,rs[p]);
    sg[p]=sg[ls[p]]+sg[rs[p]];
    return;
}

Il int merge(int x,int y){
    if(!x||!y)return x|y;
    if(!ls[x]&&!rs[x]){sg[x]|=sg[y];return x;}
    ls[x]=merge(ls[x],ls[y]),rs[x]=merge(rs[x],rs[y]);
    sg[x]=sg[ls[x]]+sg[rs[x]];
    return x;
}

Il void dfs(int p){
    for(int i:v[p])dfs(i),rt[p]=merge(rt[p],rt[i]);
    ans[p]=sg[rt[p]];
    return;
}

signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>Q;for(int i=1;i<=n;i++)cin>>a[i].xa>>a[i].ya>>a[i].xb>>a[i].yb;
    for(int _=1;_<=Q;_++)cin>>qs[_].xa>>qs[_].ya>>qs[_].xb;
    Disc();
    for(int i=1;i<=n;i++){
        qu[++qn]={a[i].ya,a[i].xa,a[i].xb,i,2};
        qu[++qn]={a[i].yb,a[i].xa,a[i].xb,i,0};
    }
    for(int _=1;_<=Q;_++)qu[++qn]={qs[_].ya,qs[_].xa,qs[_].xb,_,1};
    sort(qu+1,qu+qn+1);
    for(int i=1;i<=qn;i++){
        if(qu[i].op==1){
            int po=qps(qu[i].lq,1,dn,1);
            if(po)add(qu[i].rq,1,dc,rt[po]);
        }else{
            int cc=qps(qu[i].lq,1,dn,1);
            if(qu[i].op==0)cov(qu[i].lq,qu[i].rq,1,dn,1,vt[qu[i].c]);
            else vt[qu[i].c]=cc,cov(qu[i].lq,qu[i].rq,1,dn,1,qu[i].c);
        }
    }
    for(int i=1;i<=n;i++)v[vt[i]].pb(i);
    for(int i=1;i<=n;i++)if(!vt[i])dfs(i);
    for(int i=1;i<=n;i++)cout<<ans[i]<<'\n';
    return 0;
}
```
