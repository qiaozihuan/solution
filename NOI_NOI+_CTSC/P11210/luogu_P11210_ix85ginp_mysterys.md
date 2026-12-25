先考虑 $x_i \ge y_i$ 有什么用：

对于一个固定的 $x_i$，$\min\{x_i-y_i\}$ 应该就是离 $y=x$ 最近的那个点。所以对于这个 $x_i$，我们只需要维护这个点即可。

然后考虑把整个坐标系画出来，会发现：对于一个相同的 $x_i$，$\max\{y_i\}$ 更靠近 $y=x$，一定更优。

但是在矩形下面的点可能会被记录进答案（本来是无解的），考虑怎么去掉：找出最左边的在矩形内的点。
然后查询 $[x_0,r]$ 的答案即可。
因为后面的点如果在矩形下面，那么答案会更劣。所以做完了。

对于每个 $x_i$ ，用 ```vector``` 维护最大的 $y_i$，然后用线段树维护最终答案即可。

# Code 
```cpp
#include<bits/stdc++.h>
using namespace std;
#define FILE(x) freopen(x".in","r",stdin);freopen(x".out","w",stdout);
#define ll long long
#define eb emplace_back
const int N=5e5+5;
int n,q,lstans;
vector<int>g[N];
struct node{int x,y;}a[N];
namespace T{
    struct tree{
        int minn,maxx;
    }t[N<<2];
    #define ls (u<<1)
    #define rs (u<<1|1)
    inline void up(int u){ t[u].minn=min(t[ls].minn,t[rs].minn); t[u].maxx=max(t[ls].maxx,t[rs].maxx); }
    inline void build(int u,int l,int r){
        if(l==r) return t[u].minn=(g[l].empty() ? 1e9 : (l-g[l].back())),t[u].maxx=(g[l].empty() ? -1e9 : (g[l].back())),void();
        int mid=(l+r)>>1;
        build(ls,l,mid); build(rs,mid+1,r);
        up(u);
    }
    inline void upd(int u,int l,int r,int k){
        if(k<l || r<k) return ;
        if(l==r&&l==k) return t[u].minn=(g[l].empty() ? 1e9 : (l-g[l].back())),t[u].maxx=(g[l].empty() ? -1e9 : (g[l].back())),void();
        int mid=(l+r)>>1;
        (k<=mid) ? upd(ls,l,mid,k) : upd(rs,mid+1,r,k);
        up(u);
    }
    inline int ask(int u,int l,int r,int ql,int qr){
        if(l>r) return 1e9;
        if(l>qr||r<ql)  return 1e9;
        if(l>=ql&&r<=qr) return t[u].minn;
        int mid=(l+r)>>1,res=1e9;
        if(ql<=mid) res=ask(ls,l,mid,ql,qr);
        if(qr>mid) res=min(res,ask(rs,mid+1,r,ql,qr));
        return res;
    }
    inline int get(int u,int l,int r,int v){
        if(l==r) return l;
        int mid=(l+r)>>1;
        if(t[ls].maxx>=v) return get(ls,l,mid,v);
        else return get(rs,mid+1,r,v);
    }
    #undef ls 
    #undef rs 
}

signed main(){
    cin.tie(nullptr)->sync_with_stdio(false);
    cin>>n>>q;
    for(int i=1;i<=n;i++) {
        cin>>a[i].x>>a[i].y;
        g[a[i].x].eb(a[i].y);  
    }
    for(int i=1;i<=n;i++) stable_sort(g[i].begin(),g[i].end());
    T::build(1,1,n);
    while(q--){
        char op; cin>>op;
        if(op=='U'){
            int i,x,y; cin>>i>>x>>y;
            i^=lstans; x^=lstans; y^=lstans; 
            g[a[i].x].erase(lower_bound(g[a[i].x].begin(),g[a[i].x].end(),a[i].y));
            T::upd(1,1,n,a[i].x);
            a[i]={x,y};
            g[a[i].x].insert(upper_bound(g[a[i].x].begin(),g[a[i].x].end(),a[i].y),a[i].y);
            T::upd(1,1,n,a[i].x);
        }else {
            int l,r; cin>>l>>r;
            l^=lstans; r^=lstans;
            int st=T::get(1,1,n,l); 
            if(st>r) {cout<<(lstans=0)<<'\n'; continue;}
            lstans=T::ask(1,1,n,st,r);
            if(lstans==1e9) lstans=0; 
            cout<<lstans<<'\n';
        }
    }
    return 0;
}
```
