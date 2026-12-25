## 题意

给一个长度 $n$ 的序列 $a$，其表示一个位置序列 $x$ 以 $x_i$ 为结尾的一个子序列的最长上升子序列的长度。

## 思路

1. 由于这个子序列很好构建所以考虑先构建出原序列 $x$ 再求解。

2. 那么如何构造？观察序列 $a$ 可以发现当 $a_i = a_{i-1}$ 时 $x_i < x_{i-1}$ 那么我们就可以通过这个性质约束序列 $x$。

3. 使用何种顺序构造呢？我们先考虑如何约束序列 $x$ 对于上面的性质，是不是在我们遍历序列 $a$ 时，使 $a_i$ 比 $a_{i-1}$ 先遍历到就行了，并且可以发现 $a_i$ 一定是由最近的 $a_i-1$ 转移，于是考虑在树上得到 dfs 序，利用链式前向星的性质：先插入的边后遍历。就可以满足这个性质，以样例为例：![](https://cdn.luogu.com.cn/upload/image_hosting/paio89of.png)蓝色数字为遍历的顺序，红色为 dfs 序。

4. 如上图，有一个 $0$ 号节点，它也有一个 dfs 序，但是显而易见其对答案没有影响，所以我们不用管它。

5. 得到原序列后对于新序列 $b$ 求以 $b_i$ 为结尾的最长下降子序列的长度和也就没什么难度了。

## code


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=1e6+15;

int h[N],to[N],ne[N],idx=0;
int last[N];
int n;
int a[N],b[N];
int dfs[N];
int cnt=0;
int len=0;

void add(int u,int v)
{
	to[++idx]=v;
	ne[idx]=h[u];
	h[u]=idx;
}

void get_dfs(int u,int fa)
{
	dfs[u]=cnt++;
	dfs[u]--;
	for(int i=h[u];i!=-1;i=ne[i])
	{
		int v=to[i];
		if(v==fa)
		{
			continue;
		}
		get_dfs(v,u);
	}
}

signed main()
{
	memset(h,-1,sizeof h);
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>a[i];
		add(last[a[i]-1],i);
		add(i,last[a[i]-1]);
		last[a[i]]=i;
	}
	get_dfs(0,-1);
	
	int loc=0;
	int ans=0;
	for(int i=1;i<=n/2;i++)
	{
		int l=dfs[i];
		dfs[i]=dfs[n-i+1];
		dfs[n-i+1]=l;
	}
	for(int i=1;i<=n;i++)
	{
		if(dfs[i]>b[len])
		{
			loc=++len;
			b[len]=dfs[i];
		}
		else
		{
			loc=upper_bound(b+1,b+len+1,dfs[i])-b;
		}
		b[loc]=min(b[loc],dfs[i]);
		ans+=loc;
	}
	cout<<ans<<endl;
	return 0;
}
```
