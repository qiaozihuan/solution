# 前言
没估值了，来水一篇题解。

发现居然没人写题解。
# 思路
首先我们考虑一条 $x\to y$ 的路径的价值为 $dis_{x,y}+a_x\times a_y$ 那么我们不难想到把这个东西放到点分治上去做，我们发现对于一条路径我们可以拆成 $x\to i,i\to y$ 假设前一条的路径长度为 $d_1$ 后一条为 $d_2$ 那么贡献就是 $d_1+d_2+a_x\times a_y$ 不难观察出这个很符合李超的形式，然后直接套李超线段树就没了？

我们发现这样做会把同一棵子树内的答案也算入，所以还需要把自己这棵子树内的扣掉吗？其实并不需要，由于我们求的是最小是，那么我们对于一条子树内的 $x\to y$ 其中 $x\to y$ 的路径长度一定是算长了的，而 $a_x\times a_y$ 没变所以一定不会比算对的时候更优，所以根本不需要管，然后就做完了，时间复杂度 $O(n\log(n)\log(v))$ 不知道有没有更优的做法，不想去想了反正这个做法不用动脑子还跑得挺快。
# 代码
```cpp
#include <bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include <ext/rope>
using namespace __gnu_pbds;
using namespace std;
#define pb push_back
#define rep(i,x,y) for(register int i=x;i<=y;i++)
#define rep1(i,x,y) for(register int i=x;i>=y;--i)
#define int long long
#define fire signed
#define il inline
template<class T> il void print(T x) {
    if(x<0) printf("-"),x=-x;
    if (x > 9) print(x / 10);
    putchar(x % 10 + '0');
}
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    int f = 1;
    while (ch < '0' || ch > '9') {if(ch=='-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T=1;
const int N=2e5+10,M=1e6+10;
int f[N];
multiset<int>s[N];
vector<array<int,2>>v[N];
int n,a[N];
struct ln{
    int k,b;
    int id;
};
struct node{
    int l,r;
    ln x;
}tr[M<<2];
int calc(int x,ln c) {
    return c.k*x+c.b;
}
int rt,idx;
void modify(int &u,int l,int r,ln x) {
    if(!u) u=++idx,tr[u]={0,0,{0,0,0}};
    if(!tr[u].x.id) {
        tr[u].x=x;
        return;
    }
    int l1=calc(l,x),r1=calc(r,x);
    int l2=calc(l,tr[u].x),r2=calc(r,tr[u].x);
    if(l1<l2&&r1<r2) tr[u].x=x;
    else if(l1<l2||r1<r2) {
        int mid=l+r>>1;
        int mid1=calc(mid,x),mid2=calc(mid,tr[u].x);
        if(mid1<mid2) swap(x,tr[u].x);
        l1=calc(l,x),r1=calc(r,x);
        l2=calc(l,tr[u].x),r2=calc(r,tr[u].x);
        if(l1<l2) modify(tr[u].l,l,mid,x);
        else modify(tr[u].r,mid+1,r,x);
    }
}
const int inf=1e18;
int Ans(int u,int l,int r,int x) {
    if(!u) return inf;
    int res=calc(x,tr[u].x);
    if(l==r) {
        return res;
    }
    int mid=l+r>>1;
    if(mid>=x) res=min(res,Ans(tr[u].l,l,mid,x));
    else res=min(res,Ans(tr[u].r,mid+1,r,x));
    return res;
}
int mx[N],siz[N],vis[N],rtt,sum;
void frt(int x,int fa) {
    siz[x]=1;
    mx[x]=0;
    for(auto to:v[x]) {
        if(to[0]==fa||vis[to[0]]) continue;
        frt(to[0],x);
        siz[x]+=siz[to[0]];
        mx[x]=max(mx[x],siz[to[0]]);
    }
    mx[x]=max(mx[x],sum-siz[x]);
    if(mx[x]<mx[rtt]) rtt=x;
}
int res[N];
int dis[N];
vector<array<int,2>>arr;
void dfs1(int x,int fa) {
    ln c={a[x],dis[x],1};
    modify(rt,1,M,c);
    arr.pb({x,dis[x]});
    for(auto to:v[x]) {
        if(to[0]==fa||vis[to[0]]) continue;
        dis[to[0]]=dis[x]+to[1];
        dfs1(to[0],x);
    }
}
void calc(int x,int fa) {
    vis[x]=1;
    rt=0;
    ln c={a[x],0,1};
    arr.clear();
    arr.pb({x,0});
    modify(rt,1,M,c);
    for(auto to:v[x]) {
        if(to[0]==fa||vis[to[0]]) continue;
        dis[to[0]]=to[1];
        dfs1(to[0],x);
    }
    for(auto to:arr) res[to[0]]=min(res[to[0]],Ans(rt,1,M,a[to[0]])+to[1]);
    for(auto to:v[x]) {
        if(to[0]==fa||vis[to[0]]) continue;
        sum=siz[to[0]],rtt=0;
        frt(to[0],x);
        calc(rtt,0);
    }
}
void solve() {
    in(n);
    rep(i,1,n) in(a[i]);
    rep(i,1,n-1) {
        int x,y,z;
        in(x),in(y),in(z);
        v[x].pb({y,z});
        v[y].pb({x,z});
    }
    rep(i,1,n) res[i]=a[i]*a[i];
    sum=n;
    mx[0]=inf;
    frt(1,0);
    calc(rtt,0);
    int ans=0;
    rep(i,1,n) ans+=res[i];
    printf("%lld\n",ans);
}
fire main() {
    while(T--) {
        solve();
    }
    return false;
}
```
