场上想到了除实现以外的东西，剩下扫描线没想出来。/ll

# 题意

$N$ 个小朋友送礼。第 $i$ 个小朋友会送出 $A_i$ 价值的礼物，并希望获得 $B_i$ 价值的礼物。其中 $B_i<A_i$。每次选出一个区间的小朋友，此方案可行当且仅当存在一种送礼方式，每个人均送出和接受，并且没有人收到自己的礼物，且收到的礼物均大于 $B_i$。$Q$ 次询问，判是否合法。

保证 $1\le A_i,B_i\le 2N$ 且 $A_i,B_i$ 均互不相同。

# 结论推导

下文称在 $S$ 内考虑的条件下，对于第 $i$ 个人，$T_i=\{ x\in S | B_x\le A_i\}$ 称为 $i$ 的**送人集合**。注意到**送人集合可以包括自己**。  
一个一个询问处理，每次询问的区间都当作整个序列考虑。

首先可以发现，根据送的人和接受的人很容易搞出一个二分图。可以收礼就连一条边。  
合法当且仅当这个二分图有完美匹配。这让我们考虑上 Hall 定理。

也就是说，任意挑出来 $S$ 的人，必须满足整个区间可以收到这些人之一的礼物的人数 $w\ge|S|$。  
容易考虑当 $|S|=1$ 的情况，此时只要求 $\min_{i\in S} A_i\ge\min_{i\in S} B_i$。
我们考虑 $S$ 中 $A_i$ 最大的人 $x$。他可以送人集合一定包含了 $S$ 中其他人的送人集合，所以只需考虑他自己。此时只能让第二大的人 $y$ 去拿。  
所以 $w=|T_x|-1+[A_y \ge B_x]$。即要求 $|T_x|+[A_y\ge B_x]> |S|$。  

这时候发现 $\forall a\in S,B_a<A_a<A_x$，所以 $S$ 内每个元素都在 $T_x$ 内。故 $|T_x|\ge|S|$。  
小小的拆一下情况。既满足以下两条件之一。

1. $|T_x|=|S|,A_y\ge B_x$；
2. $|T_x|>|S|$。

我们没有关心到 $S$ 外的其他元素，所以一定是尽可能取，从而尽可能不合法。  
不妨暂时按照 $A_i$ 排序。这样 $y$ 前面的元素一定都会被选上，同时 $y$ 也会尽可能大，这会让条件 $2$ 逐渐变为条件 $1$，让条件 $1$ 直接不合法，显然更加苛刻。  
所以 $y=x-1$ 即可（先前排过序，满足 $\forall x<y,A_x<A_y$）。   
稍微改写一下，就是：

1. $A_{x-1}\ge B_x$；
2. $|T_x|>x$。

条件 $1$ 还能稍微扩展一下，变成 $\exists y<x,B_x\le A_y\le A_x$。显然等价。  
然后考虑条件 $2$ 怎么化简。满足这个当且仅当 $\exists y>x,B_y\le A_x\le A_y$。  
发现这两个东西形式上很接近。  
这个时候如果再把 $A,B$ 分开考虑就很不明智了。于是考虑画在同一个数轴上。

![](https://cdn.luogu.com.cn/upload/image_hosting/1hs0nx8m.png)  
这个时候，容易想到把同一对 $A_x,B_x$ 连成线段，这样满足条件意味着有线段与 $[B_x,A_x]$ 相交了。  
由于只要有相交就合法，排序也不重要了，于是我们结束排序。

于是我们得到了结论。一个区间合法，当且仅当里面的每一条线段都有一条线段与之相交。  
看着太差了，考虑反过来，一个区间**不**合法，当且仅当里面**存在**一条线段与区间内任意一条线段都不相交。

# 具体实现

如果区间里包含了 $x$，那么这个区间如果合法必须且仅需要包含 $x$ 左边最近的相交线段或者$x$ 右边最近的相交线段。  
分别设 $x$ 左边最近的相交线段为 $L_x$，$x$ 右边最近的相交线段为 $R_x$。
因此，不合法当且仅当 $\exists L_x<l\le x\le r<R_x$。  
那么对于 $x$，凡是 $L_x<l\le x,x\le r<R_x$ 的均不合法。将 $(l,r)$ 视为坐标，那么不合法的区域相当于左下角 $(L_x,x)$ 右下角 $(x,R_x)$ 的矩形。  
只要不被任何矩阵覆盖到这个区间就合法，于是可以扫描线维护。  
最后 $L_x,R_x$ 也很好求。以 $L_x$ 为例，$R_x$ 类似。  
维护覆盖某个点的区间的编号最大值，算到一个线段时，他的 $L_x$ 就是区间内最大值，然后区间更新。线段树可以轻松维护。

# code

```cpp line-numbers
#include <bits/stdc++.h>
#define ll long long
#define db long double
#define inf 114514191981000000
#define mod 1000000007
#define pii pair<ll,ll>
#define vec vector<ll>
using namespace std;

ll max(ll a,ll b){return (a<b?b:a);}
ll min(ll a,ll b){return (a>b?b:a);}

ll ksm(ll a,ll d){
    ll ans=1;
    for(;d;d>>=1){
       if(d&1)ans=ans*a%mod;
       a=a*a%mod;
    }
    return ans;
}

ll n,a[500005],b[500005],q,l[500005],r[500005],lp[500005],rp[500005],t1,t2,ans[500005];

struct sgt{
    struct{
        ll maxn,tag;
    }nodes[4000005];
    void maketag(ll x,ll val){
        nodes[x].tag=max(nodes[x].tag,val);
        nodes[x].maxn=max(nodes[x].maxn,val);
    }
    void pushdown(ll x){
        if(!nodes[x].tag)return;
        maketag(2*x,nodes[x].tag);
        maketag(2*x+1,nodes[x].tag);
        nodes[x].tag=0;
    }
    void pushup(ll x){
        nodes[x].maxn=max(nodes[2*x].maxn,nodes[2*x+1].maxn);
    }
    void upd(ll x,ll l,ll r,ll jobl,ll jobr,ll val){
        if(l>jobr||r<jobl)return;
        if(l>=jobl&&r<=jobr){
            nodes[x].tag=val;
            nodes[x].maxn=val;
            return;
        }
        pushdown(x);
        upd(2*x,l,(l+r)/2,jobl,jobr,val);
        upd(2*x+1,1+(l+r)/2,r,jobl,jobr,val);
        pushup(x);
    }
    ll que(ll x,ll l,ll r,ll jobl,ll jobr){
        if(l>jobr||r<jobl)return -1;
        if(l>=jobl&&r<=jobr){
            return nodes[x].maxn;
        }
        pushdown(x);
        return max(que(x*2,l,(l+r)/2,jobl,jobr),que(x*2+1,1+(l+r)/2,r,jobl,jobr));
    }
}tr1,tr2;
struct sgt2{
    struct asdfghjkl{
        ll minn,tag;
        asdfghjkl(){
            minn=tag=inf;
        }
    }nodes[4000005];
    void maketag(ll x,ll val){
        nodes[x].tag=min(nodes[x].tag,val);
        nodes[x].minn=min(nodes[x].minn,val);
    }
    void pushdown(ll x){
        if(nodes[x].tag==inf)return;
        maketag(2*x,nodes[x].tag);
        maketag(2*x+1,nodes[x].tag);
        nodes[x].tag=inf;
    }
    void pushup(ll x){
        nodes[x].minn=min(nodes[2*x].minn,nodes[2*x+1].minn);
    }
    void upd(ll x,ll l,ll r,ll jobl,ll jobr,ll val){
        if(l>jobr||r<jobl)return;
        if(l>=jobl&&r<=jobr){
            nodes[x].tag=val;
            nodes[x].minn=val;
            return;
        }
        pushdown(x);
        upd(2*x,l,(l+r)/2,jobl,jobr,val);
        upd(2*x+1,1+(l+r)/2,r,jobl,jobr,val);
        pushup(x);
    }
    ll que(ll x,ll l,ll r,ll jobl,ll jobr){
        if(l>jobr||r<jobl)return inf;
        if(l>=jobl&&r<=jobr){
            return nodes[x].minn;
        }
        pushdown(x);
        return min(que(x*2,l,(l+r)/2,jobl,jobr),que(x*2+1,1+(l+r)/2,r,jobl,jobr));
    }
}tr3;

vector<ll> meif[500005];
vector<pii> czs[500005];

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    for(ll i=1;i<=n;i++)cin>>a[i];
    for(ll i=1;i<=n;i++)cin>>b[i];
    cin>>q;
    for(ll i=1;i<=q;i++)cin>>l[i]>>r[i];
    for(ll i=1;i<=n;i++){
        lp[i]=tr1.que(1,1,n*2,b[i],a[i]);
        tr1.upd(1,1,n*2,b[i],a[i],i);
    }
    for(ll i=n;i;i--){
        rp[i]=n-tr2.que(1,1,n*2,b[i],a[i])+1;
        tr2.upd(1,1,n*2,b[i],a[i],n-i+1);
    }
    for(ll i=1;i<=n;i++){
        // cout<<lp[i]<<' '<<rp[i]<<'\n';
        meif[rp[i]].push_back(i);
        tr3.upd(1,1,n,i,i,lp[i]);
    }
    for(ll i=1;i<=q;i++)czs[r[i]].push_back({l[i],i});
    for(ll i=1;i<=n;i++){
        for(auto j:meif[i]){
            tr3.upd(1,1,n,j,j,inf);
        }
        for(auto j:czs[i]){
            t1=tr3.que(1,1,n,j.first,i);
            if(t1>=j.first)ans[j.second]=1;
        }
    }
    for(ll i=1;i<=q;i++){
        cout<<(ans[i]?"Yes\n":"No\n");
    }
    return 0;
}
```
