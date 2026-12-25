考虑计算整个图的。

对于一对点对 $(i,j)$，最多有给 $h$ 函数有 $1$ 的贡献，不妨设 $i<j$。

考虑何时才会有贡献，不难发现经过当且仅当在 $i\leq u,v\leq n$ 之间的边 $i,j$ 可以互相到达时才能有贡献。这样就可以 $O(n^3)$ 计算全局的。

需要对每个边集后缀计算答案。维护 $i,j$ 在运用目前的边能到达情况下最小边的最大值，维护之后后缀和计算即可。复杂度 $O(n^3+m)$。

```cpp
#include <bits/stdc++.h>
#define max(i,j) ((i>j)?i:j)
#define min(i,j) ((i<j)?i:j)
using namespace std;
int f[1005][1005],ans[1000005];
signed main(){
    ios::sync_with_stdio(false);
	memset(f,-1,sizeof(f));
	int n,m; cin>>n>>m;
	for(int i=1;i<=n;i++) f[i][i]=m+1;
	for(int i=1;i<=m;i++){
		int u,v; cin>>u>>v;
		f[u][v]=i;
	}
	for(int i=n;i>=1;i--){
		for(int j=1;j<=n;j++){
			for(int k=1;k<=n;k++){
				f[j][k]=max(f[j][k],min(f[j][i],f[i][k]));
			}
		}
		for(int j=i;j<=n;j++){
			int p=min(f[i][j],f[j][i]);
			if(p>=1){
				ans[p-1]++;
			}
		}
	}
	for(int i=m;i>=0;i--) ans[i]+=ans[i+1];
	for(int i=0;i<=m;i++) cout<<ans[i]<<" ";
	return 0;
}

```
