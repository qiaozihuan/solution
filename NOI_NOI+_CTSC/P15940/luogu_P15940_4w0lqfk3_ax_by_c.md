翻转四个方向，分别求最小行坐标。

扫描线，使用线段树维护当前行最大值，记录 $up$ 为当前求解的上界。

每当 $\max\ge k$ 时更新 $up$ 的答案并去除其操作影响，并 $up\gets up-1$ 即可。

时间复杂度 $O(n\log n)$。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
#define clr clear
#define LB lower_bound
using namespace std;
namespace c0dE1ng{
typedef long long ll;
constexpr int N=2e5+5;
struct DS1{
    struct node{ll mx,z;}tr[N*8];
    inline void pu(const int u){tr[u].mx=max(tr[u<<1].mx,tr[u<<1|1].mx);}
    inline void pd_(const int u,const ll z){tr[u].mx+=z,tr[u].z+=z;}
    inline void pd(const int u){pd_(u<<1,tr[u].z),pd_(u<<1|1,tr[u].z),tr[u].z=0;}
    void bld(const int u,const int l,const int r){
        tr[u].z=0;if(l==r)return tr[u].mx=0,void();const int mid=l+r>>1;
        bld(u<<1,l,mid),bld(u<<1|1,mid+1,r),pu(u);
    }
    void add(const int u,const int l,const int r,const int ql,const int qr,const ll z){
        if(ql<=l&&r<=qr)return pd_(u,z);const int mid=l+r>>1;pd(u);
        if(ql<=mid)add(u<<1,l,mid,ql,qr,z);if(mid+1<=qr)add(u<<1|1,mid+1,r,ql,qr,z);pu(u);
    }
}tr;
int n;ll m;int xl[N],xr[N],yl[N],yr[N];ll zz[N];
int hx[N*2],hy[N*2],hxc,hyc,res[N],xs[N],ys[N];
vector<int>ad[N*2],rm[N*2];bool ban[N];
void work(){
    rep(i,1,hxc)ad[i].clr(),rm[i].clr();rep(i,1,n)ad[xl[i]].pb(i),rm[xr[i]+1].pb(i);
    tr.bld(1,1,hyc);rep(i,1,n)res[i]=hxc,ban[i]=0;int up=n;
    rep(i,1,hxc){
        for(auto j:ad[i])if(!ban[j])tr.add(1,1,hyc,yl[j],yr[j],zz[j]);
        for(auto j:rm[i])if(!ban[j])tr.add(1,1,hyc,yl[j],yr[j],-zz[j]),ban[j]=1;
        while(tr.tr[1].mx>=m){
            if(!ban[up]&&xl[up]<=i)tr.add(1,1,hyc,yl[up],yr[up],-zz[up]);
            res[up]=i,ban[up]=1,up--;
        }
    }
}
void main(){
    cin.tie(0)->sync_with_stdio(0);
    cin>>n>>n>>n>>m;
    rep(i,1,n)cin>>xl[i]>>xr[i]>>yl[i]>>yr[i]>>zz[i];
    rep(i,1,n)hx[++hxc]=xl[i],hx[++hxc]=xr[i]+1,hy[++hyc]=yl[i],hy[++hyc]=yr[i]+1;
    sort(hx+1,hx+1+hxc),hxc=unique(hx+1,hx+1+hxc)-hx-1,sort(hy+1,hy+1+hyc),hyc=unique(hy+1,hy+1+hyc)-hy-1;
    rep(i,1,n)xl[i]=LB(hx+1,hx+1+hxc,xl[i])-hx,xr[i]=LB(hx+1,hx+1+hxc,xr[i]+1)-hx-1,yl[i]=LB(hy+1,hy+1+hyc,yl[i])-hy,yr[i]=LB(hy+1,hy+1+hyc,yr[i]+1)-hy-1;
    rep(_,0,1){
        work();rep(i,1,n)xs[i]-=hx[res[i]];
        rep(i,1,n)xl[i]=hxc-xl[i]+1,xr[i]=hxc-xr[i]+1,swap(xl[i],xr[i]);
        work();rep(i,1,n)res[i]=hxc-res[i]+1,xs[i]+=hx[res[i]+1];
        rep(i,1,n)xl[i]=hxc-xl[i]+1,xr[i]=hxc-xr[i]+1,swap(xl[i],xr[i]);
        swap(xl,yl),swap(xr,yr),swap(hx,hy),swap(hxc,hyc),swap(xs,ys);
    }
    rep(i,1,n)cout<<(xs[i]<=0?0:xs[i]*1ll*ys[i])<<'\n';
}
}
int main(){
    auto _Tbe=TIME;c0dE1ng::main();auto _Ted=TIME;
    return cerr<<"\nTIME:"<<_Ted-_Tbe<<"ms\n",0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static A.cpp -o %;size %;./% < A.in > A.out
*/
```
:::
