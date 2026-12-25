rngdle EP 大增。

不知道为什么 $\sqrt{\log}$ 被放过去了，给个严格 $\mathcal O(nm\min(n,m))$ 做法，~~虽然跑得不一定比前者快~~。

算是一道比较套路的题。

设

$$\begin{aligned}\text{ans}_u&=\sum\limits_{\text{LCA}(x,y)=u}(A(f(x,y))^2+Bf(x,y)+C)\\&=Am^2+Bm+C+\sum\limits_{x\not=y,\text{LCA}(x,y)=u}((\sum\limits_{i<j}2A[A(i,x,y)=A(j,x,y)])+(A+B)f(x,y)+C)\end{aligned}$$

常数项可以维护子树大小简单做，一次项可以直接启发式合并 $\mathcal O(nm\log n)$ 做，难点在于二次项。

由于 $nm\le10^5$，考虑根号分治。

- 当 $n<m$，直接枚举点对计算 $f(x,y)$，在其 LCA 处统计贡献，时间复杂度 $\mathcal O(n^2m)$。
- 当 $n\ge m$，我们枚举图对 $(i,j)$ 并分别统计贡献。对每个图维护一下并查集，那么 $x,y$ 在图 $z$ 上连通当且仅当它们在这张图上的连通块编号相同，即 $f_{z,x}=f_{z,y}$。按 dfs 序遍历所有点 $x$，将其加入集合 $(f_{i,x},f_{j,x})$ 中。对于每个集合，用计数排序/单调栈法建出虚树，单步容斥一下即可算出二次项贡献，使用 $\mathcal O(n\log n)-\mathcal O(1)$ LCA 可以做到时间复杂度 $\mathcal O(nm^2)$。

最后输出 $\prod\limits_{u=1}^n\text{ans}_u$ 即可。总时间复杂度 $\mathcal O(nm\min(n,m))$。

卡常技巧：在本题中 `cc_hash_table` 比 `gp_hash_table` 快。

以下代码由于滥用 STL 喜提最劣解。

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/hash_policy.hpp>
#include<ext/pb_ds/assoc_container.hpp>
#define int long long
#define mod 998244353
#define N 100005
using namespace std;
using namespace __gnu_pbds;
int n,m,a,b,c,x,y,i,j,k,A,B,C,r[N],sz[N],id[N],dfn[N],st[N][20];
stack<int>stk;
vector<int>u,v[N];
vector<pair<int,int> >e;
unordered_set<int>s[N];
cc_hash_table<int,int>f[N];
cc_hash_table<int,vector<int> >p;
cc_hash_table<int,cc_hash_table<int,int> >g[N];
int find(int x,int y){
	if(y==f[x][y])return y;
	return f[x][y]=find(x,f[x][y]);
}
void dfs(int x,int y){
	s[x]={x};
	r[x]=(m*m%mod*A+m*B+C)%mod;
	dfn[x]=++c;
	id[c]=x;
	st[c][0]=y;
	for(k=1;k<=m;k++)g[x][k][find(k,x)]=1;
	for(auto i:v[x]){
		if(i==y)continue;
		dfs(i,x);
		(r[x]+=s[i].size()*s[x].size()*2%mod*C)%=mod;
		if(s[i].size()>s[x].size()){
			s[x].swap(s[i]);
			g[x].swap(g[i]);
		}
		for(auto j:s[i])for(k=1;k<=m;k++)(r[x]+=g[x][k][find(k,j)]*2*(A+B))%=mod;
		for(auto j:s[i]){
			s[x].insert(j);
			for(k=1;k<=m;k++)g[x][k][find(k,j)]++;
		}
	}
}
int lca(int x,int y){
	if(x==y)return x;
	x=dfn[x];
	y=dfn[y];
	if(x>y)swap(x,y);
	int z=__lg(y-x++);
	if(dfn[st[x][z]]<dfn[st[y-(1<<z)+1][z]])return st[x][z];
	return st[y-(1<<z)+1][z];
}
void dfs2(int x){
	for(auto i:v[x]){
		dfs2(i);
		sz[x]+=sz[i];
		(r[x]+=mod-sz[i]*(sz[i]-1)%mod*A*2%mod)%=mod;
	}
	(r[x]+=sz[x]*(sz[x]-1)%mod*A*2)%=mod;
}
signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m>>A>>B>>C;
	A=(A%mod+mod)%mod;
	B=(B%mod+mod)%mod;
	C=(C%mod+mod)%mod;
	for(i=1;i<=m;i++){
		for(j=1;j<=n;j++)f[i][j]=j;
		cin>>k;
		while(k--){
			cin>>x>>y;
			if(find(i,x)!=find(i,y))f[i][find(i,x)]=find(i,y);
		}
	}
	for(i=n;--i;){
		cin>>x>>y;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	dfs(1,0);
	for(i=1;1<<i<=n;i++){
		for(j=1;j+(1<<i)-1<=n;j++){
			if(dfn[st[j][i-1]]<dfn[st[j+(1<<i-1)][i-1]])st[j][i]=st[j][i-1];
			else st[j][i]=st[j+(1<<i-1)][i-1];
		}
	}
	if(n<m<<2){
		for(i=1;i<=n;i++){
			for(j=i+1;j<=n;j++){
				a=0;
				for(k=1;k<=m;k++)if(find(k,i)==find(k,j))a++;
				(r[lca(i,j)]+=a*(a-1)%mod*A*2)%=mod;
			}
		}
	}else{
		for(i=1;i<=m;i++){
			for(j=i+1;j<=m;j++){
				p.clear();
				for(k=1;k<=n;k++)p[find(i,id[k])*n+find(j,id[k])].push_back(id[k]);
				for(auto k:p){
					u={1};
					for(auto l:k.second)u.push_back(l);
					u.erase(unique(u.begin(),u.end()),u.end());
					for(auto l:u)v[l].clear();
					while(!stk.empty())stk.pop();
					stk.push(1);
					e.clear();
					for(auto l:u){
						if(l==1)continue;
						a=lca(l,stk.top());
						while(stk.top()!=a){
							b=stk.top();
							stk.pop();
							if(dfn[stk.top()]<dfn[a])stk.push(a);
							e.emplace_back(stk.top(),b);
						}
						stk.push(l);
					}
					while(stk.top()!=1){
						a=stk.top();
						stk.pop();
						e.emplace_back(stk.top(),a);
					}
					sz[1]=0;
					v[1].clear();
					for(auto i:e){
						sz[i.first]=sz[i.second]=0;
						v[i.first].clear();
						v[i.second].clear();
					}
					for(auto i:k.second)sz[i]=1;
					for(auto i:e)v[i.first].push_back(i.second);
					dfs2(1);
				}
			}
		}
	}
	for(c=i=1;i<=n;i++)c=c*r[i]%mod;
	cout<<c;
}
```
