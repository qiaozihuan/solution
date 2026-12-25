考虑对于一个确定的选出点的集合 $S$ 怎么计算选择首都的数量。

1. 选出了一个反链，所有被选点子树内的点都不能选。$siz_i-\sum_{j\in S,j\neq i}siz_j$。
2. 存在一个点是另一个的祖先，此时 $S$ 一定是一个点 $u$ 以及在它的一个儿子 $v$ 的子树里选一个反链，因为其它儿子有点就一定不满足。$siz_v-\sum_{j\in S,j\neq u,v}siz_j$

设 $f_{i,j}$ 表示在 $i$ 子树内选出一个反链的方案数。发现计算答案需要 $\sum siz$，记 $g_{i,j}$ 表示所有方案的 $\sum siz$ 之和。转移：$f_{u,i+j}=\sum f_{u,i}\times f_{v,j},g_{u,i+j}=\sum f_{u,i} g_{v,j}+f_{v,j} g_{u,i}$。

记 $res_i$ 表示 $i$ 时的答案，对于上面的两种情况：

1. $res_{i+1}=n\times f_{1,i}-g_{1,i}$
2. $res_{i+2}=\sum_{v\in son_u}siz_v\times f_{v,i}-g_{v,i}$。
::::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=3010,mod=1e9+7;
vector<int> e[N];
int f[N][N],g[N][N],tmp[N],siz[N],tmp1[N],n,fae[N];
void dfs(int u,int fa){
	siz[u]=f[u][0]=1,fae[u]=fa;
	for(auto v:e[u])if(v!=fa){
		dfs(v,u);
		for(int i=0;i<=siz[u]+siz[v];i++) tmp[i]=tmp1[i]=0;
		for(int i=0;i<=siz[u];i++){
			for(int j=0;j<=siz[v];j++)
				tmp[i+j]=(tmp[i+j]+f[u][i]*f[v][j])%mod,tmp1[i+j]=(tmp1[i+j]+f[u][i]*g[v][j]+f[v][j]*g[u][i])%mod;
		}for(int i=0;i<=siz[u]+siz[v];i++) f[u][i]=tmp[i],g[u][i]=tmp1[i];
		siz[u]+=siz[v]; 
	}f[u][1]=(f[u][1]+1)%mod,g[u][1]=(g[u][1]+siz[u])%mod;
}//f[i][j]:i子树选j个点成反链的方案数 g[i][j]:所有方案的siz之和的和
int res[N];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v;cin>>u>>v;
		e[u].push_back(v),e[v].push_back(u);
	}dfs(1,0);
	res[1]=n,res[2]=n*(n-1)%mod;
	for(int i=2;i<n;i++){
		res[i+1]=(res[i+1]+f[1][i]*n-g[1][i]+mod)%mod;
	}
	for(int i=1;i<=n;i++){
		for(auto v:e[i])if(v!=fae[i]){
			for(int j=1;j<=siz[v];j++){
				res[j+2]=(res[j+2]+f[v][j]*siz[v]-g[v][j]+mod)%mod;
			}
		}
	}for(int i=1;i<=n;i++)cout<<res[i]<<" ";
	return 0;
}
```
::::
