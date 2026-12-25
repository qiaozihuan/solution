## 题意
~~应该很好理解吧~~
## 基础
定义 $dp_i$ 表示完成第 $i$ 个任务后的最小值，那么方程转移呢？应是在前面找一个状态 $j(0\leq j\leq i-1)$ 作为上一批任务结束处，再加上花费。但是题中的 $s$ 好像不好处理，怎么办？我们可以用运用花费前置思想。想一想，现在时间多了一个 $s$，那么以后的转移中，所有答案的时间是不是都多了 $s$？那我给他加上就好了。还有，题中给的都是每一个任务的单独的信息，需要前缀和方便计算一批任务的结束时间与总花费。所以方程是：

$dp_i=min(dp_j+t_i\times(c_i-c_j)+s\times(c_n-c_j))$

其中 $t_i$ 和 $c_i$ 已做前缀和处理。
然就有[P2365](https://www.luogu.com.cn/problem/P2365)的方法了。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,s,t[5002],c[5003],f[5003];
signed main()
{
	cin>>n>>s;
	for(int i=1;i<=n;i++)
	{
		cin>>t[i]>>c[i];
		t[i]+=t[i-1];
		c[i]+=c[i-1];
	}
	memset(f,0x3f,sizeof f);
	f[0]=0;
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<i;j++)
		{
			f[i]=min(f[i],f[j]+t[i]*(c[i]-c[j])+s*(c[n]-c[j]));
		}
	}
	cout<<f[n];
	return 0;
}
```
## 优化
但是此题如何做呢？需要用到[斜率优化](https://blog.csdn.net/sophilex/article/details/132634582)，不会的可以看看，这里只讲推导思路。
原方程：$dp_i=min(dp_j+t_i\times(c_i-c_j)+s\times(c_n-c_j))$

其实就是求 $dp_j+t_i\times(c_i-c_j)+s\times(c_n-c_j)$ 最小值，而斜率优化可以理解为“常数分离”，即 

$dp_i=dp_j+t_i\times(c_i-c_j)+s\times(c_n-c_j)$

$\Rightarrow dp_i=dp_j+t_i\times c_i-t_i\times c_j+s\times c_n-s\times c_j$ ，而此时 $i$ 作为已知量，$j$ 为未知量即所求，所以单独未知量放在等号左边，其余放右边：

$dp_j=(s+t_i)\times c_j+dp_i-t_i\times c_i-s\times c_n$ 

可以将方程化成如上的 $y=kx+b$ 的形式，利用斜率，维护 $dp_i-t_i\times c_i-s\times c_n$ 即截距最小即可。
## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=3e5+15;
int c[N],t[N];
int dp[N];
int q[N];
signed main()
{
	int n,s;
	scanf("%lld%lld",&n,&s);
	for(int i=1;i<=n;i++)
	{
		scanf("%lld%lld",&t[i],&c[i]);
		t[i]+=t[i-1];
		c[i]+=c[i-1];
	}
	int tt=0,hh=0;
	q[tt]=0;
	for(int i=1;i<=n;i++)
	{
		while(hh<tt && (dp[q[hh+1]]-dp[q[hh]])<= (s+t[i])*(c[q[hh+1]]-c[q[hh]])) hh++;// 当队首斜率小于此时要求时，就出队，它已无利用价值
		int j=q[hh];
		dp[i]=dp[j]-(t[i]+s)*c[j]+t[i]*c[i]+s*c[n];
		while(hh<tt && (dp[q[tt]]-dp[q[tt-1]])*(c[i]-c[q[tt]])>=(dp[i]-dp[q[tt]])*(c[q[tt]]-c[q[tt-1]])) tt--;//如果后来状态由于前面的，那前面的也不可能被使用了
		q[++tt]=i;
	}
	printf("%lld\n",dp[n]);
	return 0;
}
```
