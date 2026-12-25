容易把问题转化成去除某些特定点对后的最大距离，这个是困难的。由于 $k \le 100$ 即被去除的点不会很多，我们可以暴力枚举这些点，对其他点求凸包然后在凸包上双指针。

由于每次最多只会删去 $O(1)$ 个点，因此每次修改的复杂度是 $O(n)$ 的。我们可以提前排序，单次求凸包也是 $O(n)$。因此时间复杂度 $O(nk)$。

::::success[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define rep(i,a,b) for(int i=(a);i<=(int)(b);i++)
#define per(i,a,b) for(int i=(a);i>=(int)(b);i--)
#define pb emplace_back
#define all(v) v.begin(),v.end()
#define fi first
#define se second
using namespace std;
const int N=1e5+10;
using db=double;
const db PI=acos(-1);
int n,k;
struct node
{
    int x,y;
    node(int vx=0,int vy=0){x=vx,y=vy;}
    int len(){return x*x+y*y;}
    node operator -(const node &t) const {return node(x-t.x,y-t.y);}
    int operator ^(const node &t) const {return x*t.y-y*t.x;}
}a[N];
inline int dis(node x,node y){return (x-y).len();}
unordered_set<int> ban;
bool vis[N];
int to[N];
int tp,st[N];
int tt,tb[N<<1];
bool usd[N];
vector<int> dts;
pair<int,int> get()
{
    rep(i,1,n) usd[i]=0;
    if(dts.empty()) return make_pair(0,0);
    tt=tp=0;
    for(auto i:dts)
    {
        while(tp>1&&((a[i]-a[st[tp-1]])^(a[st[tp]]-a[st[tp-1]]))<=0) tp--;
        st[++tp]=i;
    }
    rep(i,1,tp) tb[++tt]=st[i],usd[st[i]]=1;
    tp=0;
    for(auto i:dts)
    {
        while(tp>1&&((a[i]-a[st[tp-1]])^(a[st[tp]]-a[st[tp-1]]))>=0) tp--;
        st[++tp]=i;
    }
    per(i,tp,2) if(!usd[st[i]]) usd[st[i]]=1,tb[++tt]=st[i];
    rep(i,1,tt) tb[i+tt]=tb[i];
    int p=1,smax=0;
    pair<int,int> res;
    rep(i,1,tt)
    {
        while(p<=i+tt&&dis(a[tb[p]],a[tb[i]])<dis(a[tb[p+1]],a[tb[i]])) p++;
        int cur=dis(a[tb[p]],a[tb[i]]);
        if(smax<cur) smax=cur,res=make_pair(tb[p],tb[i]);
    }
    return res;
}
void upd(int j)
{
    to[j]=0;
    rep(t,1,n) if(ban.find((j-1)*n+t)==ban.end())
            if(!to[j]||dis(a[j],a[to[j]])<dis(a[j],a[t])) to[j]=t;
}
signed main()
{
    ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
    cin>>n>>k;
    rep(i,1,n) cin>>a[i].x>>a[i].y;
    sort(a+1,a+n+1,[&](node tx,node ty){return (tx.x==ty.x)?tx.y<ty.y:tx.x<ty.x;});
    rep(i,1,k)
    {
        dts.clear();
        rep(j,1,n) if(!vis[j]) dts.pb(j);
        pair<int,int> res=get();
        int smax=dis(a[res.fi],a[res.se]);
        rep(j,1,n) if(vis[j]&&to[j]&&dis(a[j],a[to[j]])>smax) smax=dis(a[j],a[to[j]]),res=make_pair(j,to[j]);
        if(i==k) return cout<<smax<<"\n",0;
        vis[res.fi]=vis[res.se]=1;
        ban.insert((res.fi-1)*n+res.se),ban.insert((res.se-1)*n+res.fi);
        upd(res.fi),upd(res.se);
    }
    return 0;
}
``````
::::
