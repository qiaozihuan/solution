## 思路

妙妙题。

首先考虑暴力 dp，设 $f_{i,j,k}$ 为前 $i$ 个数，第 $i$ 个数加 $j$，操作次数为 $k$ 的序列权值之和。

转移是简单的：$f_{i,j,k}=\sum\limits_{x=0}^{j}f_{i-1,x,k-(j-x)}+\sum\limits_{x=j+1}^{t}f_{i-1,x,k}$。

原因为当上一个数的加的次数比这个数小时，这个数要多操作几次，反之，这个数不需要单独操作。

由于 $t$ 很小，所以考虑矩阵优化这个转移。

注意到，一个状态是有效的，当且仅当 $j\le k$，所以对于每一个 $i$，有效的状态至多有 $10$ 个，将这些状态映射到 $1\sim 10$ 即可使用矩阵。用线段树维护每个区间乘起来是多少，时间复杂度 $O(n\log n\times t^6)$。

但是这个时间复杂度还是难以通过，所以考虑向量乘矩阵，按顺序访问线段树上 $\log n$ 个节点，维护一个当前的向量即可。

时间复杂度 $O(n\times t^6+n\log n\times t^4)$，可以通过。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e5+5,mod = 1e4+7;
int n,q,lim,a[N],id[4][4],cnt;
struct node{
	int a[11][11];
	inline void init()
	{
		for(int i = 1;i<=cnt;i++)
			for(int j = 1;j<=cnt;j++)
				a[i][j] = 0;
	}
	inline friend node operator * (node x,node y)
	{
		node res;res.init();
		for(int i = 1;i<=cnt;i++)
			for(int j = 1;j<=cnt;j++)
				for(int k = 1;k<=cnt;k++)
					(res.a[i][j]+=x.a[i][k]*y.a[k][j])%=mod;
		return res;
	}
}t[N<<2];
#define ls (k<<1)
#define rs (k<<1|1)
void build(int k,int l,int r)
{
	if(l==r)
	{
		for(int i = 0;i<=lim;i++)//加的次数 
			for(int j = i;j<=lim;j++)//操作次数
			{
				for(int x = 0;x<=i;x++)
					(t[k].a[id[i][j]][id[x][j]]+=a[l]+x)%=mod;
				for(int x = i+1;x<=lim;x++)
					if(j+x-i<=lim) (t[k].a[id[i][j]][id[x][j+x-i]]+=a[l]+x)%=mod;
			}
		return;
	}
	int mid = (l+r)/2;
	build(ls,l,mid),build(rs,mid+1,r);
	t[k] = t[ls]*t[rs];
}
int f[2][11],now;
void ask(int k,int l,int r,int x,int y)
{
	if(l>y||r<x) return;
	if(l>=x&&r<=y)
	{
		now^=1;
		for(int j = 1;j<=cnt;j++)
		{
			f[now][j] = 0;
			for(int K = 1;K<=cnt;K++)
				(f[now][j]+=f[now^1][K]*t[k].a[K][j])%=mod;
		}
		return;
	}
	int mid = (l+r)/2;
	ask(ls,l,mid,x,y),ask(rs,mid+1,r,x,y);
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>q>>lim;
	for(int i = 0;i<=lim;i++)
		for(int j = i;j<=lim;j++)
			id[i][j] = ++cnt;
	for(int i = 1;i<=n;i++)
		cin>>a[i];
	build(1,1,n);
	while(q--)
	{
		int l,r;
		cin>>l>>r;
		for(int i = 1;i<=cnt;i++)
			f[0][i] = f[1][i] = 0;
		f[0][1] = 1,now = 0;
		ask(1,1,n,l,r);
		int ans = 0;
		for(int i = 1;i<=cnt;i++) (ans+=f[now][i])%=mod;
		cout<<ans<<'\n';
	}
	return 0;
}
```
