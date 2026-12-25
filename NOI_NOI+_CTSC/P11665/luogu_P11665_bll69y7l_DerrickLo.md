先考虑暴力。暴力就是 $f'_{i,j}$ 表示选了第 $i$ 个数，然后现在 $B_i$ 所构成的集合是 $j$ 是否可行，时间复杂度 $\mathcal O(n2^V)$。

然后考虑换一种 dp 形式，记 $f_j$ 表示最大的 $i$ 使得 $f'_{i,j}=1$，然后答案就是所有 $f_i\ge n-1$ 的最小 $\operatorname{popcount}(i)$。考虑如何转移，转移就是对于一个集合 $S$，如果加入一个数 $j$：

- 若存在一个最大的 $k$，使得 $k\in S$ 且 $k\le j$，那么删掉 $k$，加入 $j$。

- 否则就直接加入 $j$。

我们可以 $\mathcal O(nV)$ 地预处理出 $g_{i,j}$ 表示集合 $i$ 加入 $j$ 会变成什么集合，然后再由 $f_i$ 转移到 $f_{g_{i,j}}$，但是还会出现 $g_{i,j}=f_i$ 的情况，也就是 $f_i$ 自己更新，那么就需要找到最小的 $k$ 使得 $a_{k}\notin i,a_{k+1}\notin i$，这个如果暴力维护 $h_{i,a,b}$ 是 $\mathcal O(nV^2)$ 的，但是如果先找到第一个 $a$，再找到第一个相邻的 $b$ 我们就会发现这是 $\mathcal O(nV)$ 的，可以通过。

时间复杂度 $\mathcal O(nV+2^VV^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,a[5000005],lst[5000005][22],lst2[5000005][22],ll[25],l[25][25],f[2200005],g[2200005][22],ans=1e9,b[25];
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i],a[i]--;
	memset(ll,0x3f,sizeof ll),memset(l,0x3f,sizeof l);
	for(int i=n;~i;i--){
		for(int j=0;j<21;j++)lst[i][j]=ll[j];
		ll[a[i]]=i;
	}
	for(int i=n;~i;i--){
		if(i>0&&i<n)l[a[i]][a[i+1]]=i;
		for(int j=0;j<21;j++)lst2[i][j]=l[a[i]][j];
	}
	for(int i=0;i<(1<<21);i++){
		int cnt=0,p=0;
		for(int j=0;j<21;j++)if(i&(1<<j))b[++cnt]=j;
		for(int j=0;j<21;j++){
			while(p<cnt&&b[p+1]<=j)p++;
			if(p==0)g[i][j]=i^(1<<j);
			else g[i][j]=i^(1<<b[p])^(1<<j);
		}
	}
	memset(f,-0x3f,sizeof f),f[0]=0;
	for(int i=0;i<(1<<21);i++)if(f[i]>=0){
		int minx=n;
		for(int j=0;j<21;j++)if(!(i&(1<<j)))for(int k=0;k<21;k++)if(!(i&(1<<k))){
			int p=lst[f[i]][j];
			if(p<=1e9)minx=min(minx,lst2[p][k]-1);
		}
		f[i]=minx;
		for(int j=0;j<21;j++)if(g[i][j]!=i){
			if(lst[f[i]][j]-f[i]<=2){
				f[g[i][j]]=max(f[g[i][j]],lst[f[i]][j]);
			}
		}
	}
	for(int i=0;i<(1<<21);i++)if(f[i]>=n-1)ans=min(ans,(int)__builtin_popcount(i));
	cout<<ans;
	return 0; 
}
```
