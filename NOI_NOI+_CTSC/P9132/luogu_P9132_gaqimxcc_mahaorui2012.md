# 思路

怎么写 $O(n\log n)$ 做法的人这么少。写一篇题解。

考虑贪心寻找性质。

发现两个连通块的距离一定不超过 $k$。因此，把距离小于等于 $k$ 的节点合并，虚树上就只有 $\frac{n}{k}$ 个点了，暴力 DP 就是 $O(n\log n)$ 的。

:::info[具体的 dp 式子]
设 $f_{i,0/1}$ 为 $i$ 子树内点选择完毕了，$i$ 被选或没被选，最小代价。转移记录子树内是否至少有一个点被选，来决定 $i$ 以及其他儿子，是新开了一个连通块还是复用连通块。
:::

考虑怎么合并距离小于等于 $k$ 的所有点。钦定路径经过某个边。这样只用保留边两侧距离最小点之间的连边合并即可。这样可以直接找出每个边在哪个时间处被合并。按秩合并一下邻边，复杂度 $O(n\log n)$。

# AC CODE

```c++
#include <iostream>
#include <algorithm>
#include <vector>
#define pii pair<int,int>
#define fs first
#define sc second
#define mkp make_pair
using namespace std;

const int N=200005,LOGN=20;

bool used[N];
vector<int> g[N];
vector<pii > ev[N];
vector<pii > vson[N];

int dfa[N],sz[N];
inline int find(const int& x){
	if(dfa[x]==x) return x;
	return dfa[x]=find(dfa[x]);
}
void merge(int a,int b){
	a=find(a);b=find(b);
	if(a==b) return ;
	if(sz[a]>sz[b]) swap(a,b);
	sz[b]+=sz[a];
	dfa[a]=b; 
	used[b]|=used[a];
	for(auto x:vson[a]){
		vson[b].push_back(x);
	}
}
void initdsu(int n){
	for(int i=1;i<=n;++i){
		dfa[i]=i;
		sz[i]=1;
	}
}

int k;
int depth[N],dfn[N],p;
int submin[N],outmin[N];
int fa[N][LOGN];
int dp[N][2];
void initlca(int n){
	for(int j=1;j<LOGN;++j){
		for(int i=1;i<=n;++i){
			fa[i][j]=fa[fa[i][j-1]][j-1];
		}
	}
}
int lca(int a,int b){
	if(depth[a]<depth[b]) swap(a,b);
	for(int j=LOGN-1;j>=0;--j){
		if(depth[fa[a][j]]>=depth[b]){
			a=fa[a][j];
		}
	}if(a==b) return a;
	for(int j=LOGN-1;j>=0;--j){
		if(fa[a][j]!=fa[b][j]){
			a=fa[a][j];
			b=fa[b][j];
		}
	}return fa[a][0];
}
bool dfncmp(const int& a,const int& b){
	return dfn[a]<dfn[b];
}
int getvtree(vector<int> v){
	int _vs=v.size();
	sort(v.begin(),v.end(),dfncmp);
	for(int i=0;i+1<_vs;++i){
		v.push_back(lca(v[i],v[i+1]));
	}
	sort(v.begin(),v.end(),dfncmp);
	v.erase(unique(v.begin(),v.end()),v.end());
	for(int i=0;i+1<v.size();++i){
		int cfa=lca(v[i],v[i+1]);
		vson[cfa].push_back({v[i+1],depth[v[i+1]]-depth[cfa]});
	}
	return v[0];
}

void predfs(int u,int cfa){
	fa[u][0]=cfa;
	depth[u]=depth[cfa]+1;
	dfn[u]=++p;
	for(auto x:g[u]){
		if(x==cfa) continue;
		predfs(x,u);
	}
}
void dfs(int u){
	submin[u]=(used[u]?0:1e9);
	for(auto& e:vson[u]){
		dfs(e.fs);
		submin[u]=min(submin[u],submin[e.fs]+e.sc);
	}
}
void dfs2(int u){
	int mn=(used[u]?0:1e9),mnid=0,mn2=(used[u]?0:1e9);
	for(auto& e:vson[u]){
		if(submin[e.fs]+e.sc<=mn){
			mn2=mn;
			mn=submin[e.fs]+e.sc;
			mnid=e.fs;
		}else if(submin[e.fs]+e.sc<=mn2){
			mn2=submin[e.fs]+e.sc;
		}
	}for(auto& e:vson[u]){
		if(e.fs==mnid){
			outmin[e.fs]=min(outmin[u],mn2)+e.sc;
		}else{
			outmin[e.fs]=min(outmin[u],mn)+e.sc;
		}ev[outmin[e.fs]+submin[e.fs]].push_back({u,e.fs});
		dfs2(e.fs);
	}
}
void getdp(int u){
	u=find(u);
	dp[u][0]=0;
	dp[u][1]=k+1;
	int p=vson[u].size();
	for(int i=0;i<p;++i){
		int& v=vson[u][i].fs;
		v=find(v);
		if(v==u){
			swap(vson[u][i--],vson[u][--p]);
		}
	}vson[u].erase(vson[u].begin()+p,vson[u].end()); 
	for(auto& e:vson[u]){
		getdp(e.fs);
		dp[u][0]+=min(dp[e.fs][0],dp[e.fs][1]);
		dp[u][1]+=min(dp[e.fs][0],min(dp[e.fs][1],dp[e.fs][1]+e.sc-1-k));
	}if(used[u]){
		dp[u][0]=1e9;
	}
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	
	int n;
	cin>>n;
	vector<int> usv;
	for(int i=1;i<=n;++i){
		char c;
		cin>>c;
		if(c=='1'){
			used[i]=true;
			usv.push_back(i);
		}
	}for(int i=1;i<n;++i){
		int u,v;
		cin>>u>>v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	
	predfs(1,0);
	initdsu(n);
	initlca(n);
	int rt=getvtree(usv);
	dfs(rt);
	outmin[rt]=1e9;
	dfs2(rt);
	
	int cans=0; 
	for(k=1;k<=n;++k){
		for(auto e:ev[k]){
			merge(e.fs,e.sc);
			cans+=max(depth[e.sc]-depth[e.fs],depth[e.fs]-depth[e.sc]);
		}
		getdp(rt);
		cout<<min(dp[find(rt)][0],dp[find(rt)][1])+cans<<'\n';
	}
	return 0;
}
```
