打省选摸你赛的时候做到的，这题放在摸你赛 T1。

加一个在 $0$ 时刻来的顾客，去掉必须从 $0$ 开始做的限制。

模拟样例可以发现，任意时刻烤箱工作的时间是若干个连续段，每个连续段内部的贡献都可以表示为 $kd+b$ 的形式，$d$ 表示烤箱烤一个烧饼的用时。

考虑从小到大处理每个 $d$，我们需要进行连续段的合并，对于一个局面容易算出使得每个相邻连续段合并的最小 $d$，记作 $d_{\min}$，且每次合并后只有 $O(1)$ 个 $d_{\min}$ 发生改变。

因此使用优先队列维护所有相邻段合并的事件，按 $d$ 大小排序，进行模拟即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
ll n,m;
ll s[500005],a[500005];
ll ord[500005];
ll f[500005],l[500005],r[500005];
ll k[500005],b[500005];
ll sumk,sumb;
ll sums[500005];
ll calck(ll l,ll r){
    ll sz=r-l+1;
    return sz*(sz+1)/2-sz;
}
ll calcb(ll l,ll r){
    ll res=-(sums[r]-sums[l-1]);
    res+=s[l]*(r-l+1);
    return res;
}
ll fd(ll x){
    if(x==f[x]) return x;
    return f[x]=fd(f[x]);
}
void merge(ll x,ll y){
    if(x>y) swap(x,y);
    ll fx=fd(x),fy=fd(y);
    if(fx==fy) return;
    sumk-=k[fx],sumb-=b[fx];
    sumk-=k[fy],sumb-=b[fy];
    f[fx]=fy;
    l[fy]=l[fx];
    k[fy]=calck(l[fy],r[fy]);
    b[fy]=calcb(l[fy],r[fy]);
    sumk+=k[fy];
    sumb+=b[fy];
}
ll vis[500005],totv;
struct Event{
    ll x,y,t;
    ll vx,vy;
    bool operator < (const Event &b) const{
        return t>b.t;
    }
};
priority_queue<Event> Q;
ll ans[500005];
void updevent(ll fx,ll fy){
    ll lx=l[fx],rx=r[fx],ly=l[fy],ry=r[fy];
    ll szx=rx-lx+1,szy=ry-ly+1;
    ll t=(s[ly]-s[lx]+1+szx-1)/szx;
    Q.push({fx,fy,t,vis[fx],vis[fy]});
}
signed main(){
    freopen("tomorrow.in","r",stdin);
    freopen("tomorrow.out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    for(ll i=1;i<=n;i++) cin>>s[i];
    for(ll i=1;i<=m;i++) cin>>a[i],ord[i]=i;
    sort(s+1,s+1+n);
    for(ll i=1;i<=n;i++) sums[i]=sums[i-1]+s[i];
    sort(ord+1,ord+1+m,[&](ll x,ll y){
        return a[x]<a[y];
    });
    s[0]=0,l[0]=r[0]=0,k[0]=b[0]=0;
    for(ll i=1;i<=n;i++) f[i]=i,l[i]=r[i]=i,k[i]=b[i]=0;
    for(ll i=0;i<n;i++){
        ll t=s[i+1]-s[i]+1;
        Q.push({i,i+1,t,vis[i],vis[i+1]});
    }
    for(ll i=1;i<=m;i++){
        ll nowa=a[ord[i]];
        while(!Q.empty()&&Q.top().t<=nowa){
            ll x=Q.top().x,y=Q.top().y;
            ll vx=Q.top().vx,vy=Q.top().vy;
            Q.pop();
            if(fd(x)!=x||fd(y)!=y) continue;
            if(vis[x]!=vx||vis[y]!=vy) continue;
            merge(x,y);
            ll fx=fd(x);
            vis[fx]=++totv;
            if(r[fx]<n) updevent(fx,fd(r[fx]+1));
            if(l[fx]>0) updevent(fd(l[fx]-1),fx);
        }
        ans[ord[i]]=sumk*nowa+sumb;
    }
    for(ll i=1;i<=m;i++) cout<<ans[i]<<"\n";
    cout<<"\n";
    return 0;
}
```
