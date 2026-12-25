## problem

[problem](https://www.luogu.com.cn/problem/P17427)。

## sol

以下记 $dfn_x$ 为 $x$ 对应的拓扑序。

考虑一条路径应该满足什么性质。

由于图是一个 DAG，我们可以求出一个拓扑序，那么显然一条路径上的点对应的拓扑序单增。

所以对于一个点 $x$ 满足存在一条路径经过其从 $1$ 走到 $n$，若其不在某条路径上，则必然有一条边满足 $dfn_x$ 包含于该边两端点的拓扑序之间。

换言之，这条边“跳过了”点 $x$。

所以我们可以枚举每条边，对两端点拓扑序之间的点累计贡献。

计算贡献是简单的，考虑记 $dp_{i,j}$ 表示当前到点 $i$ 价值和 $\bmod\  k=j$ 的最大价值和方案数，按照拓扑序转移即可，同理维护一个 $rdp_{i,j}$ 代表按逆拓扑序转移的结果。

这样就可以用两个数组拼出经过某一条特定边的贡献，然后把贡献塞进线段树里就行。

注意存在拓扑序比 $dfn_1$ 小的节点，此时其答案即为 $dp_{n,t}$，拓扑序大于 $dfn_n$ 的节点同理。

维护最大值及方案数可以使用 pair。

时间复杂度 $O((n+m)k+m\log n)$。

## code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int>
#define PLI pair<ll,int>
#define PIL pair<int,ll>
#define PLL pair<ll,ll>
#define fi first
#define se second
#define YES() cout<<"YES\n",0
#define NO() cout<<"NO\n",0
#define Yes() cout<<"Yes\n",0
#define No() cout<<"No\n",0
using ll=long long;
using uint=unsigned int;
using ull=unsigned long long;
using ld=long double;
const ll N=1e5+5,K=105,mod=1e9+7,INF=0x3f3f3f3f3f3f3f3f;
PLL operator+(PLL x,PLL y){
	if(x.fi==y.fi)	return {x.fi,(x.se+y.se)%mod};
	else	return x.fi>y.fi?x:y;
}
void operator+=(PLL& x,PLL y){x=x+y;}
struct Segment_Tree{
	struct Segment_Tree_node{PLL tag;}t[N<<2];
	inline int ls(int x){return x<<1;}
	inline int rs(int x){return x<<1|1;}
#define mid ((l+r)>>1)
	inline void f(int p,PLL tag){t[p].tag+=tag;}
	inline void push_down(int p){f(ls(p),t[p].tag),f(rs(p),t[p].tag);t[p].tag={-INF,0};}
	void change(int p,int l,int r,int re_l,int re_r,PLL v){
		if(re_l<=l&&r<=re_r)	return f(p,v);
		else{
			push_down(p);
			if(re_l<=mid)	change(ls(p),l,mid,re_l,re_r,v);
			if(mid<re_r)	change(rs(p),mid+1,r,re_l,re_r,v);
		}
	}	
	PLL query(int p,int l,int r,int pos){
		if(l==r)	return t[p].tag;
		else{
			push_down(p);
			if(pos<=mid)	return query(ls(p),l,mid,pos);
			else	return query(rs(p),mid+1,r,pos);
		}
	}
	void build(int p,int l,int r){
		t[p].tag={-INF,0};
		if(l==r)	return;
		else	build(ls(p),l,mid),build(rs(p),mid+1,r);
	}
}T;
int _,n,m,k,t,u[N<<1],v[N<<1],w[N],c[N],q[N],d[N],dfn[N];
PLL dp[N][K],rdp[N][K];
vector<int>e[N],rev[N];
void topo(){
	int dfc=0;
    for(int i=1;i<=n;i++){
		for(int j=0;j<k;j++)  dp[i][j]={-INF,0};
	}
    dp[1][w[1]%k]={c[1],1};
    for(int i=1;i<=n;i++){
		for(auto it:e[i])  d[it]++;
	}
    for(int i=1;i<=n;i++){
		if(!d[i])  q[++dfc]=i,dfn[i]=dfc;
	}
    for(int i=1,now=q[1];i<=n;now=q[++i]){
        for(auto it:e[now]){
            if(!--d[it])  q[++dfc]=it,dfn[it]=dfc;
            for(int j=0;j<k;j++)	dp[it][(j+w[it])%k]+={dp[now][j].fi+c[it],dp[now][j].se};
        }
    }
}
void rtopo(){
	int dfc=0;
    for(int i=1;i<=n;i++){
		for(int j=0;j<k;j++)  rdp[i][j]={-INF,0};
	}
    rdp[n][w[n]%k]={c[n],1};
    for(int i=1;i<=n;i++){
		for(auto it:rev[i])  d[it]++;
	}
    for(int i=1;i<=n;i++){
		if(!d[i])  q[++dfc]=i;
	}
    for(int i=1,now=q[1];i<=n;now=q[++i]){
        for(auto it:rev[now]){
            if(!--d[it])  q[++dfc]=it;
            for(int j=0;j<k;j++)	rdp[it][(j+w[it])%k]+={rdp[now][j].fi+c[it],rdp[now][j].se};
        }
    }
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
#ifndef ONLINE_JUDGE
	freopen("code.in","r",stdin);
	freopen("code.out","w",stdout);
#endif
	cin>>_;
	while(_--){
		cin>>n>>m,T.build(1,1,n);
		for(int i=1;i<=n;i++)  cin>>w[i]>>c[i];
		for(int i=1;i<=n;i++)  e[i].clear(),rev[i].clear();
		for(int i=1;i<=m;i++){
			cin>>u[i]>>v[i];
			e[u[i]].push_back(v[i]),rev[v[i]].push_back(u[i]);
		}
		cin>>k>>t;topo();rtopo();
		for(int i=1;i<=n;i++){
			for(auto it:e[i]){
				if(dfn[i]+1>dfn[it]-1)  continue;
				PLL now={-INF,0};
				for(int j=0;j<k;j++){
					int v=(t-j+k)%k;
					now+={dp[i][j].fi+rdp[it][v].fi,dp[i][j].se*rdp[it][v].se%mod};
				}
				T.change(1,1,n,dfn[i]+1,dfn[it]-1,now);
			}
		}
		if(dfn[1]>1)  T.change(1,1,n,1,dfn[1]-1,dp[n][t]);
		if(dfn[n]<n)  T.change(1,1,n,dfn[n]+1,n,dp[n][t]);
		for(int i=1;i<=n;i++){
			PLL ans=T.query(1,1,n,dfn[i]);
			if(ans.fi<0)	cout<<"-1\n";
			else	cout<<ans.fi<<" "<<ans.se<<"\n";
		}
	}
}
```
