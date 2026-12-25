前言：[这也行？！！？](https://www.luogu.com.cn/article/yfjwaqf3)

## 做法

我们发现相邻两列的 LCS 可以通过一次操作消去，并且显然 $n$ 列有同样结论。设第 $i$ 列和第 $i+1$ 列的 LCS 长度为 $L_i$，则答案为 $n^2-\sum \limits _{i=1} ^{n-1} L_i$。

所以这很显然是一道考察求 LCS 的题目，我们使用 dp 解决。

## 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1e3+10;
int n,a[N][N],f[N][N];
int main()
{
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			scanf("%d",&a[i][j]);
	int ans=n*n;
	for(int i=2;i<=n;i++)
	{
		for(int j=1;j<=n;j++)
			for(int k=1;k<=n;k++)
			{
				if(a[j][i]==a[k][i-1])
					f[j][k]=max({f[j-1][k],f[j][k-1],f[j-1][k-1]+1});
				else f[j][k]=max(f[j-1][k],f[j][k-1]);
			}
		ans-=f[n][n];
	}
	printf("%d\n",ans);
	return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/301367191)

## 复杂度分析

时间复杂度 $O(n^3)$，空间复杂度 $O(n^2)$。

## 正解

如果只写这些肯定是过不了审的，接下来是正解。

发现这道题数据随机，每一列中每个元素的出现次数都是 $O(1)$ 的，这启示我们从[排列](https://www.luogu.com.cn/problem/P1439)出发考虑。

我们先把 $a$ 序列中每个元素的出现位置存下来，考虑对于 $b$ 序列中的每个元素，他可以匹配 $a$ 序列中这个元素出现的所有位置，所以我们把这些位置全部倒序插入 $b$ 序列，就可以完成这一匹配过程，最后求一个 LIS 就没了。复杂度不太会分析，见官解。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1e3+10;
int n,a[N][N];
vector<int> pos[N];
int main()
{
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			scanf("%d",&a[i][j]);
	int ans=n*n;
	for(int i=2;i<=n;i++)
	{
		for(int j=1;j<=n;j++) pos[j].clear();
		for(int j=1;j<=n;j++) pos[a[j][i-1]].push_back(j);
		for(int j=1;j<=n;j++) reverse(pos[j].begin(),pos[j].end());
		vector<int> v;
		for(int j=1;j<=n;j++)
			for(int k:pos[a[j][i]])
			{
				if(v.empty()||k>v.back()) v.push_back(k);
				else *lower_bound(v.begin(),v.end(),k)=k;
			}
		ans-=v.size();
	}
	printf("%d\n",ans);
	return 0;
}
```
