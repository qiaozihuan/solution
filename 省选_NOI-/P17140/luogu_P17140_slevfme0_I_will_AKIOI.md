连边构成一棵树，转化一下可以变成图连通，且任意一个点最多被线段覆盖两次。因此把线段分为上下两部分，每次只在上面或者下面加入线段。

画图可以发现，假设已经加入的上下两部分的线段右端点分别为 $r_1,r_2$，且 $r_1\le r_2$，那么新加入的线段 $[l,r]$ 需要满足 $r_1<l_1\le r_2$ 才可以被加入。并且加入到上半部分。$r_1>r_2$ 同理。

因此，设 $f_{i,j,k}$ 表示加入到了左端点为 $i$ 的线段，$\max(r_1,r_2)=j$，加入了 $k$ 条线段的方案数。

转移就是枚举每一条线段 $[l,r]$ 尝试加入，且 $l=i$。有 $f_{i,j,k}\rightarrow f_{min(j,r)+1,max(j,r),k+1}$。$i$ 转移到 $min(j,r)+1$ 的原因是我们只记录了最大值，而最小值不知道，因此要在转移的时候直接转移到合法的位置。或者可以不选择线段，有 $f_{i,j,k}\rightarrow f_{i+1,j,k}$。

时间复杂度 $O(nmk)$，空间复杂度 $O(m^2k)$，空间刚好差一点，由于我发现我的做法不是很好滚动数组，但是观察到 $j\ge i-1$ 才能继续转移，因此 dp 只要记录一半的状态，这样就可以通过了。

```cpp
#include<bits/stdc++.h>
#include"segment.h"
#define mod 998244353
using namespace std;
void init(int c,int t){}
vector<int>segment(int n,int m,int k,vector<int>l,vector<int>r)
{
	int f[(m+5)*(m+5)/2][k+5],cnt=0,to[m+5][m+5];
	//to[i][j] 的作用是给原来的 f[i][j] 重新编号
	vector<int>v[m+5];
	for(int i=0;i<n;i++) v[l[i]].push_back(r[i]);
	for(int i=1;i<=m+1;i++) for(int j=i-1;j<=m;j++) to[i][j]=++cnt;
	for(int i=1;i<=cnt;i++) for(int j=0;j<=k+4;j++) f[i][j]=0;
	for(int i=1;i<=m+1;i++)
	{
		if(i>1) for(int j=i-1;j<=m;j++) for(int x=0;x<=k;x++) f[to[i][j]][x]=(f[to[i][j]][x]+f[to[i-1][j]][x])%mod;//不选线段
		for(int j=i;j<=m;j++)//选择线段
		{
			for(int x=0;x<=k;x++)
			{
				for(int p:v[i])
				{
					int l=min(p,j),r=max(p,j);
					f[to[l+1][r]][x+1]=(f[to[l+1][r]][x+1]+f[to[i][j]][x])%mod;
				}
			}
		}
		for(int j=0;j<v[i].size();j++)//一开始没有选线段，加入的时候要特判
		{
			f[to[i][v[i][j]]][1]=(f[to[i][v[i][j]]][1]+1)%mod;
			for(int k=j+1;k<v[i].size();k++)
			{
				int l=min(v[i][j],v[i][k]),r=max(v[i][j],v[i][k]);
				f[to[l+1][r]][2]=(f[to[l+1][r]][2]+1)%mod;
			}
		}
	}
	vector<int>res(k+1);
	for(int i=1;i<=k;i++) for(int j=1;j<=m;j++) res[i]=(res[i]+f[to[j+1][j]][i])%mod;
	return res;
}
```
