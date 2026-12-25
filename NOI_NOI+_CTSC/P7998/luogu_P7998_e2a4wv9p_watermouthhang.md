本做法使用氩镭打表法（显然，名字是作者起的），**代码长度 $876$ B**（单位并没有写错）。

前面那一些 DP 题解已经说的够详细了，在此略过。

打表 code：

```cpp
#include <cstdio>
#include <algorithm>
using namespace std;
const int N=1e5;
double f[N+1];
int p[N+1];
int main()
{
	f[0]=0,f[1]=0;
	for(int i=2;i<=N;++i)
	{
		f[i]=1e18;
		for(int j=i/2;j<i;++j)
		{
			if(f[i]>1.0/(2*j-i+2)+f[j])
			{
				p[i]=j;
				f[i]=1.0/(2*j-i+2)+f[j];
			}
		}
	}
	printf("%.9f\n",f[N]);
	freopen("zzzzz.out","w",stdout);
	int z=0;
	int cnt=0,ll=0;
	for(int i=1;i<=N;++i)
	{
		printf("%d,",p[i]);
	}
	return 0;
} 
```

打出表看一下……$571$ KB，炸！

差分一下？

```cpp
#include <cstdio>
#include <algorithm>
using namespace std;
const int N=1e5;
double f[N+1];
int p[N+1];
int main()
{
	f[0]=0,f[1]=0;
	for(int i=2;i<=N;++i)
	{
		f[i]=1e18;
		for(int j=i/2;j<i;++j)
		{
			if(f[i]>1.0/(2*j-i+2)+f[j])
			{
				p[i]=j;
				f[i]=1.0/(2*j-i+2)+f[j];
			}
		}
	}
	printf("%.9f\n",f[N]);
	freopen("zzzzz.out","w",stdout);
	int z=0;
	int cnt=0,ll=0;
	for(int i=2;i<=N;++i)
	{
		printf("%d,",p[i]-p[i-1]);
	}
	return 0;
} 
```

$196$ KB，而且可以发现性质奇差无比，无损压缩困难。

似乎这只能逼迫我们使用正解思路了。

但是生命不息，乱搞不止！

注意到一件事情：在较小下标强行使用较大下标的决策点（当然要合法）时，结果并不会比较大下标自己更劣。

这里启示我们：如果对于一个从当前起点“正确转移链”，我们可以使用一个起点下标更高的“正确转移链”替代，这样结果一定不高于该转移链本身的代价。由于该转移链本身可以通过，则这一做法也可以通过。

那么，我们该存储哪些“正确转移链”呢？

自然是 $10^5$ 起头的那一条了。

我们每一次取出不小于真正起点的最小“正确转移链”上点，进行转移即可。

那么应当如何保证合法性呢？

假设硬用的起点为 $i$，真正的起点为 $i'$，硬用的 DP 转移点是 $j$。

那么一定需要有

$$
1\le i'-j\le j+1\le i'
$$

因为我们选择点的方式，左、右两个不等号一定成立（为什么？思考一下），中间的等号可以通过“正确转移链上的点都满足该性质更小的点也满足”证出。

打表 code：

```cpp
#include <cstdio>
#include <algorithm>
using namespace std;
const int N=1e5;
double f[N+1];
int p[N+1];
int main()
{
	f[0]=0,f[1]=0;
	for(int i=2;i<=N;++i)
	{
		f[i]=1e18;
		for(int j=i/2;j<i;++j)
		{
			if(f[i]>1.0/(2*j-i+2)+f[j])
			{
				p[i]=j;
				f[i]=1.0/(2*j-i+2)+f[j];
			}
		}
	}
	int y=N;
	while(y)
	{
		printf("mp[%d]=%d;\n",y,p[y]);
		y=p[y];
	}
	return 0;
}
```

参考代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
map<int,int> mp;
int solve(int l,int r)
{
	int z=r-l+1;
	if(z==1)return r;
	pair<int,int> j=*(mp.lower_bound(z));
	int L=j.second+1,R=z-j.second;
	printf("? %d %d\n",L+l-1,R+l-1);
	fflush(stdout);
	int u,v;
	scanf("%d%d",&u,&v);
	if(v==1)return u;
	if(v==0)return solve(u+1,r);
	return solve(l,u-1);
}
int main()
{
	//此处略去表，自己复制！~！~！
	int n;
	scanf("%d",&n);
	printf("! %d\n",solve(1,n));
	fflush(stdout);
	return 0;
}
```

~~注：氩镭这个名字来自于 ArRa，对应 ArrA，可以参考我磕的 cp 强行理解。~~
