令人无语的是这题卡 $\text{STL}$ 的栈。

首先这题要先求 $\text{LIS}$，我是用树状数组求的，求出的值，以 $i$ 结尾的 $\text{LIS}$ 长度为 $f_i$。

然后我们发现，对于相等的一类 $f_i$，显然不可能在一个上升子序列中，事实上，我们把这些点在坐标系里点出来，应该是 $x$ 增大，$y$ 变小的样子。

所以我们可以以 $f_i$ 分层，由于题目要求序列是 $\text{LIS}$，所以要爬满每一层。

我们做法是从 $f_i=1$ 的较小值开始爬，我们发现可以贪心地在爬下一层的时候尽可能选最小值，原因显然。

爬不上去了没关系，说明上面那一层的值有问题，我都已经是现在的最小了，我都上不去，那其他人也上不去，所以把上面一层那个最小值删了。

时间复杂度 $\mathcal O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define LL int
#define X first
#define Y second
using namespace std;
const LL N=1e6+5;
LL n,a[N],t[N],mx,cnt=1;
vector<LL>s[N];
vector<LL>ans[N];
inline LL lowbit(LL x)
{
	return x&-x;
}
inline LL query(LL x)
{
	LL ans=0;
	while(x)
	{
		ans=max(ans,t[x]);
		x-=lowbit(x);
	}
	return ans;
}
inline void update(LL x,LL y)
{
	while(x<=n)
	{
		t[x]=max(t[x],y);
		x+=lowbit(x);
	}
}
void work()
{
	LL t=1;
	while(t!=mx)
	{
		if(ans[cnt].empty())return;
		LL k=ans[cnt].back(); 
		while(1)
		{
			if(s[t+1].empty())return;
			LL to=s[t+1].back();
			if(a[k]>a[to])
			{
				s[t+1].pop_back();
				continue;
			}
			if(k>to)
			{
				ans[cnt].pop_back();
				t-=2;
				break;		
			}
			ans[cnt].push_back(to);
			s[t+1].pop_back();
			break;
		}
		
		t++;
	}
	if(t==mx)cnt++;
}
int main()
{
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
	{
		scanf("%d",&a[i]);
	}
	for(int i=1;i<=n;i++)
	{
		LL k=query(a[i])+1;
		update(a[i],k); 
		mx=max(k,mx);
		s[k].push_back(i);
	}
	while(!s[1].empty())
	{
		LL t=s[1].back();
		ans[cnt].push_back(t);
		s[1].pop_back();
		work();
	}
	printf("%d %d\n",cnt-1,mx);
	for(int i=1;i<=cnt-1;i++)
	{
		for(LL j:ans[i])printf("%d ",j);
		printf("\n");
	}
}

```
