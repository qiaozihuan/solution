太难绷了，做了一上午的原因竟是不想写正解，结果乱搞更难写。

不过去年不会做这道题，今年会做了。^^

----------

首先考虑这个条件太神秘了，先尝试做到多项式复杂度。我们本质上是用一次代价为 $\gcd([l,r])$ 的查询查出来了 $sum_r-sum_{l-1}$。

我们唯一已知的是 $sum_0$，显然这个这个方程组可解是还原序列的充分必要条件。不妨考虑连边 $l-1$ 和 $r$，显然我们需要一棵生成树才能反解所有 $sum$，从而还原序列。

于是用 Kruskal 跑个最小生成树即可做到 $\mathcal O(n^2q\log n)$，可以获得 $15$ 分。

考虑观察最小生成树的形态。可以发现最小生成树一定形如 $0$ 连接一个后缀，$n$ 连接一个前缀。这个观察感性理解比较容易，理性证明可以直接套 Prim，这里不赘述了。

于是我们获得了 $\mathcal O(nq\log n)$ 的做法，每次询问需要重构整个序列的前缀 $\gcd$ 的后缀和和后缀 $\gcd$ 的前缀和。可以获得 $47$ 分。

> 然后我们有一个乱搞做法。容易证明这两个和满足凹性质，我们本质上要求每个断点这两个东西的和，依然是凹的。  
> 然而整数三分不可行，不过我们可以爬山。使用爬山算法和线段树维护可以获得 $70$ 分。但是我觉得比正解还难写。

考虑一些显然的性质：前缀 $\gcd$ 只有 $\log$ 段，后缀 $\gcd$ 也只有 $\log$ 段，所以两个前后缀和实际上是一个包含 $\log$ 段的一次函数分段函数。于是所有本质不同的区间只有 $2\log$ 个，每个区间里面的两坨一次函数是一样的。

那么对于某个区间，两个一次函数的叠加依然是一次函数，所以答案也可以被表示为一个关于下标的一次函数。

于是我们只需查 $2\log$ 个区间的一次函数最值（两个一次函数的和依然是一次函数），算出所有区间之后随便扫一下就好了。

最后剩下的问题如何维护这些前后缀 $\gcd$ 段。显然可以用线段树维护 $\gcd$，然后在线段树上二分。

时间复杂度 $\mathcal O(q\log n\log^2 V)$，瓶颈在维护段。但是 $\gcd$ 的两只 log 显然跑不太满，可以获得 $100$ 分。

```cpp
int n,q;
int a[N],pre[N],suf[N];
#define mid (l+r>>1)
struct sgta{
    int g[N<<2];
    il void pushup(int p){
        g[p]=__gcd(g[p<<1],g[p<<1|1]);
    }
    void build(int p,int l,int r){
        if(l==r) return g[p]=a[l],void();
        build(p<<1,l,mid);
        build(p<<1|1,mid+1,r);
        pushup(p);
    }
    int query(int p,int l,int r,int ml,int mr){
        if(ml<=l&&r<=mr) return g[p];
        int ans=0;
        if(ml<=mid) ans=__gcd(ans,query(p<<1,l,mid,ml,mr));
        if(mid<mr) ans=__gcd(ans,query(p<<1|1,mid+1,r,ml,mr));
        return ans;
    }
    void insert(int p,int l,int r,int d,int x){
        if(l==r) return g[p]=x,void();
        if(d<=mid) insert(p<<1,l,mid,d,x);
        else insert(p<<1|1,mid+1,r,d,x);
        pushup(p);
    }
    vector <pair<pii,pii>> seg;
    void cut(int p,int l,int r,int ml,int mr){
        if(ml<=l&&r<=mr){
            seg.push_back({{l,r},{p,g[p]}});
            return;
        }
        if(ml<=mid) cut(p<<1,l,mid,ml,mr);
        if(mid<mr) cut(p<<1|1,mid+1,r,ml,mr);
    }
    int binarylef(int p,int l,int r,int x){
        if(l==r) return l;
        if(__gcd(x,g[p<<1])==x) return binarylef(p<<1|1,mid+1,r,x);
        else return binarylef(p<<1,l,mid,x);
    }
    int binaryrig(int p,int l,int r,int x){
        if(l==r) return l;
        if(__gcd(x,g[p<<1|1])==x) return binaryrig(p<<1,l,mid,x);
        else return binaryrig(p<<1|1,mid+1,r,x);
    }
    int binarysuf(int x,int g){
        seg.clear();
        cut(1,1,n,x,n);
        for(auto i:seg){
            if(__gcd(g,i.se.se)!=g){
                return binarylef(i.se.fi,i.fi.fi,i.fi.se,g)-1;
            }
        }
        return n;
    }
    int binarypre(int x,int g){
        seg.clear();
        cut(1,1,n,1,x);
        reverse(seg.begin(),seg.end());
        for(auto i:seg){
            if(__gcd(g,i.se.se)!=g){
                return binaryrig(i.se.fi,i.fi.fi,i.fi.se,g)+1;
            }
        }
        return 1;
    }
} T;
vector <pair<pii,int>> pseg,sseg;
//sufsum[2,i+1]+presum[i+1,n], i\in[0,n-1]
vector <pair<pii,pll>> pl,sl;
vector <int> keypos;
void work(){
    // for(auto i:pseg) cout<<i.fi.fi<<' '<<i.fi.se<<' '<<i.se<<endl;
    // for(auto i:sseg) cout<<i.fi.fi<<' '<<i.fi.se<<' '<<i.se<<endl;
    // cout<<endl;
    pl.clear(),sl.clear(),keypos.clear();
    ll nowsum=0;
    fr2(i,(int)pseg.size()-1,0){
        int l=pseg[i].fi.fi,r=pseg[i].fi.se;
        pl.push_back({{l-1,r-1},{-pseg[i].se,nowsum+1ll*r*pseg[i].se}});
        nowsum+=1ll*(r-l+1)*pseg[i].se;
    }
    reverse(pl.begin(),pl.end());
    nowsum=0;
    fr2(i,(int)sseg.size()-1,0){
        int l=sseg[i].fi.fi,r=sseg[i].fi.se;
        sl.push_back({{l-1,r-1},{sseg[i].se,nowsum+1ll*(2-max(l,2))*sseg[i].se}});
        nowsum+=1ll*(r-max(l,2)+1)*sseg[i].se;
    }
    for(auto i:pl) keypos.pb(i.fi.fi);
    for(auto i:sl) keypos.pb(i.fi.fi);
    sort(keypos.begin(),keypos.end());
    // for(auto i:pl) cout<<i.fi.fi<<' '<<i.fi.se<<' '<<i.se.fi<<"x+"<<i.se.se<<endl;
    // for(auto i:sl) cout<<i.fi.fi<<' '<<i.fi.se<<' '<<i.se.fi<<"x+"<<i.se.se<<endl;
    // cout<<endl;
    ll ans=1e18;
    for(auto i:keypos){
        int L=i;
        int itp=lower_bound(pl.begin(),pl.end(),mp(mp(L+1,0),mp(0ll,0ll)))-pl.begin();
        itp--;
        int its=lower_bound(sl.begin(),sl.end(),mp(mp(L+1,0),mp(0ll,0ll)))-sl.begin();
        its--;
        int R=min(pl[itp].fi.se,sl[its].fi.se);
        ll k1,k2,l1,l2;
        tie(k1,l1)=pl[itp].se,tie(k2,l2)=sl[its].se;
        if(k1+k2>0) ans=min(ans,1ll*(k1+k2)*L+l1+l2);
        else ans=min(ans,1ll*(k1+k2)*R+l1+l2);
    }
    cout<<ans<<'\n';
}
int main(){
#ifdef Ltp
    freopen("hack.txt","r",stdin);
    freopen("out.txt","w",stdout);
#endif
    ios::sync_with_stdio(false);
    cin>>n>>q;
    fr1(i,1,n) cin>>a[i];
    fr1(i,1,n) pre[i]=__gcd(pre[i-1],a[i]);
    fr2(i,n,1) suf[i]=__gcd(suf[i+1],a[i]);
    {int lst=1;
    fr1(i,1,n){
        if(pre[i]!=pre[i+1]) pseg.push_back({{lst,i},pre[i]}),lst=i+1;
    }}
    {int lst=n;
    fr2(i,n,1){
        if(suf[i]!=suf[i-1]) sseg.push_back({{i,lst},suf[i]}),lst=i-1;
    }}
    T.build(1,1,n);
    work();
    fr1(i,1,q){
        int x,y;
        cin>>x>>y;
        a[x]=y;
        T.insert(1,1,n,x,y);
        {
        while(pseg.back().fi.fi>x) pseg.pop_back();
        int pos=pseg.back().fi.fi;
        pseg.pop_back();
        while(pos!=n+1){
            int nowg=T.query(1,1,n,1,pos);
            int ans=T.binarysuf(pos,nowg);
            pseg.push_back({{pos,ans},nowg});
            pos=ans+1;
        }}
        {
        while(sseg.back().fi.se<x) sseg.pop_back();
        int pos=sseg.back().fi.se;
        sseg.pop_back();
        while(pos){
            int nowg=T.query(1,1,n,pos,n);
            int ans=T.binarypre(pos,nowg);
            sseg.push_back({{ans,pos},nowg});
            pos=ans-1;
        }}
        work();
    }
    // cerr<<clock()<<endl;
    ET;
}
//ALL FOR Zhang Junhao.
```
