我的第一个 Ynoi 捏。

---

先考虑没有交换操作的情况。

对于一个询问 $a_i$ 的值的查询，有且只有只有在 $i$ 左边的、距离 $i$ 最近的且修改区间包含 $i$ 的操作会对 $i$ 产生影响。

由于要判断该修改操作是否在查询区间内，我们维护 $pre_i$ 表示对 $i$ 有影响的修改操作的下标。发现答案一定是由若干对 $\{i,pre_i\}$ 的贡献组成的。

考虑把 $\{i,pre_i\}$ 视为一个权为 $val$（修改操作所设置的值）的点 $(i,pre_i)$，则题意转化为数出所有满足 $l\le pre_i,i\le r$ 的点的权值和。这个问题容易用二维数点解决。

交换操作是简单的，只需将 $pre_x$ 和 $pre_y$ 交换即可。正确性显然。并且我们可以发现交换操作必然是夹在 $pre_i$ 和 $i$ 之间的，所以也不用进行多余的判断。

实现细节方面，由于是区间赋值，所以也是同时将多个点的 $pre$ 修改为同一个。多用一个线段树维护即可。

Code:

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
#define pb push_back
#define fst first
#define scd second
#define rep(i,s,t) for(int i=s;i<=t;++i)
#define dep(i,s,t) for(int i=s;i>=t;--i)

using ll=long long;
using pii=pair<int,int>;
using pll=pair<ll,ll>;

const int N=1e6+10;

int n,m,p;
#define ls ((u)<<1)
#define rs ((u)<<1|1)
int t[N<<2];
void pd(int u){
    if(t[u]){
        t[ls]=t[rs]=t[u];
        t[u]=0;
    }
}
void upd(int s,int e,int c,int l=1,int r=n,int u=1){
    if(s<=l&&r<=e){
        t[u]=c;
        return;
    }
    int mid=(l+r)>>1;
    pd(u);
    if(s<=mid) upd(s,e,c,l,mid,ls);
    if(e>mid) upd(s,e,c,mid+1,r,rs);
}
int query(int p,int l=1,int r=n,int u=1){
    if(t[u]||l==r) return t[u];
    int mid=(l+r)>>1;
    pd(u);
    if(p<=mid) return query(p,l,mid,ls);
    else return query(p,mid+1,r,rs);
}
#define lb ((p)&-(p))
ll t1[N],val[N],bef[N],ans[N];
vector<pii> q[N];
void upd(int p,ll c){if(!p)return;for(;p<=m;p+=lb)t1[p]+=c;}
ll get(int p){if(!p)return 0;ll ret=0;for(;p;p-=lb)ret+=t1[p];return ret;}
void solve(){
    cin>>n>>m>>p;
    rep(i,1,m){
        int oper,a,b,c;
        cin>>oper;
        if(oper==1){
            cin>>a>>b;
            int x=query(a),y=query(b);
            upd(a,a,y);upd(b,b,x);
        }
        else if(oper==2){
            cin>>a>>b>>val[i];
            upd(a,b,i);
        }
        else{
            cin>>a;
            bef[i]=query(a);
        }
    }
    //cerr<<bef[5]<<' '<<val[bef[5]]<<endl;
    rep(i,1,p){
        int l,r;
        cin>>l>>r;
        q[r].pb({l,i});
    }
    rep(i,1,m){
        if(bef[i]) upd(bef[i],val[bef[i]]);
        for(auto [l,idx]:q[i]) ans[idx]=get(i)-get(l-1);
    }
    rep(i,1,p) cout<<ans[i]<<endl;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    int t=1;
    //cin>>t;
    while(t--) solve();
    return 0;
}
```
