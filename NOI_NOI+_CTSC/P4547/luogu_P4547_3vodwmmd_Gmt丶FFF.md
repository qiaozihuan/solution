非常有趣的思想。

首先假设没有 $1,2$ 组，就是一个非常简单的状压 dp，设 $f_{x,y}$ 为左边已匹配的集合为 $x$，右边已匹配的集合为 $y$ 的期望。

转移枚举每一条边即可，实现使用记忆化搜索，但因为 $2^{2n}$ 的空间开不下，且状态填不满，所以可以开一维，另一维使用 map。

现在出现了 $1,2$ 组，需要特殊的方式解决。

对于第一组，我们可以拆成两个 $0$ 组，但这样会导致两个同时选为 $\frac{1}{4}$，那么我们再多加一个 $\frac{1}{4}$ 的两个同时选的情况。

但有人可能会有这种疑问，这样不就会有几率只选一条边吗？

其实出现了这种情况不会有问题，因为我们选了两条边，实际上我们也可以只选一条，这样概率也为 $\frac{1}{2}$，所以不会有问题。

同理，对于第二组，我们拆成两个 $0$ 组，但这样就可能有 $\frac{1}{4}$ 的概率两个同时选，所以我们再多加一个 $-\frac{1}{4}$ 两个同时选的情况。

这样就都处理完了，时间复杂度为 $O(2^{2n}\times n^2)$，实际上跑不满，再加上时限充足，可以轻松通过。

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<unordered_map>
#define int long long
using namespace std;
const int N=20;
const int M=1<<15;
const int mod=1e9+7;
int n,m;
unordered_map<int,int>f[M];
int quick_pow(int x,int y)
{
	int num=x,sum=1;
	while(y)
	{
		if(y&1)sum*=num,sum%=mod;
		num*=num,num%=mod;
		y>>=1;
	}
	return sum;
}
struct node
{
	int x,y,k;
};
vector<node>a;
int dfs(int x,int y)
{
//	cout<<x<<" "<<y<<endl;
	if(x==(1<<n)-1)return 1;
	if(f[x].count(y))return f[x][y];
	int num=0;
	for(int i=n-1;i>=0;i--)if(!((1<<i)&x))num=(1<<i);
	int len=a.size(),sum=0;
	for(int i=0;i<len;i++)
	{
		if(!(a[i].x&num))continue;
		if((x&(a[i].x))||(y&a[i].y))continue;
		sum+=dfs(x|a[i].x,y|a[i].y)*a[i].k%mod;
		sum%=mod;
	}
	return f[x][y]=sum;
}
signed main()
{
	scanf("%lld%lld",&n,&m);
	int num=quick_pow(2,mod-2),num2=quick_pow(4,mod-2);
	for(int i=1;i<=m;i++)
	{
		int opt,x,y;
		scanf("%lld%lld%lld",&opt,&x,&y);
		a.push_back({(1<<(x-1)),(1<<(y-1)),num});
		if(opt==1||opt==2)
		{
			int t,p;
			scanf("%lld%lld",&t,&p);
			a.push_back({(1<<(t-1)),(1<<(p-1)),num});
			if(t!=x&&p!=y)
			{
				if(opt==1)a.push_back({(1<<(x-1))|(1<<(t-1)),(1<<(y-1))|(1<<(p-1)),num2});
				else a.push_back({(1<<(x-1))|(1<<(t-1)),(1<<(y-1))|(1<<(p-1)),mod-num2});
			}
		}
	}
	int res=dfs(0,0)*quick_pow(2,n)%mod;
	printf("%lld",res);
	return 0;
}
```
