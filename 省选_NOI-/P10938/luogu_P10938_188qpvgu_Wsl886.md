#### 我的第一个题解！

### 题意
给定 DAG，问最多能选多少点，使任意两点间不连通。

### 分析

就是求 DAG 的最小路径重复点覆盖。

最小路径点覆盖（最小路径覆盖）就是总点数-最大匹配。

最小路径重复点覆盖：在最小路径覆盖问题的基础上，去掉互不相交。

最大匹配用匈牙利即可（~~我不会网络流 qwq~~）。

### 代码环节

#### 马蜂不好，大括号习惯换行，请谅解。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=210,M=30010;
int n,m;
bool g[N][N],st[N];
int match[N];
bool find(int x)
{
	for(int i=1;i<=n;++i)
	{
		if(g[x][i] && !st[i])
		{
			st[i]=true;
			int t=match[i];
			if(t==0||find(t))
			{
				match[i]=x;
				return true;
			}
		}
	}
	return false;
}
int main()
{
	cin>>n>>m;
	while(m--)
	{
		int a,b;
		cin>>a>>b;
		g[a][b]=true;
	}
	// Floyd传递闭包
	for(int k=1;k<=n;k++)
	{
		for(int i=1;i<=n;++i)
		{
			for(int j=1;j<=n;++j)
			{
				g[i][j] |=g[i][k] & g[k][j];
			}
		}
	}
	int ans=0;
	for(int i=1;i<=n;++i)
	{
		memset(st,0,sizeof st);
		if(find(i)) ans++;
	}
	cout<<n-ans;
}
```
