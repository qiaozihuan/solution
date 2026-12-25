排列建有向图后是一些环，逆排列是这些环的边全部反向。对序列建基环树，相当于基环树上每条边定向，然后划分为两个图，最终两个图分别是同一个仅由环组成的图的正反向的一部分。

所以说不难注意到如果存在点在基环树里面度数 $\ge 3$ 时必须要通过重边消掉度数，否则就寄了。那么基环树上的环要么是一个纯环，要么是一个度数为 $2$ 的环拼上两条链，可以通过将环定向为重边并让两条链定相同的方向，让这个基环树变成一条链。

问题转化为让链拼起来成纯环的方案数（每个链可以是正向或者反向）。先钦定每条链的方向，是一个二的幂次，然后再把每一个尾接一个头，是排列的方案数。注意大小为 $1$ 的纯环不允许反向。

注意到，这样做序列有二元环会算重，因为二元环正向反向是相同的。考虑容斥钦定有多少个二元环发生了反向，剩下的随意即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int NN=1e6+4,P=998244353;
int fac[NN],ifac[NN];
int qmi(int a,int b)
{
	int res=1;
	while(b)
	{
		if(b&1)
			res=1ll*res*a%P;
		a=1ll*a*a%P;
		b>>=1;
	}
	return res;
}
int C(int a,int b)
{
	if(a<b||b<0)
		return 0;
	return 1ll*fac[a]*ifac[b]%P*ifac[a-b]%P;
}
int p[NN],cnt1,cnt2;
bool vis[NN];
set<int>g[NN];
void dfs(int u)
{
	vis[u]=true;
	cnt1++;
	cnt2+=g[u].size();
	for(auto v:g[u])
		if(!vis[v])
			dfs(v);
}
int main()
{
	fac[0]=1;
	for(int i=1;i<NN;i++)
		fac[i]=1ll*fac[i-1]*i%P;
	ifac[NN-1]=qmi(fac[NN-1],P-2);
	for(int i=NN-2;~i;i--)
		ifac[i]=1ll*ifac[i+1]*(i+1)%P;
	int n;
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
	{
		int x;
		scanf("%d",&x);
		g[x].insert(i);
		g[i].insert(x);
	}
	for(int i=1;i<=n;i++)
		if(g[i].size()>=3||g[i].size()==2&&(*g[i].begin()==i||*++g[i].begin()==i))
		{
			printf("0");
			return 0;
		}
	int w1=0,w2=0,w3=0;
	for(int i=1;i<=n;i++)
		if(!vis[i])
		{
			cnt1=cnt2=0;
			dfs(i);
			if(cnt1==1);
			else if(cnt2==cnt1*2)
				w1++;
			else if(cnt1==2)
				w2++;
			else
				w3++;
		}
	int ans=0;
	for(int i=0,o=1;i<=w2;i++,o=1ll*o*(P-1)%P)
		ans=(ans+1ll*C(w2,i)*qmi(2,w3+w2-i)%P*fac[w3+w2-i]%P*o%P)%P;
	ans=1ll*ans*qmi(2,w1)%P;
	printf("%d",ans);
	return 0;
}
```
