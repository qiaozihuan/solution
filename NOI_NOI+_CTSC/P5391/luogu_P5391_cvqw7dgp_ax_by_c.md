Can I win?

这个题时间肯定是 $O(qV)$ 的，主要问题是空间开不下。

考虑离线，操作相当于一棵树，要对每个点到根的链求答案。

可以发现一条链只需要开一个 DP 数组就行了，类似可以考虑树剖，每次先用当前 DP 数组去算轻儿子的 DP 数组，再继承给重儿子。

这样没啥用。但是如果两条链到根链数相同那么不会相互影响，所以可以让到根链数相同的链用同一个 DP 数组。

重剖中每个点到根的链数是 $O(\log n)$ 的，因此空间复杂度是 $O(V\log n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define repll(i,l,r) for(ll i=(l);i<=(r);i++)
#define perll(i,r,l) for(ll i=(r);i>=(l);i--)
#define pb push_back
#define ins insert
#define clr clear
using namespace std;
namespace ax_by_c{
typedef long long ll;
const int N=2e4+5;
const int LN=16;
int n,m;
char op[10];
int cur,idx,fa[N],x[N],y[N],id[N],ans[N];
vector<int>g[N];
int sz[N],sn[N];
void dfs(int u){
    sz[u]=1;
    for(auto v:g[u]){
        dfs(v);
        sz[u]+=sz[v];
        if(sz[v]>sz[sn[u]])sn[u]=v;
    }
}
int f[LN][N];
void ddfs(int u,int d){
    rep(i,x[u],m)f[d][i]=max(f[d][i],f[d][i-x[u]]+y[u]);
    ans[u]=f[d][m];
    for(auto v:g[u]){
        if(v==sn[u])continue;
        rep(i,0,m)f[d+1][i]=f[d][i];
        ddfs(v,d+1);
    }
    if(sn[u])ddfs(sn[u],d);
}
void slv(int _csid,int _csi){
	scanf("%d %d",&n,&m);
    rep(i,1,n){
        scanf("%s",op+1);
        if(op[1]=='a'){
            g[cur].pb(++idx);
            fa[idx]=cur,cur=idx;
            scanf("%d %d",&x[cur],&y[cur]);
        }
        if(op[1]=='e')cur=fa[cur];
        id[i]=cur;
    }
    dfs(0);
    ddfs(0,0);
    rep(i,1,n)printf("%d\n",ans[id[i]]);
}
void main(){
//	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T=1,csid=0;
//	scanf("%d",&csid);
//	scanf("%d",&T);
	rep(i,1,T)slv(csid,i);
}
}
int main(){
	string __name="";
	if(__name!=""){
		freopen((__name+".in").c_str(),"r",stdin);
		freopen((__name+".out").c_str(),"w",stdout);
	}
	ax_by_c::main();
	return 0;
}
```
