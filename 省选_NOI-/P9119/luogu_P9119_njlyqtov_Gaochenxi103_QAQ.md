## 做法

首先对于 $n\le 18$ 的部分分，我们可以直接状压解决。
::::warning[赛时 60 pts 状压代码]
这里用的是```double```，所以会被卡精度。建议使用```long double```。

```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int long long
const int N=1e3+10;
const double Exp=1e-11;
int n;
double x[N],y[N];
double dp[1<<18][19];
vector<int> g[1<<18][19];
int f[20];
bool vis[1<<18][19];
unordered_map<int,int>lo;
signed main()//60pts
{
//	freopen("tree.in","r",stdin);
//	freopen("tree.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>x[i]>>y[i];
	int st=1;
	f[0]=1;
	for(int i=1;i<=n;i++)
	{
		f[i]=f[i-1]*2;
		lo[f[i]]=i;
	}
	for(int i=2;i<=n;i++)
	{
		if(y[i]>y[st])st=i;
	}
	for(int i=0;i<(1<<n);i++)for(int j=1;j<=n;j++)dp[i][j]=114514114514.0000;
	
	dp[1<<(st-1)][st]=0;
	g[1<<(st-1)][st].push_back(st);
	for(int msk=0;msk<(1<<n);msk++)
	{
		int cnt=msk;
		while(cnt)
		{
			int i=lo[(-cnt)&cnt]+1;
			int lst=msk-f[i-1];
			while(lst)
			{
				int j=lo[(-lst)&lst]+1;
				double w=sqrtl((x[i]-x[j])*(x[i]-x[j])+(y[i]-y[j])*(y[i]-y[j]));
//				cout<<i<<" "<<j<<"\n";
				if(dp[msk][i]>dp[msk-f[i-1]][j]+w)
				{
					dp[msk][i]=dp[msk-f[i-1]][j]+w;
					g[msk][i]=g[msk-f[i-1]][j];
					g[msk][i].emplace_back(i);
				}
				lst-=(-lst)&lst;
			}
			cnt-=(-cnt)&cnt;
		}
	}

	int ans=1;
	for(int i=2;i<=n;i++)
	{
		if(dp[(1<<n)-1][i]<dp[(1<<n)-1][ans])ans=i;
	}
	for(auto v:g[(1<<n)-1][ans])cout<<v<<" ";
	return 0;
}
```
::::

然后观察发现，所有的连边不存在交叉。我们试证明这个结论。

PS：凸包【凸多边形】的任意顶点连边一定在多边形内部或边上。

如下给出自认为最直接的证明。
::::success[证明]
我们要证明的不产生交叉，无非是证明图 A 的连边优于图 B。

图 A。![](https://cdn.luogu.com.cn/upload/image_hosting/5ng9qfhu.png)\
图 B。![](https://cdn.luogu.com.cn/upload/image_hosting/688syie2.png)

因为 $1,3$ 和 $2,4$ 之间总有一组通过某些方式联通，在考虑连着联通方式相同的意义下。显然图 A 由于图 B。 
::::

所以问题就变成了。

> 给出 $n$ 个点 $(x_i,y_i)$，令 $\max_{i=1}^{n}y_i$ 的编号为 $k$。（保证存在唯一最大）\
> 然后你从 $k$ 开始选点，最开始已选点区间为 $[k,k]$，每次你可以选择已选点区间左边一个点或右边一个点并将其选择，问最后最小选择代价。\
> 代价为上一个选择点与当前选择点的直线距离。
>
> 【保证输入是一个凸包上从一个点开始逆时针输入的】

然后找到了一篇上世纪题解 [Link](https://www.luogu.com.cn/article/u9jbfnaa)。

**PS：建议读者在理解上述题解的题目做法后再继续阅读。**

然后思考与该题有什么区别，发现**这是个环**。

如果当前我们选择点区间为 $[k,n]$，在合法情况下我们下次可以考虑选择的点应该是 $k-1$ 和 $1$ 两个节点。

举个例子。
```cpp
4
0.000000000 0.000000000
1.000000000 1.000000000
3.000000000 0.000000000
2.999999999 0.000000001
```
这个的答案应该就是。
```
2 1 4 3
```
在前两个拓展完 $[1,2]$ 这个区间后，我们下一步选择的点是 $4$。

所以我们考虑如何处理这个环。还是有一道上古例题的题解 [Link](https://www.luogu.com.cn/article/j8asjfo6)。

于是我们断环成链处理，复制一遍数组在后面即可。

那怎么输出方案？\
我们直接回退 DP 数组，看上一步是从哪里来的即可。

## 代码
::::success[AC 代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2010;
const double Exp=1e-10;
int n;
long double dp[N][N][2],x[N],y[N]; 
long double d(int a,int b)
{
	return sqrtl((x[a]-x[b])*(x[a]-x[b])+(y[a]-y[b])*(y[a]-y[b]));
}
stack<int>sk;
void dfs(int l,int r,int op)
{
	if(l>r)return ;
	if(op==0)
	{
		if(l>n)sk.push(l-n);//如果是复制环上的要减去偏移量n
		else sk.push(l);
		if(dp[l+1][r][0]+d(l,l+1)<dp[l+1][r][1]+d(l,r))dfs(l+1,r,0);
		else dfs(l+1,r,1);
	}
	else
	{
		if(r>n)sk.push(r-n);//同上
		else sk.push(r);
		if(dp[l][r-1][1]+d(r,r-1)<dp[l][r-1][0]+d(l,r))dfs(l,r-1,1);
		else dfs(l,r-1,0);
	}
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>x[i]>>y[i];
	int st=1;
	for(int i=2;i<=n;i++)if(y[i]-y[st]>Exp)st=i;
	for(int i=1;i<=n;i++)x[i+n]=x[i],y[i+n]=y[i];
	
	for(int i=1;i<=n*2;i++)for(int j=1;j<=n*2;j++)dp[i][j][0]=dp[i][j][1]=1000000000000;//double 类型不能用 memset 赋值
	dp[st][st][0]=dp[st][st][1]=0;
	dp[st+n][st+n][0]=dp[st+n][st+n][1]=0;
	
	for(int i=2;i<=n;i++)//区间长度 
	{
		for(int l=1;l+i-1<=n*2;l++)
		{
			int r=l+i-1;
			dp[l][r][0]=dp[l+1][r][0]+d(l,l+1);
			if(dp[l+1][r][1]+d(l,r)<dp[l][r][0])dp[l][r][0]=dp[l+1][r][1]+d(l,r);
			dp[l][r][1]=dp[l][r-1][1]+d(r,r-1);
			if(dp[l][r-1][0]+d(l,r)<dp[l][r][1])dp[l][r][1]=dp[l][r-1][0]+d(l,r);
		}
	}
	int ans=1;
	for(int i=2;i<=n;i++)if(min(dp[i][i+n-1][0],dp[i][i+n-1][1])<min(dp[ans][ans+n-1][0],dp[ans][ans+n-1][1]))ans=i;//找到最优状态
	
	if(dp[ans][ans+n-1][0]>dp[ans][ans+n-1][1])dfs(ans,ans+n-1,1);//回退找方案
	else dfs(ans,ans+n-1,0);
	vector<int>res;
	while(sk.size())
	{
		res.push_back(sk.top());
		sk.pop();
	}
	for(auto v:res)cout<<v<<" ";
	return 0;
}
/*
3
9999999.000000000 9999999.000000001
9999996.000000000 9999999.000000002
9999998.000000000 9999998.000000001

4
0.000000000 0.000000000
1.000000000 1.000000000
3.000000000 0.000000000
2.999999999 0.000000001

*/ 
```
::::
