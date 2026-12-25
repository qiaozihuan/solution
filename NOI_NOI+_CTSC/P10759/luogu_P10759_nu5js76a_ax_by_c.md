由于需要决策是否进入某子树，考虑记 $f_i$ 为要在 $i$ 子树中获得正收益在进入前至少需要多少钱，求出 $f_i$ 后使用堆维护决策即可求出答案。

求解 $f_i$ 的过程与求答案其实是类似的，同样用堆去维护决策，一直选直到获得正收益，$f_i$ 即为过程中钱数最小值的相反数。注意当无法获得正收益时 $f_i=+\infty$。

这样就有了一个 $O(n^2\log n)$ 的做法，考虑优化求解的过程。观察到若选择某子树则该子树获得正收益过程中选择的点都会被选到，没选到的点也有可能会选到，于是可以直接用可并堆维护决策，每次先将所有儿子加入堆中，若选择某儿子则再将其决策堆合并，同时需要记录每个点在该过程下获得的正收益。

时间复杂度 $O(n\log n)$，我使用的是随机堆。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l),qwp=(r);i<=qwp;i++)
#define per(i,r,l) for(int i=(r),qwp=(l);i>=qwp;i--)
#define repll(i,l,r) for(ll i=(l),qwp=(r);i<=qwp;i++)
#define perll(i,r,l) for(ll i=(r),qwp=(l);i>=qwp;i--)
#define pb push_back
#define ins insert
#define clr clear
#define ers(S,X) (S).erase((S).find((X)))
#define uset unordered_set
#define umap unordered_map
#define mset multiset
using namespace std;
namespace ax_by_c{
typedef unsigned long long ull;
typedef long long ll;
typedef double db;
typedef pair<ll,int> ND;
constexpr ll llinf=3e18;
constexpr int N=3e5+5;
mt19937 rng(time(0));
struct DS1{
    struct node{int ls,rs;ND val;ull pri;}tr[N];
    int rt[N],idx;
    int newnd(ND x){tr[++idx]={0,0,x,rng()};return idx;}
    int meg(int x,int y){
        if(!x||!y)return x|y;
        if(tr[x].val>tr[y].val)swap(x,y);
        if(rng()&1)swap(tr[x].ls,tr[x].rs);
        tr[x].ls=meg(tr[x].ls,y);
        return x;
    }
    void push(int u,ND x){rt[u]=meg(rt[u],newnd(x));}
    void pop(int u){rt[u]=meg(tr[rt[u]].ls,tr[rt[u]].rs);}
    ND top(int u){return tr[rt[u]].val;}
    bool empty(int u){return !rt[u];}
    void ins(int x,int y){rt[x]=meg(rt[x],rt[y]);}
}Q;
int n;
ll m,ans,a[N],f[N],w[N];
vector<int>g[N];
priority_queue<ND,vector<ND>,greater<ND> >pq;
void dfs(int u){
    for(auto v:g[u])dfs(v);
    f[u]=llinf;
    for(auto v:g[u])if(f[v]!=llinf)Q.push(u,{f[v],v});
    if(a[u]>0)f[u]=0,w[u]=a[u];
    else{
        f[u]=-a[u],w[u]=a[u];
        while(w[u]<=0&&!Q.empty(u)&&Q.top(u).first!=llinf){
            int v=Q.top(u).second;
            Q.pop(u),f[u]=max(f[u],-w[u]+f[v]),w[u]+=w[v],Q.ins(u,v);
        }
        if(w[u]<=0)f[u]=llinf;
    }
}
void slv(int _csid,int _csi){
    scanf("%d%lld",&n,&m);
    rep(i,1,n){int x;scanf("%lld%d",&a[i],&x),g[x].pb(i);}
    dfs(0);
    pq.push({f[0],0});
    while(pq.size()&&m+ans>=pq.top().first){
        int u=pq.top().second;
        pq.pop(),ans+=a[u];
        for(auto v:g[u])pq.push({f[v],v});
    }
    printf("%lld\n",ans);
}
void main(){
	// ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T=1,csid=-1;
	// scanf("%d",&csid);
	// scanf("%d",&T);
	// scanf("%d",&csid);
	rep(i,1,T)slv(csid,i);
}
}
int main(){string __name="";if(__name!="")freopen((__name+".in").c_str(),"r",stdin),freopen((__name+".out").c_str(),"w",stdout);ax_by_c::main();return 0;}
/*
g++ -std=c++14 -O2 -Wall -Wextra "-Wl,--stack=200000000" A.cpp -o A.exe
A.exe
*/
```
:::
