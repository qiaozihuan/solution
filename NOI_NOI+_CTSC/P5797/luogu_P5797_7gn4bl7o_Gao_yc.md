感觉这题很水啊，不知道为什么大家都写的复杂线段树做法。

首先我们可以发现，如果要将所有位置都设为 $x$，那么每个初始不是 $x$ 的位置将会被操作 $1$ 次或者 $2$ 次。

什么情况下需要二次？我们先考虑把原数组中小于 $x$ 的位置赋值为 $-1$；等于 $x$ 的位置赋值为 $0$；大于 $x$ 的位置赋值为 $1$。然后我们发现对于 $0,1,-1,\ldots$ 这样的情况，需要对于 $1$ 这个位置先变成最小值 $-1$，再变成 $0$，操作两次。

这样来看，似乎是每个 $-1,1$ 连续段的交界处会出现一个需要多一次操作的位置？这个做法连样例都过不去。

差在哪里？对于 $1,1,\ldots,1,-1,1,1,\ldots,1$ 这样的情况，我们只需要多操作一次：将 $-1$ 直接变成 $1$，而不需要对于两个连续段交界都操作一次。

所以，我们其实对于 $1,-1,1$ 或 $-1,1,-1$ 这样的位置（称为关键位置），只需要进行一次操作，只要把这样的位置找出来，那么对于一个长度为 $len$ 的关键位置连续段，只要将答案加上 $\left \lceil \frac{len}{2} \right \rceil$ 就好了。

从小到大扫，维护 $\pm1$ 连续段交界数量、关键位置的变化。再用线段树维护关键位置连续段长度即可。

具体实现见代码。

时间复杂度 $\mathcal{O}(n \log n)$。


```cpp
#include<bits/stdc++.h>
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
#define ls x<<1
#define rs x<<1|1
#define mid ((l+r)>>1)
using namespace std;
const int N=2e5+10;
int n,m,a[N];
vector<int> p[N];
int col[N],c[N],res;
#define pr(x) ((x==1)?n:x-1)
#define nx(x) ((x==n)?1:x+1)
int vis[N],t[N<<2],tl[N<<2],tr[N<<2];
void pushup(int x,int l,int r){
    tl[x]=tl[ls]+(tl[ls]==mid-l+1)*tl[rs];tr[x]=tr[rs]+(tr[rs]==r-mid)*tr[ls];
    t[x]=t[ls]-(tr[ls]+1)/2+t[rs]-(tl[rs]+1)/2+(tr[ls]+tl[rs]+1)/2;
}
void update(int x,int l,int r,int p){
    if(l==r) return tl[x]=tr[x]=t[x]=vis[l],void();
    p<=mid?update(ls,l,mid,p):update(rs,mid+1,r,p);pushup(x,l,r);
}
void updv(int x){vis[x]=(col[x]*col[pr(x)]==-1)&&(col[x]*col[nx(x)]==-1);update(1,1,n,x);}
void upd(int x,int c){
    res-=(col[pr(x)]*col[x]==-1)+(col[nx(x)]*col[x]==-1);
    col[x]=c;updv(x);updv(pr(x));updv(nx(x));
    res+=(col[pr(x)]*col[x]==-1)+(col[nx(x)]*col[x]==-1);
}
int main(){
    scanf("%d%d",&n,&m);rep(i,1,n) scanf("%d",a+i),col[i]=1,p[a[i]].push_back(i);
    rep(i,1,m){
        if(p[i].empty()) {printf("-1 ");continue;}
        for(int x:p[i]) upd(x,0);
        printf("%d ",n-(int)p[i].size()+res-(t[1]-(tl[1]+1)/2-(tr[1]+1)/2+(tl[1]+tr[1]+1)/2));
        for(int x:p[i]) upd(x,-1);
    }puts("");
    return 0;
}

```
