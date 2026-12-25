先不考虑加进去的家庭编号，先考虑实时维护每个店铺有多少个人。

考虑这两种修改操作，第一种就是区间加，第二种是区间减过后对 $0$ 取 $\max$ 的形式，这个是容易维护的，具体地，考虑操作 $a_i \gets \max(a_i+x,y)$，记录成二元组 $(x,y)$，这个东西具有结合律，$a_i \gets \max(\max(a_i+x,y)+p,q) = \max(a_i+(x+p),\max(y+p,q))$，所以 $(x,y) + (p,q) = (x+p,\max(y+p,q))$，线段树维护即可。

然后这个时候我们就定位出了询问时查找的是从头开始插入的第几个元素，在线可以主席树，离线整体二分即可。

```cpp
#include <bits/stdc++.h>
#define int long long
#define ll long long
#define ull unsigned long long
using namespace std;
namespace Manaka_Ao{
    #define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
    char buf[1<<20],*p1=buf,*p2=buf;
    inline int read(){
        int ans=0,w=1;
        char ch=getchar();
        while(ch<48||ch>57){
           if(ch=='-')w=-1;
           ch=getchar();
        }
        while(ch>=48&&ch<=57){
           ans=(ans<<1)+(ans<<3)+ch-48;
           ch=getchar();
        }
        return w*ans;
    }
    const int N=250005;
    int n,m,Q;
    struct query{
        int opt,l,r,x,y;
    }q[N];
    const ll INF=1e18;
    struct Segment_tree1{
        #define ls (i<<1)
        #define rs (i<<1|1)
        struct tree{
            int l,r;
            ll val;
            ll x,y;
        }tree[N<<2];
        void pushdown(int i){
            tree[ls].x+=tree[i].x,tree[ls].y=max(tree[ls].y+tree[i].x,tree[i].y);
            tree[ls].val=max(tree[ls].val+tree[i].x,tree[i].y);
            tree[rs].x+=tree[i].x,tree[rs].y=max(tree[rs].y+tree[i].x,tree[i].y);
            tree[rs].val=max(tree[rs].val+tree[i].x,tree[i].y);
            tree[i].x=0,tree[i].y=-INF;
        }
        void build(int i,int l,int r){
            tree[i].l=l,tree[i].r=r;
            tree[i].x=0,tree[i].y=-INF;
            if(l==r)return;
            int mid=l+r>>1;
            build(ls,l,mid),build(rs,mid+1,r);
        }
        void add(int i,int l,int r,ll x,ll y){
            if(tree[i].l>r||tree[i].r<l)return;
            if(tree[i].l>=l&&tree[i].r<=r){
                tree[i].val=max(tree[i].val+x,y);
                tree[i].x+=x,tree[i].y=max(tree[i].y+x,y);
                return;
            }
            pushdown(i);
            add(ls,l,r,x,y),add(rs,l,r,x,y);
        }
        ll ask(int i,int pos){
            if(tree[i].l==tree[i].r)return tree[i].val;
            int mid=tree[i].l+tree[i].r>>1;
            pushdown(i);
            if(mid>=pos)return ask(ls,pos);else return ask(rs,pos);
        }
        #undef ls
        #undef rs
    }T;
    struct Binary_indexed_tree{//单点加区间查询
        ll tree[N];
        int lowbit(int i){return i&-i;}
        void add(int l,int r,ll val){
            for(int i=l;i<=n;i+=lowbit(i))tree[i]+=val;
            for(int i=r+1;i<=n;i+=lowbit(i))tree[i]-=val;
        }
        ll ask(int pos){
            ll ans=0;
            for(int i=pos;i;i-=lowbit(i))ans+=tree[i];
            return ans;
        }
    }B;
    ll th[N];
    ll res[N];
    void solve(int l,int r,vector<int> &vec){
        if(l==r){
            for(int i:vec)res[i]=q[l].x;
            return;
        }
        int mid=l+r>>1;
        for(int i=l;i<=mid;i++)if(q[i].opt==1)B.add(q[i].l,q[i].r,q[i].y);
        vector<int>ql,qr;
        for(int i:vec)if(B.ask(q[i].x)>=th[i])ql.push_back(i);else qr.push_back(i);
        vec.clear();
        solve(mid+1,r,qr);
        for(int i=l;i<=mid;i++)if(q[i].opt==1)B.add(q[i].l,q[i].r,-q[i].y);
        solve(l,mid,ql);
    }
    signed main(){
        n=read(),m=read(),Q=read();
        for(int i=1;i<=Q;i++){
            q[i].opt=read();
            if(q[i].opt==1)q[i].l=read(),q[i].r=read(),q[i].x=read(),q[i].y=read();
            if(q[i].opt==2)q[i].l=read(),q[i].r=read(),q[i].x=read();
            if(q[i].opt==3)q[i].x=read(),q[i].y=read();
        }
        T.build(1,1,n);
        for(int i=1;i<=Q;i++){
            if(q[i].opt==1)T.add(1,q[i].l,q[i].r,q[i].y,-INF),B.add(q[i].l,q[i].r,q[i].y);
            if(q[i].opt==2)T.add(1,q[i].l,q[i].r,-q[i].x,0);
            if(q[i].opt==3){
                ll c=T.ask(1,q[i].x);
                if(c<q[i].y)th[i]=0;
                else th[i]=B.ask(q[i].x)-(c-q[i].y);
            }
        }
        memset(B.tree,0,sizeof B.tree);
        vector<int>vec;
        for(int i=1;i<=Q;i++)if(th[i])vec.push_back(i);
        solve(1,Q,vec);
        for(int i=1;i<=Q;i++)if(q[i].opt==3)cout<<res[i]<<'\n';
        return 0;
    }
}
signed main(){
    Manaka_Ao::main();
    return 0;
}
```
