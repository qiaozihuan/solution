先看特殊性质：

1. $a_i>b_i$，只能选一个，考虑 $b_j<a_j<b_i<a_i$；
2. $a_i<b_i$，套路的将其转换成线段 $[a_i,b_i]$，我们发现两只龙合法，当且仅当其有交，这个容易证明，那么需要维护区间加，全局最大值，这个线段树容易实现。

同时处理这两种情况是困难的。我们发现 $a_i>b_i$ 对一个方案有贡献时，不存在有 $[a_j,b_j]$ 的端点在 $[b_i,a_i]$ 内。那么我们将其一端的贡献加入线段树，等到有端点落在其区间内在删除贡献即可，因为一个点只会被加入删除一次，总复杂度还是 $O(n\log n)$ 的。

具体实现可以看代码。

::::success[code]
```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define ll long long
#define ull unsigned long long
#define ls (u<<1)
#define rs (u<<1|1)
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define dep(i,r,l) for(int i=(r);i>=(l);i--)
using namespace std;
const int N=2e6+15,mod=1e9+7,inf=1e9;

int n,a[N],b[N],mp[N];
struct tree{
    int l,r,v,f,mx,mn;
}t[N<<2];

void up(int u){
    t[u].v=max(t[ls].v,t[rs].v);
    t[u].mx=max(t[ls].mx,t[rs].mx);
}

void down(int u){
    if(!t[u].f) return ;
    t[ls].v+=t[u].f,t[rs].v+=t[u].f;
    t[ls].f+=t[u].f,t[rs].f+=t[u].f;
    t[u].f=0;
}

void build(int u,int l,int r){
    t[u].l=l,t[u].r=r,t[u].mn=inf;
    if(l==r) return ;
    int mid=(l+r)>>1;
    build(ls,l,mid),build(rs,mid+1,r);
}

void update(int u,int l,int r){
    if(l<=t[u].l&&t[u].r<=r){
        t[u].v++,t[u].f++,t[u].mn=min(r,t[u].mn);
        return ;
    }
    down(u);
    int mid=(t[u].l+t[u].r)>>1;
    if(l<=mid) update(ls,l,r);
    if(r>mid) update(rs,l,r);
    up(u);
}

int query(int u,int x){
    if(t[u].l==t[u].r) return t[u].mn;
    down(u);
    int mid=(t[u].l+t[u].r)>>1;
    if(x<=mid) return min(t[u].mn,query(ls,x));
    else return min(t[u].mn,query(rs,x));
}

void ins(int u,int l,int r){
    if(t[u].l==t[u].r){
        t[u].v++,t[u].mx=r;
        return ;
    }
    down(u);
    int mid=(t[u].l+t[u].r)>>1;
    if(l<=mid) ins(ls,l,r);
    else ins(rs,l,r);
    up(u);
}

void del(int u,int l){
    if(t[u].l==t[u].r){
        t[u].v--,t[u].mx=0;
        return ;
    }
    down(u);
    int mid=(t[u].l+t[u].r)>>1;
    if(l<=mid) del(ls,l);
    else del(rs,l);
    up(u);
}

int query(int u,int l,int r){
    if(l<=t[u].l&&t[u].r<=r) return t[u].mx;
    down(u);
    int mid=(t[u].l+t[u].r)>>1;
    if(r<=mid) return query(ls,l,r);
    if(l>mid) return query(rs,l,r);
    return max(query(ls,l,r),query(rs,l,r));
}

signed main(){
    std::ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
    int C;cin>>C;
    cin>>n;
    build(1,1,n<<1);
    rep(i,1,n){
        cin>>a[i]>>b[i];
        mp[a[i]]=i,mp[b[i]]=i;
        if(a[i]<b[i]){
            update(1,a[i],b[i]);
            int w=0;
            while((w=query(1,a[i],b[i]))>b[i]) del(1,b[mp[w]]);
        }else{
            if(a[i]<query(1,b[i])) ins(1,b[i],a[i]);
        }
        cout<<t[1].v<<'\n';
    }
    return 0;
}
```
::::
