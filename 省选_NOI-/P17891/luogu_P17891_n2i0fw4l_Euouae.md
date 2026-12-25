题目给的关键提示是 $m \le 6$。

自然容易想到状压枚举最后大家都变成了哪个集合，进一步的，我们在所有合法的集合中一定选择已经出现次数最多的集合作为最终集合，所以考虑统计以 $u$ 为根时到所有叶子节点路径 $OR$ 状态为 $mask$ 的数量，发现不太好统计，所以考虑拆成两半，一个是子树内，一个子树外。

对于子树内的贡献，用树形 DP 可以很好解决，而对于子树外的，我们考虑换根 DP ，用 $u$ 除了 $v$ 子树之外的贡献去更新 $v$ 子树外的贡献，有点绕，详见代码实现。

时间复杂度 $O(n \cdot 2^m)$。

:::info[参考代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=2e5+5;
const int S=64;


int n,m,a[N],M;
int type[S];

bool isl[N];

vector<int> g[N];

int fn[N][S];
int fw[N][S];


void Dfs(int u,int fa){
	
	fn[u][a[u]] = fn[u][a[u]] + ( isl[u] ? 1 : 0 );
	
	
	for(int v:g[u]){
		if( v == fa ) continue;
		Dfs(v,u); 
		
		for(int mask=0;mask<M;mask++){
			if( fn[v][mask] )
				fn[u][mask | a[u]] += fn[v][mask];
		}
	}
	
}

void Hg(int u,int fa){
	
	for(int v:g[u]){
		if( v == fa ) continue;
		
		int R[M];
		for(int mask=0;mask<M;mask++)
			R[mask] = fn[u][mask] + fw[u][mask];
			
		for(int mask=0;mask<M;mask++)
			if( fn[v][mask] )
				R[mask | a[u]] -= fn[v][mask];
		
		for(int mask=0;mask<M;mask++)
			if( R[mask] )
				fw[v][mask | a[v]] += R[mask];
				
		Hg(v,u);
	}
	
	
	
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	
	cin>>n>>m;
	
	M = 1<<m;
	
	for(int i=1;i<=m;i++)
		type[i] = 1<<(i-1);

	for(int i=1;i<n;i++){
		
		int u,v;
		cin>>u>>v;
		g[u].push_back(v);
		g[v].push_back(u);
		
	}
	
	for(int i=1;i<=n;i++){
		int k;
		cin>>k;
		for(int j=1;j<=k;j++){
			int x;
			cin>>x;
			a[i] |= type[x];
		}
	}
	
	int lcnt = 0;
	int exc = 0;
	for(int i=1;i<=n;i++){
		int sz = g[i].size();
		isl[i] = ( sz == 1 ? 1 : 0 );
		if( isl[i] ) lcnt++;
		else exc |= a[i];
	}
	
	Dfs(1,0);
	Hg(1,0);
	
	for(int u=1;u<=n;u++){
		int ans = 0;
		int U = exc;
		int L = lcnt;
		
		if( isl[u] ){
			U |= a[u];
			L--;
		}
		
		int res = 0;
		for(int mask=0;mask<M;mask++){
			if( (mask & U) != U ) continue;
			int c = fn[u][mask] + fw[u][mask];
			if( isl[u] && mask == a[u] ) c--;
			res = max( res , c );
		}
		
		ans = L - res;
		cout<<ans<<' ';
		
	}
	
	return 0;
}
```
:::
