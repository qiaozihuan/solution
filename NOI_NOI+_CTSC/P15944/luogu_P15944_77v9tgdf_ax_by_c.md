考虑能同时使用的传送门连边，由于最长链等于最小反链覆盖，要求能用 $k$ 个点 $p_1,\dots,p_k$ 覆盖所有传送门，使 $[p_{i-1},p_i)$ 中不能进行传送，那么需要删去中间的所有传送门。

考虑 dp，$f_{i,j}$ 表示 $p_j=i$ 的最小代价。转移式 $f_{k,j-1}+val(k,i-1)\rightarrow f_{i,j}$，其中 $val(l,r)$ 表示 $[l,r]$ 包含的传送门的删去代价之和，我们知道它有四边形不等式。

因此对第二维 wqs 二分，转移需要前缀加查询最小值，使用数据结构优化。如果使用并查集单调栈可以做到 $O(n\log V\alpha(n))$，这里偷懒写了线段树 $O(n\log V\log n)$。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
#define fir first
#define sec second
using namespace std;
namespace c0dE1ng{
typedef long long ll;typedef pair<ll,int> pli;
constexpr ll llinf=3e18;constexpr int N=1e5+5;
void cmin(pli &x,pli &y){x=x<y?x:y;}
struct DS1{
    struct node{pli mn;ll z;}tr[N*4];
    void pu(int u){tr[u].mn=min(tr[u<<1].mn,tr[u<<1|1].mn);}
    void pd_(int u,ll z){tr[u].mn.fir+=z,tr[u].z+=z;}
    void pd(int u){pd_(u<<1,tr[u].z),pd_(u<<1|1,tr[u].z),tr[u].z=0;}
    void bld(int u,int l,int r){
        tr[u].z=0;if(l==r)return tr[u].mn={llinf,0},void();int mid=l+r>>1;
        bld(u<<1,l,mid),bld(u<<1|1,mid+1,r),pu(u);
    }
    void add(int u,int l,int r,int ql,int qr,ll z){
        if(ql<=l&&r<=qr)return pd_(u,z);int mid=l+r>>1;pd(u);
        if(ql<=mid)add(u<<1,l,mid,ql,qr,z);if(mid+1<=qr)add(u<<1|1,mid+1,r,ql,qr,z);pu(u);
    }
    void cng(int u,int l,int r,int p,pli z){
        if(l==r)return tr[u].mn=z,void();int mid=l+r>>1;pd(u);
        if(p<=mid)cng(u<<1,l,mid,p,z);else cng(u<<1|1,mid+1,r,p,z);pu(u);
    }
}tr;
int n,m,k;vector<pli>a[N];
pli f[N];void work(ll x){
    tr.bld(1,1,n+1),tr.cng(1,1,n+1,1,f[1]={0,0});rep(i,2,n+1){
        for(auto e:a[i-1])tr.add(1,1,n+1,0,e.sec,e.fir);
        f[i]=tr.tr[1].mn,f[i].fir+=x,f[i].sec++,tr.cng(1,1,n+1,i,f[i]);
    }
}
void main(){
    cin.tie(0)->sync_with_stdio(0);
    cin>>n>>m>>k,k++;rep(i,1,m){int l,r,w;cin>>l>>r>>w;a[r].pb({w,l});}
    ll res=-llinf;for(ll l=0,r=llinf,mid;mid=l+r>>1,l<=r;)
    {work(mid);if(f[n+1].sec<=k)res=mid,r=mid-1;else l=mid+1;}
    work(res),cout<<f[n+1].fir-k*res<<'\n';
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
