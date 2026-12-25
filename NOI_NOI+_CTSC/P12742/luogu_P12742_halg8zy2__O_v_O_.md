不是很难题，1h 过了。

记询问 $(x,y,z)$ 的答案为 $res_{i,j,k}$。

注意到我们能够处理出用 $k$ 步 $i\to j$ 可经过重复的 $i,j$ 的步数，记为 $f_{i,j,k}$。

考虑咋去掉重复了 $i,j$ 的贡献，首先考虑重复了 $j$，注意到路径是形如 $i\to\cdots\to j\to\cdots \to j$，我们不妨枚举 $i,j$ 后按 $j$ 第一次出现的位置容斥，那么我们记 $h_{i,j,k}$ 为 $i\to j$ 用了 $k$ 步，且 $j$ 是第一次到达的方案数，此部分要减去的贡献为 $\sum_{l=1}^{k-1} h_{i,j,l}f_{j,j,k-l}$。

然后考虑重复 $i$，由于重复了 $j$ 已经被去掉了，那么我们不妨按 $i$ 最后一次出现容斥，记 $g_{i,j,k}$ 为 $i\to i$ 且不经过 $j$ 用了 $k$ 步的方案数，那么减去的贡献为 $\sum_{l=1}^{k-1} g_{i,j,l}f_{i,j,k-l}$。

考虑 $g$，这个显然为 $g_{i,j,k}=f_{i,j,k}-\sum_{l=1}^{k-1} h_{i,j,l}f_{j,i,k-l}$，即枚举第一次到 $j$ 的时间并去掉贡献。

考虑 $h$，仿照 $res$ 的第一个转移可得 $g_{i,j,k}=f_{i,j,k}-\sum_{l=1}^{k-1} h_{i,j,l}f_{j,j,k-l}$。

记 $k=\max d$，时间复杂度为 $O(nmk+n^2k^2+q)$。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=105;
int n,m,mod,q;
int f[N][N][55],res[N][N][55],g[N][N][55],h[N][N][55];
vector<int> e[N];
/*
f[i][j][k] i->j k，i,j可重
res[i][j][k] i->j k，不可重
g[i][j][k] i->i k 不经过j，i可重
h[i][j][k] i->j k 第一次到j，i可重
*/

signed main(){
	freopen("messenger.in","r",stdin);
	freopen("messenger.out","w",stdout);
	ios::sync_with_stdio(0);cin.tie(0);
	cin>>n>>m>>mod;
	for(int i=1,u,v;i<=m;i++){
		cin>>u>>v;
		e[u].push_back(v);
	}
	for(int i=1;i<=n;i++){
		f[i][i][0]=1;
		for(int j=0;j<50;j++){
			for(int k=1;k<=n;k++){
				for(int l:e[k]){
					(f[i][l][j+1]+=f[i][k][j])%=mod;
				}
			}
		}
	}
	for(int k=1;k<=50;k++){
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++){
				res[i][j][k]=f[i][j][k];
				for(int l=1;l<k;l++){
					(res[i][j][k]-=1ll*h[i][j][l]*f[j][j][k-l]%mod)%=mod;
				}
				for(int l=1;l<k;l++){
					(res[i][j][k]-=1ll*g[i][j][l]*res[i][j][k-l]%mod)%=mod;
				}
				g[i][j][k]=f[i][i][k];
				for(int l=1;l<k;l++){
					(g[i][j][k]-=1ll*h[i][j][l]*f[j][i][k-l]%mod)%=mod;
				}
				h[i][j][k]=f[i][j][k];
				for(int l=1;l<k;l++){
					(h[i][j][k]-=1ll*h[i][j][l]*f[j][j][k-l]%mod)%=mod;
				}
			}
		}
	}
	cin>>q;
	while(q--){
		int x,y,z;cin>>x>>y>>z;
		cout<<(res[x][y][z]+mod)%mod<<'\n';
	}
	return 0;
}
```
