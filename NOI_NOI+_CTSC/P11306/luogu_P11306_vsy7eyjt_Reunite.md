在线 $O(n\log n)$ 题解。先膜拜 ke。

考虑二叉搜索树的性质：中序遍历升序。所以考虑先拉出中序遍历，显然只需考虑相邻逆序的情况。如果有 $u,v$ 在中序遍历上相邻逆序，那么他们不能在同一个点的子树内，也就是 ban 掉了 $lca(u,v)$ 到根链上的所有点。现在我们提取出 $O(n)$ 个点，希望求出他们到根链的并。

有经典结论：若干个点到根链的并，等于把他们按照 $dfn$ 序升序排序，用 $\sum dep$ 减去两两相邻 $lca$ 的 $dep$ 和。这是方便用一个 set 维护的，但是这题里面，可能有不同的限制点对 $(u,v)$ 的 $lca$ 相同，因此不能直接做而要在每个点第一次被加入和最后一次被删除的时候统计贡献。

修改仅需动态修改 $O(1)$ 个信息，每次先撤销再加入贡献即可。为了方便使用了 map，复杂度 $O((n+m)\log n)$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <map>
using namespace std;

int n,m,t,tm,s;
int a[200005];
int b[200005];
int it[200005];
int ti[200005];
int lg[200005];
int dep[200005];
int dfn[200005];
int ch[200005][2];
int mi[20][200005];
map <pair <int,int>,int> mp;

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline int get(int x,int y){return dfn[x]<dfn[y]?x:y;}

inline void dfs(int u,int fa){
	if(!u) return ;
	dep[u]=dep[fa]+1;
	mi[0][dfn[u]=++tm]=fa;
	dfs(ch[u][0],u);
	t++;
	it[u]=t,ti[t]=u,b[t]=a[u];
	dfs(ch[u][1],u);
	return ;
}

inline int LCA(int u,int v){
	if(u==v) return u;
	if((u=dfn[u])>(v=dfn[v])) swap(u,v);
	int d=lg[v-u++];
	return get(mi[d][u],mi[d][v-(1<<d)+1]);
}

inline void add(int u){
	mp[{dfn[u],u}]++;
	if(mp[{dfn[u],u}]>1) return ;
	s+=dep[u];
	if(mp.size()==1) return ;
	auto it=mp.find({dfn[u],u});
	if(next(it)==mp.end()){
		s-=dep[LCA(u,(*prev(it)).first.second)];
		return ;
	}
	if(it==mp.begin()){
		s-=dep[LCA(u,(*next(it)).first.second)];
		return ;
	}
	int lf=(*prev(it)).first.second,rt=(*next(it)).first.second;
	s+=dep[LCA(lf,rt)];
	s-=dep[LCA(lf,u)]+dep[LCA(rt,u)];

	return ;
}

inline void del(int u){
	mp[{dfn[u],u}]--;
	if(mp[{dfn[u],u}]) return ;
	s-=dep[u];
	if(mp.size()==1){mp.clear();return ;}
	auto it=mp.find({dfn[u],u});
	if(next(it)==mp.end()){
		s+=dep[LCA(u,(*prev(it)).first.second)];
		mp.erase({dfn[u],u});
		return ;
	}
	if(it==mp.begin()){
		s+=dep[LCA(u,(*next(it)).first.second)];
		mp.erase({dfn[u],u});
		return ;
	}
	int lf=(*prev(it)).first.second,rt=(*next(it)).first.second;
	s-=dep[LCA(lf,rt)];
	s+=dep[LCA(lf,u)]+dep[LCA(rt,u)];
	mp.erase({dfn[u],u});

	return ;
}

int main(){
	in(n),in(m);
	for(int i=1;i<=n;i++) in(ch[i][0]),in(ch[i][1]);
	for(int i=1;i<=n;i++) in(a[i]);
	dfs(1,0);
	for(int i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
	for(int j=1;j<=lg[n];j++)
		for(int i=1;i+(1<<j)-1<=n;i++)
			mi[j][i]=get(mi[j-1][i],mi[j-1][i+(1<<(j-1))]);
	b[n+1]=2e9;
	for(int i=1;i<=n;i++) 
		if(a[i]>b[it[i]+1]){
			int x=LCA(i,ti[it[i]+1]);
			mp[{dfn[x],x}]++;
		}
	auto itt=mp.begin();
	while(itt!=mp.end()){
		s+=dep[(*itt).first.second];
		if(next(itt)!=mp.end())
			s-=dep[LCA((*itt).first.second,(*next(itt)).first.second)];
		itt++;
	}
	while(m--){
		int u,x;
		in(u),in(x);
		if(it[u]!=1&&a[u]<b[it[u]-1]) del(LCA(u,ti[it[u]-1]));
		if(it[u]!=n&&a[u]>b[it[u]+1]) del(LCA(u,ti[it[u]+1]));
		a[u]=x,b[it[u]]=x;
		if(it[u]!=1&&a[u]<b[it[u]-1]) add(LCA(u,ti[it[u]-1]));
		if(it[u]!=n&&a[u]>b[it[u]+1]) add(LCA(u,ti[it[u]+1]));
		printf("%d\n",n-s);
	}

	return 0;
}
```
