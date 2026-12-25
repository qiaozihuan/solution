**这真是 2025 年的题？感觉不太是题。**

---

### Solution

设 $g(a,b)$ 表示 $a$ 到 $b$ 之间简单路径的边权异或和。

那么对于树上任意简单路径 $(a,b)$，都满足 $g(a,b)=g(root,a) \oplus g(root,b)$。

其中 $root$ 表示树根，可以任选。

设 $d_x=g(root,x)$，对于一个询问 $f$，求有多少个无序对 $(a,b)$ 满足 $a \ne b$ 且 $d_a \oplus d_b=f$。

那么只要 dfs 一遍求出 $d_x$，扔进桶里计数（即 `cnt[d[x]]++`），然后将 $cnt$ 与 $cnt$ 做*异或卷积*，即可求出所有 $f=0,1,2,\ldots,2^{20}-1$ 的答案。

设 $res_i$ 表示异或卷积后的结果。因为求的是无序对，所以最后结果要除 $2$。

特别的，$res_0$ 包含了 $g(a,a)$，所以要先减去 $n$ 后再除 $2$。

时间复杂度 $O(n+q+V \log V)$，其中 $V=2^{20}$。

### Code

:::success[代码]

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int INF=0x3f3f3f3f;
const ll LLINF=0x3f3f3f3f3f3f3f3fLL;
const int MAX=2e5+10;
namespace FWT
{
	void fwt(vector<ll> &a,int n,int v)
	{  
		for(int d=1;d<n;d<<=1)
		{
			for(int m=d<<1,i=0;i<n;i+=m)
			{
				for(int j=0;j<d;j++)
				{  
					ll x=a[i+j],y=a[i+j+d];
					if(v==1)
					{
						a[i+j]=x+y;
						a[i+j+d]=x-y;
					}
					else
					{
						a[i+j]=(x+y)/2;
						a[i+j+d]=(x-y)/2;
					}
				}
			}
		}
	}
	vector<ll> XOR(vector<ll> a,vector<ll> b)
	{
		int n,len;
		n=a.size();
		for(len=1;len<n;len<<=1);
		a.resize(len,0);
		b.resize(len,0);
		fwt(a,len,1);
		fwt(b,len,1);
		for(int i=0;i<len;i++) a[i]*=b[i];
		fwt(a,len,-1);
		return a;
	}
}
struct edge{int to,w;};
vector<edge> mp[MAX];
int s[MAX];
const int V=(1<<20);
void dfs(int x,int fa)
{
	for(auto &it:mp[x])
	{
		if(it.to==fa) continue;
		s[it.to]=s[x]^it.w;
		dfs(it.to,x);
	}
}
int main()
{
	int n,q,i,x,a,b,c;
	scanf("%d",&n);
	for(i=1;i<=n;i++)
	{
		mp[i].clear();
		s[i]=0;
	}
	for(i=1;i<n;i++)
	{
		scanf("%d%d%d",&a,&b,&c);
		mp[a].push_back({b,c});
		mp[b].push_back({a,c});
	}
	dfs(1,0);
	vector<ll> ta(V,0),tb,res;
	for(i=1;i<=n;i++) ta[s[i]]++;
	tb=ta;
	res=FWT::XOR(ta,tb);
	res[0]=(res[0]-n)/2;
	for(i=1;i<V;i++) res[i]/=2;
	scanf("%d",&q);
	while(q--)
	{
		scanf("%d",&x);
		printf("%lld\n",res[x]);
	 } 
	return 0;
}
```
:::
