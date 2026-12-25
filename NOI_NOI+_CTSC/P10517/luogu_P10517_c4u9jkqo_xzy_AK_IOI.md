#### 思路分析

思路是简单的，因为问题关于点联通性，考虑建圆方树。

而答案为 $n$ 减去包含所有 $a_i=1$ 节点的最小连通块中的原点数量，因为不在这连通块中的均是 $a_i=0$ 的点且其对 $a_i=1$ 的点连通性不产生影响。


我们有一个结论，连通块中边数和为将 $a$ 按 $dfs$ 序排序后 $\sum len(a_i,a_{i+1}) + len(a_1,a_n)$ 除上 $2$，这里我们将点划到边上，点 $u$ 划到 $(u,fa_u)$ 上，这样我们就只会漏掉 $lca(a_1,a_n)$ 这个点了，特判即可。

而 $a$ 数列我们可以用一个集合 $s$ 维护，时间复杂度为 $\mathcal{O}(n \log n)$。

#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=4e5+40;
const int M=21;
const db inf=1e18;
const int mod=998244353;
const db eps=1e-6;
vector<int>e[N],T[N];
int n,m,q,a,b,num;
int cnt;
int st[N],top;
int dfn[N],low[N],td,tdfn[N];
int fa[N][M];
int sw[N];
bool col[N];
int dep[N];
multiset<int>s;
void tarjan(int u){
	td++;
	dfn[u]=low[u]=td;
	top++;
	st[top]=u;
	F(i,0,(int)e[u].size()-1){
		int v=e[u][i];
		if (!dfn[v]){
			tarjan(v);
			if (low[v]==dfn[u]){
				num++;
				while (st[top]!=v){
					T[num].pu(st[top]);
					T[st[top]].pu(num);
					top--;
				}
				T[num].pu(st[top]);
				T[st[top]].pu(num);
				top--;
				T[num].pu(u);
				T[u].pu(num);
			}
			low[u]=min(low[u],low[v]);
		}
		else low[u]=min(low[u],dfn[v]);
	}
}
void dfs(int u,int p){
	sw[u]=sw[p]+(u<=n);
	dep[u]=dep[p]+1;
	td++;
	dfn[u]=td;
	tdfn[td]=u;
	fa[u][0]=p;
	F(i,1,20) fa[u][i]=fa[fa[u][i-1]][i-1];
	F(i,0,(int)T[u].size()-1){
		int v=T[u][i];
		if (v==p) continue;
		dfs(v,u);
	}
}
int LCA(int x,int y){
    if (x==y) return x;
	if (dep[x]<dep[y]) swap(x,y);
	int delta=dep[x]-dep[y];
	R(i,20,0){
		if (delta>=(1<<i)){
			x=fa[x][i];
			delta-=(1<<i);
		}
	}
	if (x==y) return x;
	R(i,20,0){
		if (fa[x][i]!=fa[y][i]){
			x=fa[x][i],y=fa[y][i];
		}
	}
	return fa[x][0];
}
int len(int x,int y){
	return sw[x]+sw[y]-2*sw[LCA(x,y)];
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m>>q;
	num=n;
	F(i,1,m){
		cin>>a>>b;
		e[a].pu(b);
		e[b].pu(a);
	}
	tarjan(1);
	td=0;
	F(i,1,num) dfn[i]=0;
	dfs(1,0);
	int ans=0;
	while (q--){
		cin>>a;
		if (col[a]){
		 	int nxt=(dfn[a]==(*--s.end())?*s.begin():(*s.upper_bound(dfn[a])));
		 	int lst=(dfn[a]==(*s.begin())?*--s.end():(*--s.lower_bound(dfn[a])));
		 	ans-=len(tdfn[nxt],a);
 		 	ans-=len(tdfn[lst],a);
 		 	ans+=len(tdfn[nxt],tdfn[lst]);
 		 	s.erase(dfn[a]);
			col[a]=0;
		}
		else{
			s.insert(dfn[a]);
			int nxt=(dfn[a]==(*--s.end())?*s.begin():(*s.upper_bound(dfn[a])));
			int lst=(dfn[a]==(*s.begin())?*--s.end():(*--s.lower_bound(dfn[a])));
			ans+=len(tdfn[nxt],a);
			ans+=len(tdfn[lst],a);
			ans-=len(tdfn[nxt],tdfn[lst]);
			col[a]=1;
		}
		int op=0;
		if ((int)s.size()){
			op+=(LCA(tdfn[*s.begin()],tdfn[*--s.end()])<=n);
			cout<<n-(ans)/2-op<<"\n";
		}
		else cout<<n<<'\n';
	}
	return 0;
}
```
