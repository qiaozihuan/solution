我们把他可以感染的分成两段来考虑：

1. 在他前面来的，被他感染
2. 在他后面来的，被他感染

第一种情况，我们把时间离散化，按左端点排一遍，做一遍扫描线即可。

第二种情况就比较麻烦，我们可以发现他感染的一定是一段连续的区间，我们考虑从 $x$ 小的往大的查，我们就可以保证我们前面用不到的后面一定也用不到。所以我们可以按 $x$ 排序来做扫描线。

具体实现是删除长度小于 $x$ 的边，断开与前面相交的长度小于 $x$ 的地方，二分出最远能到达的点，再计算贡献。

然后两部分拼一起就可以了。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define pii pair<int,int>
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define dep(i,r,l) for(int i=(r);i>=(l);i--)
#define ls (u<<1)
#define rs (u<<1|1)
#define fi first
#define se second
using namespace std;
const int N=1e6+15;
namespace I_O {
//快读
} using namespace I_O;

int n,m;
struct node{int l,r,id,mx;}a[N];
int id[N],mp[N];//排序后的人的 id，对应的现在的位置
int b[N],idx;//用来离散化
unordered_map<int,int> c;
priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > > q1,q2;//小根堆
struct que{
    int p,x,id;
}q[N];
set<int> s;
int ans[N];
struct Tree{
    struct tree{
        int l,r,v,f;
    }t[N<<2];

    void up(int u){
        t[u].v=t[ls].v+t[rs].v;
    }

    void build(int u,int l,int r,int x){
        t[u].l=l,t[u].r=r;
        if(l==r){
            t[u].v=x;
            return ;
        }
        int mid=(l+r)>>1;
        build(ls,l,mid,x),build(rs,mid+1,r,x);
        up(u);
    }

    void update(int u,int x,int v){
        if(t[u].l==t[u].r){
            t[u].v+=v;
            return ;
        }
        int mid=(t[u].l+t[u].r)>>1;
        if(x<=mid) update(ls,x,v);
        else update(rs,x,v);
        up(u);
    }

    int query(int u,int l,int r){
        if(l>r) return 0;
        if(l<=t[u].l&&t[u].r<=r) return t[u].v;
        int mid=(t[u].l+t[u].r)>>1;
        if(r<=mid) return query(ls,l,r);
        if(l>mid) return query(rs,l,r);
        return query(ls,l,r)+query(rs,l,r);
    }
}t1,t2;

signed main(){
    cin>>n;
    rep(i,1,n){
        cin>>a[i].l>>a[i].r;a[i].id=i;
        b[++idx]=a[i].l,b[++idx]=a[i].r;
    }
    sort(a+1,a+1+n,[](node x,node y){return x.l==y.l?x.r<y.r:x.l<y.l;});
    rep(i,1,n) mp[a[i].id]=i;
    cin>>m;
    rep(i,1,m){
        cin>>q[i].p>>q[i].x;
        q[i].p=mp[q[i].p];ans[q[i].id=i]=1;
        b[++idx]=a[q[i].p].l+q[i].x;
    }
    sort(b+1,b+1+idx);
    idx=unique(b+1,b+1+idx)-b-1;
    rep(i,1,idx) c[b[i]]=i;
    t1.build(1,1,idx,0);
    sort(q+1,q+1+m,[](que x,que y){return x.p<y.p;});
    int now=0;
    rep(i,1,m){
        int p=q[i].p,x=q[i].x;
        if(a[p].r-a[p].l<x) continue;
        while(now<p){
            t1.update(1,c[a[now].r],1);
            now++;
        }
        ans[q[i].id]+=t1.query(1,c[a[p].l+x],idx);//计算前面感染的
    }
    t2.build(1,1,n,1);//先全都有
    sort(q+1,q+1+m,[](que x,que y){return x.x<y.x;});//按感染长短扫描线
    s.insert(n+1);
    int mx=0;
    rep(i,1,n){
        a[i].mx=mx;
        q1.push({a[i].r-a[i].l,i});//长度
		q2.push({max(0,mx-a[i].l),i});//于前面相交长度
		mx=max(mx,a[i].r);
    }
    rep(i,1,m){
        int p=q[i].p,x=q[i].x;
        if(ans[q[i].id]==1&&a[p].r!=a[p+1].mx) continue;//感染不到后面的
        while(!q1.empty()){
            pii w=q1.top();
            if(w.fi<x){
                t2.update(1,w.se,-1);//删去存在中间小的
                q1.pop();
            }else break;
        }
        while(!q2.empty()){
            pii w=q2.top();
            if(w.fi<x){
                s.insert(w.se);//删去续不上的位置
                q2.pop();
            }else break;
        }
        ans[q[i].id]+=t2.query(1,p+1,(*s.upper_bound(p))-1);
    }
    rep(i,1,m) cout<<ans[i]<<'\n';
    return 0;
}
```
