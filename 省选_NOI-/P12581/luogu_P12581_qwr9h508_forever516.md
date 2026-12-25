线段树优化 DP 入门练习题。
# 题意
题目清晰，不再赘述。

# 做法
考虑如果只按刀本身做 DP 无疑是不可做的，因为转移时你会发现会与前面选的刀贡献重合，考虑更换做法。

显然，从贪心的角度来看，就是取一把锋利度尽可能大（收益最大情况下），再取一把长度尽可能大（收益最大情况下）。看似非常优，但是可以考虑再取一个锋利度比长刀更高，长度比锋利刀更长的刀！以此类推，可以发现无论什么情况下，都不会取两把刀，使得一把刀两项数值完全高于另一把，否则可以不取那个弱一点的刀，使得需要支付的价格更少。

设长度为横轴，锋利度为纵轴，每把刀相当于一个坐标轴上的矩形。按照上面所说，最终一定是会取成一个楼梯状物。

然后就比较显然了，对于属性离散化，枚举一维，比如长度，用扫描线处理另一维，比如锋利度。考虑从长度小的倒序枚举，因为这样可以一开始把所有敌人的价值全部加入一个树状数组，用来做二维数点，倒序枚举使得我们可以维护一个指针，将过期的元素从树状数组中删去，然后直接查询对应锋利度就可以知道这把刀可以覆盖的点的贡献和。

形式化来说，考虑设 $f_i$ 表示长度为 $i$ 时最大收益，$F(a,b)$ 表示一把属性为 $(a,b)$ 的刀覆盖所有敌人的收益和，则转移如下：
$$f_i=F(a_i,b_i)-cost_i+ \max(0,\max_{b_j<b_i}(f_j-F(a_i,b_j)))$$
$F(a_i,b_i)-cost_i$ 这一项树状数组加上倒序枚举做是可以单次 $O(\log n)$ 做到的，后面的 $\max_{b_j<b_i}(f_j-F(a_i,b_j))$ 可以线段树维护。

具体而言，用线段树维护 $\max(f_j-F(a_j,b_j))$，但是树状数组处理过期的元素时，可以将这些过期的元素值加到线段树上失效时间之后的所有点上，因为这样处理完查询时自动就会变成 $\max(f_j-F(a_i,b_j))$。

口胡过于困难，还是看看代码吧。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define DF(i,a,b) for(int i=(a);i>=(b);i--)
#define pt array<int,2>
#define il inline
const int N=1e6+10,V=2e6+5;
const ll inf=-1e18;
int n,m,cnt=0,X[V],Y[V],len,shp;
struct p{int x,y,c;}a[N],b[N];
bool cmp(const p&x,const p&y){return x.x>y.x;}
#define gx(x) lower_bound(X+1,X+len+1,x)-X
#define gy(y) lower_bound(Y+1,Y+shp+1,y)-Y
vector<pt>dao[V];
struct fenwick{
    ll t[V];
    #define lb(x) (x&(-x))
    il void add(int l,int k){for(;l<=shp;l+=lb(l))t[l]+=k;}
    il ll ask(int l){ll res=0;for(;l;l-=lb(l))res+=t[l];return res;}
}t1;
struct SGT{
    struct node{ll v,tg;}t[V<<2];
    #define ls p<<1
    #define rs p<<1|1
    #define pp(p) t[p].v=max(t[ls].v,t[rs].v)
    void build(int p,int l,int r){
        t[p]={inf,0};
        if(l==r)return;
        int mid=(l+r)>>1;
        build(ls,l,mid);build(rs,mid+1,r);pp(p);
    }
    il void pd(int p){
        ll&k=t[p].tg;
        if(!k)return;
        t[ls].v+=k,t[ls].tg+=k;
        t[rs].v+=k,t[rs].tg+=k,k=0;
    }
    il void update(int p,int l,int r,int ql,int qr,ll k){
        if(ql<=l&&r<=qr)return t[p].v+=k,t[p].tg+=k,void();
        int mid=(l+r)>>1;pd(p);
        if(ql<=mid)update(ls,l,mid,ql,qr,k);
        if(qr>mid)update(rs,mid+1,r,ql,qr,k);
        pp(p);
    }
    il void ckmax(int p,int l,int r,int pos,ll k){
        if(l==r)return t[p].v=max(k,t[p].v),void();
        int mid=(l+r)>>1;pd(p);
        if(pos<=mid)ckmax(ls,l,mid,pos,k);
        else ckmax(rs,mid+1,r,pos,k);
        pp(p);
    }
    il ll query(int p,int l,int r,int ql,int qr){
        if(ql<=l&&r<=qr)return t[p].v;
        int mid=(l+r)>>1;ll res=0;pd(p);
        if(ql<=mid)res=max(res,query(ls,l,mid,ql,qr));
        if(qr>mid)res=max(res,query(rs,mid+1,r,ql,qr));
        return res;
    }
}t2;
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>m;
    F(i,1,n){
        int x,y,c;cin>>x>>y>>c;
        a[i]={x,y,c};
        X[++len]=x,Y[++shp]=y;
    }
    F(i,1,m){
        int x,y,c;cin>>x>>y>>c;
        b[i]={x,y,c};
        X[++len]=x,Y[++shp]=y;
    }
    sort(X+1,X+len+1);sort(Y+1,Y+shp+1);
    len=unique(X+1,X+len+1)-(X+1);shp=unique(Y+1,Y+shp+1)-(Y+1);
    F(i,1,n){
        auto [x,y,_]=a[i];
        a[i]={gx(x),gy(y),_};
        dao[a[i].x].push_back({a[i].y,_});
    }
    F(i,1,m){
        auto [x,y,_]=b[i];
        b[i]={gx(x),gy(y),_};
        t1.add(b[i].y,_);
    }
    sort(b+1,b+m+1,cmp);t2.build(1,1,shp);
    int p=1;ll ans=0;
    DF(i,len,1){
        while(p<=m&&b[p].x>i)t1.add(b[p].y,-b[p].c),t2.update(1,1,shp,b[p].y,shp,b[p].c),p++;
        vector<pair<int,ll>>t;
        for(auto&[y,w]:dao[i]){
            ll f=t1.ask(y),g=(y>1?max(0ll,t2.query(1,1,shp,1,y-1)):0);
            ll tmp=f-w+g;
            t.push_back({y,g-w});ans=max(ans,tmp);
        }
        for(auto&[y,w]:t)t2.ckmax(1,1,shp,y,w);
    }
    cout<<ans<<"\n";
    return 0;
}
```
