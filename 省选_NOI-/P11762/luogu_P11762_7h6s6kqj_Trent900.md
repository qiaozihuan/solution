# P11762
学完欧拉路径的练习题。

注意到 $k$ 数据范围：不难想到可以跑个生成树。然后每一个边遍历一次，然后遍历过程中只保留树边。但是如果原图不存在欧拉回路怎么办？

注意到 $k$ 除了原边数量外，还有 $n$ 的冗余。以此为突破口，我们想办法往图里加边，等效于重复走一条边多次，从而使图变成欧拉图。

如果从一个度数为奇数的点向外连边，那么连的边可能会影响到另外的点，使其度数变为奇数。这是一个搜索的过程，可以在 DFS 跑生成树时顺带解决。不难证明，最后一定可以通过连接不多于 $n$ 条边使原图变成欧拉图。

最后从起点开始跑一遍欧拉回路，顺带记录边的序号。在预处理时将每条边走多少次记录下来，最后输出栈内元素时，如果一条边次数用完并且这条边是非树边的话，那么删掉，否则不删。
::::::success[代码]
::::info[注意]
一边使用 auto 遍历一边插边是未定义行为，会 RE：
```cpp
void dfs(int u,int fa,int id){
	vis[u]=1;
	for(auto v:g[u]){
		if(v.second<=org&&vis[v.first]==0) del[v.second]=1,dfs(v.first,u,v.second);
	}
	if(d[u]%2==1){
		g[u].push_back({fa,++m});
		g[fa].push_back({u,m});
		d[u]++; d[fa]++; num[m]=id; cnt[id]++;
	}
}
```
::::
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
/*
FACE THE FEAR, MAKE THE FUTURE.
P11762 [IAMOI R1]
*/

const int N=1e3+7;
const int M=N*N/2;
int n,m,k,s,vis[N],x[M],y[M],idx[N],d[N],cnt[M],num[M+N],usd[N+M],del[M],org;
vector<pair<int,int>> g[N];

void dfs(int u,int fa,int id){
	vis[u]=1;
	int sz=g[u].size();
	for(int i=0;i<sz;i++){
		pair<int,int> v=g[u][i];
		if(v.second<=org&&vis[v.first]==0) del[v.second]=1,dfs(v.first,u,v.second);
	}
	if(d[u]%2==1){
		g[u].push_back({fa,++m});
		g[fa].push_back({u,m});
		d[u]++; d[fa]++; num[m]=id; cnt[id]++;
	}
}

void pre(){
	cin>>n>>m>>k>>s; org=m;
	for(int i=1;i<=m;i++){
		cin>>x[i]>>y[i];
		g[x[i]].push_back({y[i],i});
		g[y[i]].push_back({x[i],i});
		d[x[i]]++; d[y[i]]++; num[i]=i; cnt[i]++;
	}
	dfs(1,0,0);
}

int stk[N+M],tp;

void find(int u,int pre_id){
	for(int i=idx[u]+1;i<g[u].size();i=++idx[u]){
		if(usd[g[u][i].second]==0) usd[g[u][i].second]=1,find(g[u][i].first,g[u][i].second);
	} stk[++tp]=pre_id;
}

void work(){
	memset(idx,-1,sizeof idx);
	find(s,0); tp--;
	cout<<tp<<"\n";
	while(tp){
		cout<<num[stk[tp]]<<" "<<((--cnt[num[stk[tp]]])>0||del[num[stk[tp]]])<<"\n",tp--;
	}
}

int main(){
	pre();
	work();
	return 0;
}
```
::::::
为数不多感觉挺有意思的题。
