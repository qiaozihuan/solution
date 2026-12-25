## 题意
有一些股票上的点，连成的折线表示股票，不相交的股票可以画在同一张图里，问最少画几幅图。
## 分析
首先可以将不相交的股票从低的到高的连有向边，这样就是一个 DAG。问题就是求 DAG 的 [P2764 最小路径覆盖问题](https://www.luogu.com.cn/problem/P2764)，还不用输出方案。

拆开每个点的出入点，建二分图，有向边转成二分图上的边，相当于让左边未匹配的点最少，答案就是 $n-res$，$res$ 为最大匹配，二分图匹配即可。
## 实现
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 210,M = 5010,K = 30;
int n,m,t,ans,mat[N];
int h[N],e[M],ne[M],idx;
bool st[N];
void add(int a,int b)
{
	e[idx] = b,ne[idx] = h[a],h[a] = idx ++;
}
bool dfs(int x)
{
	for(int i = h[x]; ~i; i = ne[i])
	{
		int y = e[i];
		if(st[y]) continue;
		st[y] = 1;
		if(!mat[y] || dfs(mat[y]))
		{
			mat[y] = x;
			return true;
		}
	}
	return false;
}
int a[N][K];
int main()
{
	cin>>t;
	for(int id = 1; id <= t; id ++)
	{
		memset(h,-1,sizeof h);
		memset(mat,0,sizeof mat);
		idx = ans = 0;
		cin>>n>>m;
		for(int i = 1; i <= n; i ++)
			for(int j = 1; j <= m; j ++) cin>>a[i][j];
		for(int i = 1; i <= n; i ++)
			for(int j = 1; j <= n; j ++)
			{
				if(i == j) continue;
				int f = 1;
				for(int k = 1; k <= m; k ++) f &= a[i][k] > a[j][k];
				if(f) add(i,j + n);
			}
		for(int i = 1; i <= n; i ++)
		{
			memset(st,0,sizeof st);
			if(dfs(i)) ans ++;
		}
		cout<<"Case #"<<id<<": "<<n - ans<<endl;
	}
	return 0;
}
```
