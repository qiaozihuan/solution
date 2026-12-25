显然这个策略对于已经询问了 $S$ 这个集合，得到的答案是 $T$，选择的策略是固定的。所以我们记 $f_{S,T}$ 表示这个状态所有情况的询问次数的和，那么转移就是枚举 $i$ 表示接下来询问 $i$ 这个点，若记 $cnt_{S,T}$ 表示询问 $S$ 这个集合，得到 $T$ 的地铁线路个数，那么 $f_{S,T}\leftarrow f_{S\cup\{i\},T}+f_{S\cup\{i\},T\cup\{i\}}+cnt_{S,T}$。不难发现对于任意 $S$，$T$ 只有 $\mathcal O(m)$ 种，直接暴力转移即可。时间复杂度 $\mathcal O(2^nnm)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,k,x,s[55],p[55][270005],f[270005][55],pos[2][55];
vector<int>ve[270005];
signed main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		cin>>k;
		while(k--)cin>>x,s[i]^=1<<x;
		for(int j=1;j<(1<<n);j++)p[i][j]=p[i][j^(j&-j)]|((j&-j)&s[i]);
	}
	memset(f,0x3f,sizeof f);
	for(int i=(1<<n)-1;~i;i--){
		for(int j=1;j<=m;j++)ve[p[j][i]].emplace_back(j);
		for(int j=1;j<=m;j++)if(ve[p[j][i]][0]==j){
			if(ve[p[j][i]].size()==1){f[i][j]=0;continue;}
			for(int v:ve[p[j][i]])for(int k=0;k<n;k++){if(s[v]>>k&1)pos[1][k]=v;else pos[0][k]=v;}
			int x=ve[p[j][i]].size();
			for(int k=0;k<n;k++)if(!(i&(1<<k)))f[i][j]=min(f[i][j],(pos[0][k]?f[i^(1<<k)][pos[0][k]]:0)+(pos[1][k]?f[i^(1<<k)][pos[1][k]]:0)+x);
			for(int k=0;k<n;k++)pos[0][k]=pos[1][k]=0;
			for(int v:ve[p[j][i]])f[i][v]=f[i][j];
		}
		for(int j=1;j<=m;j++)ve[p[j][i]].clear();
	}
	if(f[0][1]>=1e18)cout<<"not possible\n",exit(0);
	printf("%.10lf",1.0*f[0][1]/m);
}
```
