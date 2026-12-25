题意是求时刻 $i$ 时，所有权值 $\ge X$ 的点中，横纵坐标的最小/最大值。四个问题对称，我们只考虑求横坐标 $x_i$ 的最小值。

显然随着时刻增加，满足条件的点中 $x$ 的最小值单调减小。但是我们发现正向扫描时间维护答案 $x$ 非常难做，因为每次修改之后我们不知道更小的 $x$ 中是否有新的点可以成为答案。

但是我们换个角度，让时间倒过来，这样每个当前的答案 $x$ 会在时间倒流中变得不合法，一旦不合法我们只需要毫无顾忌地增大答案 $x$，直到找到一个新的合法 $x$。

于是我们对横坐标从小到大扫描线，计算每一个 $x$ 能在哪些时刻成为答案。随着 $x$ 增大，能够求解出答案的时刻时单调减小的。

设 $now$ 为当前时刻，$\le now$ 的时刻答案正在等待求解。我们使用线段树维护当前横坐标上各个位置的值，横坐标增大时我们对应加入修改，但只加入修改时刻 $\le now$ 的有效修改。如果当前全局最大值 $\ge X$，我们就可以知道当前时刻 $now$ 的答案，然后我们撤去 $now$ 时刻的修改（需要满足修改的横坐标范围包含了当前横坐标），将 $now$ 减一再接着判定，直到全局最大值 $<X$。

这样可以求出所有时刻的答案。总时间复杂度 $O(n\log n)$。
```cpp
#include<bits/stdc++.h>
#define int long long 
#define mid (l+r>>1)
#define ls (k<<1)
#define rs (k<<1|1)
using namespace std;
typedef long long ll;
const int N=2e6+5;
int n,u[N],d[N],l[N],r[N],cc;
ll m,a[N],b[N],tag[N<<1],s[N<<1];
int au[N],ad[N],al[N],ar[N];
void build(int k,int l,int r){
    s[k]=tag[k]=0;
    if(l==r)return;
    build(ls,l,mid);
    build(rs,mid+1,r);
}
void change(int k,int l,int r,int x,int y,int z){
    if(l>y||r<x)return;
    if(l>=x&&r<=y){tag[k]+=z;s[k]+=z;return;}
    change(ls,l,mid,x,y,z);change(rs,mid+1,r,x,y,z);
    s[k]=max(s[ls]+tag[k],s[rs]+tag[k]);
}
struct ope{
    int t,l,r;ll x;int id;
    bool operator <(const ope a)const{
        return t<a.t;
    }
}q[N];
void solve(int *ans){
    build(1,1,cc);int kk=0;
    for(int i=1;i<=n;i++)q[++kk]={u[i],l[i],r[i],a[i],i},q[++kk]={d[i],l[i],r[i],-a[i],i};
    sort(q+1,q+kk+1);int p=1,now=n;
    for(int i=1,j=1;i<=cc;i++){
        while(j<=kk&&q[j].t<=i){
            if(q[j].id<=now)change(1,1,cc,q[j].l,q[j].r-1,q[j].x);
            j++;
        }
        while(s[1]>=m){
            if(u[now]<=i&&d[now]>i)change(1,1,cc,l[now],r[now]-1,-a[now]);
            ans[now--]=i;
        }
    }
    while(now)ans[now--]=cc+1;
}
void run(int *x,int *y){
    solve(x);
    for(int i=1;i<=n;i++)
    u[i]=cc-u[i]+1,d[i]=cc-d[i]+1,swap(u[i],d[i]);
    solve(y);
    for(int i=1;i<=n;i++)
    u[i]=cc-u[i]+1,d[i]=cc-d[i]+1,swap(u[i],d[i]),y[i]=cc-y[i]+1;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m>>n>>m;
    for(int i=1;i<=n;i++){
        cin>>u[i]>>d[i]>>l[i]>>r[i]>>a[i];
        d[i]++;r[i]++;
        b[++cc]=u[i],b[++cc]=d[i];
        b[++cc]=l[i];b[++cc]=r[i];
    }
    sort(b+1,b+cc+1);cc=unique(b+1,b+cc+1)-b-1;
    b[cc+1]=2e9;
    for(int i=1;i<=n;i++){
        u[i]=lower_bound(b+1,b+cc+1,u[i])-b;
        d[i]=lower_bound(b+1,b+cc+1,d[i])-b;
        l[i]=lower_bound(b+1,b+cc+1,l[i])-b;
        r[i]=lower_bound(b+1,b+cc+1,r[i])-b;
    }
    run(au,ad);
    for(int i=1;i<=n;i++)
    swap(u[i],l[i]),swap(d[i],r[i]);
    run(al,ar);
    for(int i=1;i<=n;i++)
    cout<<max(0ll,b[ad[i]]-b[au[i]])*max(0ll,b[ar[i]]-b[al[i]])<<'\n';
	return 0;
}
```
