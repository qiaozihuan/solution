很好的题啊，稍微有点卡空间吧。

带修，区间查询，容易想到线段树。

然后就是你对于每个高度限制都要维护颜色段，比较典，就不多说了。

主要是合并，一个区间里最多有 $O(len)$ 个不同的高度，每次修改后都要合并的话是 $O(n^2)$ 的，直接炸完了。其实是可以在修改到右端点的时候再合并。因为没有到右端点话是不会查询这个点的，然后直接归并就可以了。

查询就是找到维护了的最高不超过 $h$ 的高度，直接二分。

总的复杂度就是 $O(n\log^2 n)$，空间是 $O(n\log n)$，不太会被卡。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define dep(i,r,l) for(int i=(r);i>=(l);i--)
#define ls (u<<1)
#define rs (u<<1|1)
using namespace std;
const int N=1e6+15;
namespace I_O {
//快读
} using namespace I_O;

int n,m,k,a[N],cnt;
struct node{
    int h,v,l,r;
    node(int a,int b,int c,int d){h=a,v=b,l=c,r=d;}
    inline bool operator<(node x)const{return h<x.h;}
	inline node operator+(const node b){
        if(!v) return b;
        if(!b.v) return *this;
        return node(Max(h,b.h),v+b.v-(r==b.l),l,b.r);
	}
};
vector<node> t[N<<2];

void up(int u){
    int l=0,r=0;
    while(l<t[ls].size()||r<t[rs].size()){
        if(r>=t[rs].size()||(t[ls][l]<t[rs][r]&&l<t[ls].size())){
            t[u].push_back(t[ls][l]+(r?t[rs][r-1]:node(0,0,0,0)));
            l++;
        }else{
            t[u].push_back((l?t[ls][l-1]:node(0,0,0,0))+t[rs][r]);
            r++;
        }
    }
}

void update(int u,int id,int x,int y,int l,int r){
    if(l==r){
        t[u].push_back({x,1,y,y});
        return ;
    }
    int mid=(l+r)>>1;
    if(id<=mid) update(ls,id,x,y,l,mid);
    else update(rs,id,x,y,mid+1,r);
    if(id==r) up(u);
}

node query(int u,int ql,int qr,int h,int l,int r){
    if(ql<=l&&r<=qr){
        if(t[u].empty()||t[u][0].h>h) return node(0,0,0,0);
        return t[u][upper_bound(t[u].begin(),t[u].end(),node(h,0,0,0))-t[u].begin()-1];
    }
    int mid=(l+r)>>1;
    if(qr<=mid) return query(ls,ql,qr,h,l,mid);
    if(ql>mid) return query(rs,ql,qr,h,mid+1,r);
    return query(ls,ql,qr,h,l,mid)+query(rs,ql,qr,h,mid+1,r);
}

signed main(){
    cin>>n>>m>>k;int g=n+m;
    rep(i,1,n) cin>>a[i];
    rep(i,1,n){
        int x;cin>>x;
        update(1,i,a[i],x,1,g);
    }
    cnt=n;int lt=0;
    while(m--){
        int opt,x,y,z;
        cin>>opt>>x>>y;
        x^=lt*k,y^=lt*k;
        if(opt==1){
            cin>>z;z^=lt*k;
            cout<<(lt=query(1,x,y,z,1,g).v)<<'\n';
        }else update(1,++cnt,x,y,1,g);
    }
    return 0;
}
```
