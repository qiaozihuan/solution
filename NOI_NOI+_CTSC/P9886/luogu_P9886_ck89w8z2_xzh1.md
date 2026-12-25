发现删掉一个边双里的边对答案没有影响，于是先边双缩点，变成一个森林。

对于森林里每个树，维护树上某个点的子树的贡献以及割掉子树后补集的贡献，然后树上启发式合并即可。

这里不需要提前预处理叶子，你只需要维护全局，然后从上往下搜索，递归回来以后只保留挖掉儿子子树的整个集合，如果是轻儿子就再递归一次子树复原成全集，如果是重儿子就保留，然后重新递归轻儿子去挖掉子树，于是就得到了挖掉当前点子树的集合就对了（这跟我之前的写法不一样，所以记录一下）。

我们用 set 维护即可，时间复杂度 $O(n\log^2 n)$。

代码在调，过会放。

update：2026/11/23，11:44：调完了，清空写错了。

代码有点长。

```cpp
#include <bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;
constexpr int N=1e5+5;
int T,n,m,a[N],ans,E[N];vector<pii> G[N];

int dfn[N],low[N],dcc[N],idx,tot;
stack<int> st;vector<int> DCC[N];
vector<pii> g[N];

int son[N],siz[N],sonid[N];

int Max,submax,outmax,Tag; map<int,int> sub,out;
int subcnt[N],outcnt[N],subtag[N],outtag[N];
set<int> prt;  bool vis[N];

void Clear(){
	idx=tot=ans=Tag=submax=outmax=0;
	for(int i=1;i<=n;i++)
		G[i].clear(),g[i].clear(),DCC[i].clear(),vis[i]=false,
		dfn[i]=low[i]=siz[i]=son[i]=sonid[i]=subcnt[i]=outcnt[i]=0;
	for(int i=1;i<=m;i++)
		E[i]=0;
	return;
}//清空

void tarjan(int u,int in){
	dfn[u]=low[u]=++idx,st.push(u);
	for(auto [v,id]:G[u]) if(id!=(in^1)){
		if(!dfn[v])
			tarjan(v,id),low[u]=min(low[u],low[v]);
		else
			low[u]=min(low[u],dfn[v]);
	}
	if(dfn[u]==low[u]){
		tot++; int v;
		do{
			v=st.top(); st.pop();
			DCC[dcc[v]=tot].push_back(v);
		}while(u!=v);
	}
	return;
}//缩点

void add(int v){
	for(auto i:DCC[v]){
		int cur;
		if(!sub.count(a[i]))
			sub[a[i]]=1,subcnt[1]++;
		else
			subcnt[sub[a[i]]++]--,subcnt[sub[a[i]]]++;
		cur=out[a[i]]-1,out.erase(a[i]),out[a[i]]=cur;
		outcnt[cur+1]--,outcnt[cur]++;
		if(!outcnt[cur+1] && outmax==cur+1)
			outmax=cur;
		if(!out[a[i]])
			out.erase(a[i]);
		submax=max(submax,sub[a[i]]);
	}
	prt.insert(v);
	return;
}//加点

void del(int v){
	for(auto i:DCC[v]){
		int cur;
		if(!out.count(a[i]))
			out[a[i]]=1,outcnt[1]++;
		else
			outcnt[out[a[i]]++]--,outcnt[out[a[i]]]++;
		cur=sub[a[i]]-1,sub.erase(a[i]),sub[a[i]]=cur;
		subcnt[cur+1]--,subcnt[cur]++;
		if(!subcnt[cur+1] && submax==cur+1)
			submax=cur;
		if(!sub[a[i]])
			sub.erase(a[i]);
		outmax=max(outmax,out[a[i]]);
	}
	prt.erase(v);
	return;
}//删点

void add(int u,int fa){
	add(u);
	for(auto [v,id]:g[u])
		if(v!=fa) add(v,u);
  return;
}//子树加点

void dfs1(int u,int fa){
	vis[u]=true;
	for(auto i:DCC[u]){
		if(outtag[a[i]]!=Tag)
			out[a[i]]=0,outtag[a[i]]=Tag;
		outmax=Max=max(Max,++out[a[i]]);
	}
	siz[u]=1;
	for(auto [v,id]:g[u]) if(v!=fa){
		dfs1(v,u),siz[u]+=siz[v];
		if(siz[v]>siz[son[u]])
			son[u]=v,sonid[u]=id;
	}
	return;
}//预处理

void dfs2(int u,int fa){
	for(auto [v,id]:g[u]) if(v!=fa && v!=son[u]){
		dfs2(v,u),E[id]+=submax+outmax-Max;
		vector<int> tmp(prt.begin(),prt.end());
		for(auto i:tmp)
			del(i);
	}
	if(son[u])
		dfs2(son[u],u),E[sonid[u]]+=submax+outmax-Max;
	add(u);
	for(auto [v,id]:g[u])
		if(v!=fa && v!=son[u])
			add(v,u);
	return;
}//dsu on tree

void solve(){
	Clear(),cin >> n >> m;
	for(int i=1;i<=n;i++) cin >> a[i];
	for(int i=1,u,v;i<=m;i++)
		cin >> u >> v,
		G[u].push_back({v,i<<1}),
		G[v].push_back({u,i<<1|1});
	for(int i=1;i<=n;i++)
		if(!dfn[i]) tarjan(i,0);
	for(int i=1;i<=n;i++) for(auto [j,id]:G[i]) if(i<j) if(dcc[i]!=dcc[j])
		g[dcc[i]].push_back({dcc[j],id>>1}),g[dcc[j]].push_back({dcc[i],id>>1});//建树
	for(int i=1;i<=tot;i++) if(!vis[i]){
		for(auto [j,id]:sub)
			subcnt[id]=0;
		for(auto [j,id]:out)
			outcnt[id]=0;
		sub.clear(),out.clear(),prt.clear();
		submax=outmax=0,Max=0,Tag=i,dfs1(i,0);
		for(auto [i,j]:out)
			outcnt[j]++;
		dfs2(i,0),ans+=Max;
	}
	for(int i=1;i<=m;i++)
		cout << ans+E[i] << (i!=m ? " " : "\n");
	return;
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> T; while(T--) solve();
	return 0;
}
