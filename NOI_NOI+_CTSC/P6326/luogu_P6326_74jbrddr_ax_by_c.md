这个显然是多重背包，至少买一个相当于提前买一个然后再 DP。

我一开始读题读成链了，那么就不难想到用点分治快速统计贡献，每次统计所有包含重心的连通块的贡献。

那么就是一个树上多重背包，使用单调队列优化，直接暴力合并应该是 $O(nm^2)$ 的。

考虑设计一种不需要合并的状态，只能是放到序列上去做。

思考确定了选的点后遍历这些点的一种方法：若当前点选则进入第一个儿子，否则跳过整个子树。

于是变成了一个序列上的 DP，时间复杂度 $O(nm)$。（其实写起来还是 dfs 序方便）

总时间复杂度 $O(nm\log n)$。

本题启示我们看到树上问题考虑链，看到很多难以计算的东西考虑分治，从解法的不足和可能的优化方向去思考。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace ax_by_c{
typedef pair<int,int> pii;
const int N=505;
const int M=4005;
int n,m,ans;
int v[N],w[N],s[N];
vector<int>g[N];
bitset<N>rem;
int rt,asz,sz[N];
int dfa[N],Tim;
void ddfs(int u,int fa){
	dfa[++Tim]=u;
	sz[u]=1;
	int mx=0;
	for(auto v:g[u]){
		if(v==fa||rem[v])continue;
		ddfs(v,u);
		sz[u]+=sz[v];
		mx=max(mx,sz[v]);
	}
	mx=max(mx,asz-sz[u]);
	if(mx*2<=asz)rt=u;
}
int f[N][M],h[M];
deque<pii>dq;
void add(int *f,int v,int w,int s){
	for(int i=m;i>=w;i--)f[i]=f[i-w]+v;
	for(int i=w-1;i>=0;i--)f[i]=0;
	s--;
	for(int i=0;i<=m;i++)h[i]=0;
	for(int c=0;c<w;c++){
		while(dq.size())dq.pop_front();
		for(int i=c,j=0;i<=m;i+=w,j++){
			pii tmp={f[i]-v*j,i};
			while(dq.size()&&dq.back().first<=tmp.first)dq.pop_back();
			while(dq.size()&&dq.front().second<i-s*w)dq.pop_front();
			dq.push_back(tmp);
			h[i]=max(h[i],f[dq.front().second]+(i-dq.front().second)/w*v);
		}
	}
	for(int i=0;i<=m;i++)f[i]=max(f[i],h[i]);
}
void dfz(int u,int sz_){
	asz=sz_;
	Tim=0;ddfs(u,0);
	Tim=0;ddfs(rt,0);
	for(int i=1;i<=Tim+1;i++){
		for(int j=0;j<=m;j++)f[i][j]=0;
	}
	for(int i=Tim;i>=1;i--){
		for(int j=0;j<=m;j++)f[i][j]=f[i+1][j];
		add(f[i],v[dfa[i]],w[dfa[i]],s[dfa[i]]);
		for(int j=0;j<=m;j++)f[i][j]=max(f[i][j],f[i+sz[dfa[i]]][j]);
	}
	ans=max(ans,f[1][m]);
	rem[rt]=1;
	for(auto v:g[rt]){
		if(!rem[v])dfz(v,sz[v]);
	}
}
void slv(){
	scanf("%d %d",&n,&m);ans=0;
	for(int i=1;i<=n;i++){
		g[i].clear();
		rem[i]=0;
	}
	for(int i=1;i<=n;i++)scanf("%d",&v[i]);
	for(int i=1;i<=n;i++)scanf("%d",&w[i]);
	for(int i=1;i<=n;i++)scanf("%d",&s[i]);
	for(int i=1,x,y;i<n;i++){
		scanf("%d %d",&x,&y);
		g[x].push_back(y);
		g[y].push_back(x);
	}
	dfz(1,n);
	printf("%d\n",ans);
}
void main(){
	int T;
	scanf("%d",&T);
	while(T--)slv();
}
}
int main(){
	ax_by_c::main();
	return 0;
}
```
