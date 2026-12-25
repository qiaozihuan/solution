首先证明一个结论，如果 $a\times b$ 是一个完全平方数，并且 $a\times c$ 是一个完全平方数，那么 $b\times c$ 也是一个完全平方数，因为 $a\times b$ 是一个完全平方数，$a\times c$ 是一个完全平方数，所以 $a^2\times b\times c$ 是一个完全平方数，而 $a^2$ 是一个完全平方数，那么 $b\times c$ 就是一个完全平方数。

所以我们可以将问题进行简化，把能凑出完全平方数的数看成同一颜色，那么题目转化成将 $n$ 个 $m$ 种球进行排列，并且要求颜色相同的球不能相邻，求方案数。

注意，在这里，我们暂时假定每一种球是一样的，答案求出来过后还要对每一种球进行排列即可，另外，我们设第 $i$ 种球有 $v_i$ 个。

设 $f_{i,j}$ 表示前 $i$ 种球进行排列，一共有 $j$ 个不合法的空隙，什么叫不合法？不合法就是指颜色相同的球相邻，空位就是指相邻两个球之间的空隙。

现在考虑转移第 $i+1$ 种球。我们利用插板的思想，考虑将第 $i+1$ 种球分成 $k$ 段然后插入到前 $i$ 种球的空隙中，前 $i$ 种球一共有 $(\sum_{i=1}^{n}v_i)+1$ 个空隙。我们将第 $i+1$ 种球分成 $k$ 段插入后，势必会产生 $v_{i+1}-k$ 个不合法的空隙，我们再枚举将第 $i+1$ 种球插入后会抵消原来 $j$ 个不合法的空隙 $l$ 个。

设不合法的空隙数量变化量为 $\Delta$，那么：

$$\Delta=v_{i+1}-k-l$$

捋一下现在的过程，现在我们要将 $x$ 个球划分为 $k$ 段，并插入到前面 $s+1$ 个空隙中，并且其中有 $j$ 个空隙不合法，而且其中有 $l$ 个不合法的空隙等待我们去消除。

可以开始推导了。

首先要将 $x$ 个球划分为 $k$ 段，那么利用插板法，为：

$$\dbinom{x-1}{k-1}$$

然后要从 $j$ 个不合法空隙选出 $l$ 个空隙去填充，为：

$$\dbinom{j}{l}$$

填充完这 $l$ 个不合法空隙后，另外 $j-l$ 个不合法空隙也不能填充，只剩下 $s-j+1$ 个空隙，并且需要插入 $k-l$ 段，为：

$$\dbinom{s-j+1}{k-l}$$

综上，dp 推导为：

$$f_{i+1,j+\Delta}\gets \sum_{}^{}f_{i,j}\times\dbinom{x-1}{k-1}\times \dbinom{j}{l}\times\dbinom{s-j+1}{k-l} $$

其中 $\Delta$ 内部的变量需要去枚举。

```cpp
#include<bits/stdc++.h>
#define mem(a,x) memset(a,x,sizeof(a))
#define re register
#define il inline
using namespace std;
typedef long long LL;
const int N=3e2+5;
const int mod=1e9+7;
int n,m;
int a[N],v[N],s[N];
int g[N][N],c[N][N],fac[N];
int f[N],sz[N];
il int get(int x){
	return f[x]=(f[x]==x?x:get(f[x]));
}
il bool sq(LL x){
	int t=(int)sqrt(x);
	return 1ll*t*t==x;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(re int i=1;i<=n;i++)
		cin>>a[i];
	for(re int i=1;i<=n;i++)
		f[i]=i,sz[i]=1;
	for(re int i=1;i<=n;i++)
		for(re int j=1;j<i;j++)
			if(sq(1ll*a[i]*a[j]) && get(i)!=get(j))
				sz[get(j)]+=sz[get(i)],f[get(i)]=get(j);
	for(re int i=1;i<=n;i++)
		if(f[i]==i) v[++m]=sz[i];
//	cout<<m<<'\n';
//	for(re int i=1;i<=m;i++)
//		cout<<v[i]<<' ';
	for(re int i=1;i<=m;i++)
		s[i]=s[i-1]+v[i];
	c[0][0]=fac[0]=1;
	for(re int i=1;i<=n;i++){
		c[i][0]=1;
		for(re int j=1;j<=i;j++)
			c[i][j]=(c[i-1][j]+c[i-1][j-1])%mod;
		fac[i]=1ll*fac[i-1]*i%mod;
	}
	g[0][0]=1;
	for(re int i=0;i<m;i++)
		for(re int j=0;j<n;j++)
			for(re int k=1;k<=v[i+1];k++)
				for(re int l=0;l<=min(j,k);l++)
					g[i+1][j+v[i+1]-k-l]=(g[i+1][j+v[i+1]-k-l]+1ll*g[i][j]*c[j][l]%mod*c[v[i+1]-1][k-1]%mod*c[s[i]+1-j][k-l]%mod)%mod;
	for(re int i=1;i<=m;i++)
		g[m][0]=1ll*g[m][0]*fac[v[i]]%mod;
	cout<<g[m][0];
	return 0;
}
```
