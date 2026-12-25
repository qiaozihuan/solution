:::epigraph[——DDX]
我感觉南京ICPC真有点东西
:::
发现层与层之间是独立的，于是可以分开做。\
下面 $height_i$ 代表 $i$ 的高度（也就是 $1$ 到 $i$ 的距离加一），$dep_i$ 代表 $i$ 的子树的深度

考虑 $F_{i,j}$ 代表将在子树 $i$ 内的第 $j$ 层全部染黑的最小代价，则有
$$F_{i,j}=\min(\sum\limits_{v\in son_u}{F_{v,j}},\min\limits_{k\in[j-height_i,j-1]}{a_k})$$
发现 $j\in[height_i,height_i+dep_i)$，范围大小只跟 $dep$ 有关，于是很明显可以长链剖分，$\min a_k$ 直接用 $\operatorname{ST}$ 表维护，于是就做完了。

复杂度瓶颈在于 $\operatorname{ST}$ 表的预处理，$\mathcal{O}(n\log n)$。
:::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+10;
typedef long long ll;
int n,dep[N],son[N],top[N],cnt;
ll mem[N],*f[N],ans,a[N],st[N][22],low[N],height[N];
vector<int>g[N];
void init(int u,int p){
	height[u]=height[p]+1;
	dep[u]=1;
	for(int v:g[u])if(v-p){
		init(v,u);
		if(dep[v]>=dep[u])
			son[u]=v,dep[u]=dep[v]+1;
	}
}
ll rmq(int l,int r){
	return min(st[l+(1<<low[r-l+1])-1][low[r-l+1]],st[r][low[r-l+1]]);
}
void dfs(int u,int p){
	f[u]=mem+(++cnt)-height[u];
	f[u][height[u]]=rmq(0,height[u]-1);
	if(!son[u])
		return ;
	dfs(son[u],u);
	for(int v:g[u])if(v-p&&v-son[u]){
		dfs(v,u);
		for(int h=height[v];h<height[v]+dep[v];h++)
			f[u][h]=min(f[u][h]+f[v][h],rmq(h-height[u],h-1));
	}
}
void solve(){
	ans=cnt=0;
	cin>>n;
	for(int i=1;i<=n;i++)
		cin>>a[i-1],st[i-1][0]=a[i-1],vector<int>().swap(g[i]),top[i]=son[i]=mem[i]=0;
	for(int i=1;i<=20;i++)
		for(int j=(1<<i)-1;j<=n;j++)
			st[j][i]=min(st[j][i-1],st[j-(1<<i-1)][i-1]);
	for(int i=1,u,v;i<n;i++)
		cin>>u>>v,g[u].push_back(v),g[v].push_back(u);
	init(1,0);dfs(1,0);
	for(int i=1;i<=dep[1];i++)
		ans+=f[1][i];
	cout<<ans<<'\n';
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	low[0]=-1;
	for(int i=1;i<N;i++)
		low[i]=low[i>>1]+1;
	int T;
	cin>>T;
	while(T--) solve();
	return 0;
}
```
:::
