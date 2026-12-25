## solution

树上区间 dp。

我们希望将尽可能大的 $a$ 值分配到最后的直径上，所以考虑钦定链，然后向左右拓展，作为最后的直径，这很像序列上的区间 dp。

设 $f(l,r,k,0/1,0/1)$，表示钦定链 $(l,r)$，将分配 $a_k$，左右端点是否加入到链中的答案。

分别向钦定链外转移、在钦定链左右拓展转移：
* 向链外转移时，要判断剩下的分配次数是否有剩余，维护子树大小判断即可。
* 左右拓展，枚举端点的儿子，若儿子到另一端点的距离更大，说明该儿子可作为新端点。还要特判处理左右端点不能拓展的情况。

实现方面，预处理子树大小、Floyd 求两点距离，额外判一下 $n=1$，就做完了。

## code

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
#define N 155
int T, n, a[N], f[N][N][N][2][2], sz[N], d[N][N];
vector<int> e[N];
void dfs1 (int u, int fa) {
	sz[u]=1;
	for (int v:e[u]) if (v!=fa)
		dfs1(v, u), sz[u]+=sz[v];
}
int dfs (int l, int r, int k, int i, int j) {
	if (f[l][r][k][i][j]>-1) return f[l][r][k][i][j];
	int ans=0; 
	if (k-1<n-(!i)*sz[l]-(!j)*sz[r]) 
		ans=max(ans, dfs(l, r, k+1, i, j));
	if (!i) {
	    ans=max(ans, dfs(l, r, k+1, 1, j)+a[k]);
	    for (int v:e[l]) if (d[v][r]>=d[l][r])
	    	ans=max(ans, dfs(v, r, k+1, 0, j)+a[k]);
	}
    if (!j) { 	
		ans=max(ans, dfs(l, r, k+1, i, 1)+a[k]);
		for (int v:e[r]) if (d[v][l]>=d[l][r])
	    	ans=max(ans, dfs(l, v, k+1, i, 0)+a[k]);
	}
	return f[l][r][k][i][j]=ans;
}
int sol () {
	cin >> n;
	for (int i=1; i<=n; ++i)
		cin >> a[i];
	memset(d, 0x3f, sizeof d);
	for (int i=1; i<=n+1; ++i)
		d[i][i]=0, e[i].clear();
	for (int i=1, u, v; i<=n; ++i)
		cin >> u >> v,
		d[u][v]=d[v][u]=1,
		e[u].push_back(v),
		e[v].push_back(u);
	if (n==1) return a[1];
	for (int l=1; l<=n+1; ++l)
		for (int r=1; r<=n+1; ++r)
			for (int k=1; k<=n+1; ++k)
				f[l][r][k][0][0]=f[l][r][k][0][1]=
				f[l][r][k][1][0]=f[l][r][k][1][1]=-1;
	for (int k=1; k<=n+1; ++k)
		for (int i=1; i<=n+1; ++i)
			for (int j=1; j<=n+1; ++j)
				d[i][j]=min(d[i][j], d[i][k]+d[k][j]); 
	int ans=-1;
	for (int i=1; i<=n+1; ++i) {
		dfs1(i, 0);
		for (int l:e[i]) for (int r:e[i])
		if (l!=r) ans=max(ans, dfs(l, r, 1, 0, 0));
	}
	return ans;
}
signed main() {
	cin >> T; while (T--) cout<<sol()<< '\n';
	return 0;
}
```
