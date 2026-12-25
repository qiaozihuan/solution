长链剖分板子之一。

首先考虑 $dp_{i,j,0/1/2}$ 表示 $i$ 节点的子树中，深度为 $j$ 的所有点的总数、到根边权总和、两两之间的距离。

假设 $i$ 要合并一个子树 $v$，其间边权为 $w$，则：

$$dp_{i,j,0}+dp_{v,j,0}\to dp'_{i,j,0}$$
$$dp_{i,j,1}+dp_{v,j,1}\to dp'_{i,j,1}$$
$$dp_{i,j,2}+dp_{v,j,2}+(dp_{i,j,1}-dp_{i,j,0}\times dep_i)\times dp_{v,j,0}+(dp_{v,j,1}-dp_{v,j,0}\times dep_i)\times dp_{i,j,0}\to dp'_{i,j,2}$$

这样做是 $O(n^2)$ 的。

考虑[长链剖分](https://oi-wiki.org/graph/hld/#%E9%95%BF%E9%93%BE%E5%89%96%E5%88%86)优化，每次直接继承长链过来的答案。则总复杂度变为 $O(n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define lowbit(i) (i&(-i))
#define mid ((l+r)>>1)
using namespace std;
const int mod=1e9+7;
struct linker{
	signed top[2000005],lk[2000005],cnt;
	pair<signed,signed> num[2000005];
	void push_back(int a,pair<int,int> b){
		cnt++;
		lk[cnt]=top[a];
		top[a]=cnt;
		num[cnt]=b;
	}
}vc,qry;
int bel[1000005],dep[1000005],vdep[1000005],ext[1000005],tot,ans[1000005];
int hson[1000005],top[1000005],tqr;
int mp1[1000005],mp2[1000005],mp3[1000005];
void dfs(int now,int fa){
	dep[now]=dep[fa]+1;
	for(int i=vc.top[now];i;i=vc.lk[i]){
		auto v=vc.num[i];
		if(v.first==fa) continue;
		vdep[v.first]=vdep[now]+v.second;
		dfs(v.first,now);
		if(ext[v.first]>ext[now]){
			ext[now]=ext[v.first];
			hson[now]=v.first;
		}
	}
	ext[now]++;
}
void dfs2(int now,int fa){
	if(!bel[now]){
		bel[now]=++tot;
		top[now]=dep[now]-tqr;
		tqr+=ext[now];
	}
	top[hson[now]]=top[now];
	bel[hson[now]]=bel[now];
	for(int i=vc.top[now];i;i=vc.lk[i]){
		auto v=vc.num[i];
		if(v.first==fa||v.first==hson[now]) continue;
		dfs2(v.first,now);
	}
	if(hson[now]) dfs2(hson[now],now);
	for(int i=vc.top[now];i;i=vc.lk[i]){
		auto v=vc.num[i];
		if(v.first==fa||v.first==hson[now]) continue;
		for(int j=dep[v.first];j<=dep[now]+ext[v.first];j++){
			(mp3[j-top[now]]+=mp3[j-top[v.first]]+(mp2[j-top[now]]+mod-mp1[j-top[now]]*vdep[now]%mod)*mp1[j-top[v.first]]+(mp2[j-top[v.first]]+mod-mp1[j-top[v.first]]*vdep[now]%mod)*mp1[j-top[now]])%=mod;
			(mp2[j-top[now]]+=mp2[j-top[v.first]])%=mod;
			(mp1[j-top[now]]+=mp1[j-top[v.first]])%=mod;
		}
	}
	mp1[dep[now]-top[now]]=1;
	mp2[dep[now]-top[now]]=vdep[now]%mod;
	for(int i=qry.top[now];i;i=qry.lk[i]){
		auto v=qry.num[i];
		if(v.first>=ext[now]) continue;
		ans[v.second]=mp3[dep[now]+v.first-top[now]];
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	int n,m; cin>>n>>m;
	for(int i=1;i<n;i++){
		int u,v,w; cin>>u>>v>>w;
		vc.push_back(u,make_pair(v,w));
		vc.push_back(v,make_pair(u,w));
	}
	for(int i=1;i<=m;i++){
		int u,k; cin>>u>>k;
		qry.push_back(u,make_pair(k,i));
	}
	dfs(1,0);
	dfs2(1,0);
	for(int i=1;i<=m;i++) cout<<ans[i]<<"\n";
	return 0;
}
```
