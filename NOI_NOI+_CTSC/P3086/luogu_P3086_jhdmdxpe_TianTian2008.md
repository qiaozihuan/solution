（感觉难度绿上位，顶多也就蓝，紫是真不至于）

先观察一下数据范围：$5\leq n\leq300$。那么时间复杂度在 $O(n^3)$ 左右，最多再挂一个 $\log$，那么时间复杂度高于这个的算法就可以直接放弃了。

对于这种一些点可以选、一些点不能选的图形问题，一般都是预处理然后合并计算之类的，这题也不例外。

首先可以发现，两个矩形之间互相影响的唯一限制是上面矩阵的长要被下面矩阵的长包含，于是我们想到枚举交界的行和下矩阵的长区间（当然，枚举上矩阵的长区间也行，但枚举下矩阵的长区间比较好实现些）然后再和合法上矩阵的答案合并。我们先枚举区间再枚举行，这样每次求最大下矩阵可以从当前行的下一行 $O(1)$ 转移过来，代码大概这样：

```cpp
for(int l=1;l<=n;++l)
	for(int r=l+1;r<=n;++r) {
		int las=0;// las 是当前这行能到达的最下的行编号
		for(int i=n;i>=1;--i) {
			if(a[i][l]=='*'||a[i][r]=='*') las=0;// 左右两边断了
			if(s[i][r]-s[i][l-1]!=0) continue;// 这行断了
			if(!las) las=i;
			else // 下矩阵最大面积为 (las-i-1)*(r-l-1)
		}
	}
```

注意现在这段枚举的代码时间复杂度已经 $O(n^3)$ 了，所以求上矩阵的答案应该要预处理做到 $O(1)$ 或者 $O(\log n)$ 查询。

具体来说，我们要预处理一个数组 $f_{i,l,r}$，表示一个矩阵的最大面积，满足这个矩阵的底边为 $i$，长区间被 $[l,r]$ 包含。直接算不好算，考虑一个弱化问题：求一个矩阵的最大面积，满足这个矩阵的底边为 $i$，长区间为 $[l,r]$ 包含。这个显然很好求，和上面枚举的代码差不多。用这个弱化问题的答案随便处理一下就可以得到 $f$ 了。

AC代码如下：

```cpp
#include <iostream>
#include <cstdio>
using namespace std;
int n,s[310][310],f[310][310][310],ans;
char a[310][310];
int main() {
	scanf("%d",&n);
	for(int i=1;i<=n;++i) scanf("%s",a[i]+1);
	for(int i=1;i<=n;++i)
		for(int j=1;j<=n;++j) s[i][j]=s[i][j-1]+(a[i][j]=='*');
	for(int l=1;l<=n;++l)
		for(int r=l+1;r<=n;++r) {
			int las=0;
			for(int i=1;i<=n;++i) {
				if(a[i][l]=='*'||a[i][r]=='*') las=0;
				if(s[i][r]-s[i][l-1]!=0) continue;
				if(!las) las=i;
				else f[i][l][r]=(i-las-1)*(r-l-1);
			}
		}
	for(int i=1;i<=n;++i) {
		for(int r=1;r<=n;++r)
			for(int l=r-1;l>=1;--l) f[i][l][r]=max(f[i][l+1][r],f[i][l][r]);
		for(int l=1;l<=n;++l)
			for(int r=l+1;r<=n;++r) f[i][l][r]=max(f[i][l][r-1],f[i][l][r]);
	}
	for(int l=1;l<=n;++l)
		for(int r=l+1;r<=n;++r) {
			int las=0;
			for(int i=n;i>=1;--i) {
				if(a[i][l]=='*'||a[i][r]=='*') las=0;
				if(s[i][r]-s[i][l-1]!=0) continue;
				if(!las) las=i;
				else ans=max(ans,(las-i-1)*(r-l-1)*f[i][l][r]);
			}
		}
	if(!ans) puts("-1");
	else printf("%d",ans);
	return 0;
} 
```
