THUPC 2026 将至，让我来写一下今年的题。

发现 $\gcd(i,a_i)$ 变化次数很少。变化次数最多为 $i$ 的质因子数。所有 $\gcd(i,a_i)$ 变化次数根据埃氏筛可以知道为 $O(n\ln \ln n)$ 的。

于是有一个分块的思想，如果一整块乘 $c$ 的时候 $\gcd(i,a_i)$ 都不会改变，就直接整块跳过，否则整块暴力处理，设块长为 $B$。

对于操作一，全局维护两个数组 $f,g$，$f_i$ 表示 $i$ 一直往后跳，在 $i$ 所属的块内产生的贡献，$g_i$ 表示第一次跳出 $i$ 所属的块到达的位置，并额外开一个数组 $b$，$b_i=\gcd(i,a_i)$。

首先枚举操作一乘上的数 $c$ 的质因数，最多为 $\log c$ 个。然后散块暴力处理。对于整块，如果块内已经没有数乘上 $c$ 可以改变 $b_i$ 的话，直接打一个乘法标记并跳过，否则暴力修改。时间复杂度是 $O(n B\log V)$。

对于 $f$ 和 $g$ 的维护，注意到可以有一个 dp，如果 $i+b_i$ 已经不在 $i$ 这个块内了，那么令 $f_i\leftarrow a_i,g_i\leftarrow i+b_i$。否则还在这个块内，有转移 $f_i\leftarrow a_i+f_{i+b_i},g_i\leftarrow g_{i+b_i}$。把操作一倒着处理就可以进行 dp 从而维护 $f,g$。


对于操作二，我们有了 $g$，直接暴力往后跳，根据 $f,g$ 的定义，我们每次可以处理一整个块内的贡献，时间复杂度 $O(\frac{n}{B})$。

我的做法好像空间复杂度是 $O(\frac{n}{B}\pi(V))$ 的，暴力维护了每个块每个质因子的个数，$B$ 小了会炸，因此我取 $B=\sqrt{n}$，还是可以过的。

```cpp
#include<bits/stdc++.h>
#define mod 998244353
#define N 250005
#define P 61500
#define B 505
using namespace std;
int n,m,block,s,tot;
int a[N],b[N],p[N],low[N],L[N],R[N],f[N],g[N],tag[B],num[N],bel[N];
int cnt[B][P];
bitset<N>vis;
void prime(int n)
{
	for(int i=2;i<=n;i++)
	{
		if(!vis[i]) p[++s]=low[i]=i,num[i]=s;
		for(int j=1;j<=s&&i*p[j]<=n;j++)
		{
			vis[i*p[j]]=1;
			low[i*p[j]]=p[j];
			if(i%p[j]==0) break;
		}
	}
	return;
}
void init()
{
	block=sqrt(n);
	tot=(n-1)/block+1;
	for(int i=1;i<=tot;i++) L[i]=(i-1)*block+1,R[i]=i*block;
	R[tot]=n;
	for(int k=tot;k>=1;k--)
	{
		// cout<<"[now] "<<k<<" "<<L[k]<<" "<<R[k]<<endl;
		tag[k]=1;
		for(int i=R[k];i>=L[k];i--)
		{
			bel[i]=(i-1)/block+1;
			b[i]=__gcd(i,a[i]);
			int nxt=i+b[i];
			if(nxt>R[k]) f[i]=a[i],g[i]=nxt;
			else f[i]=(a[i]+f[nxt])%mod,g[i]=g[nxt];
			int now=i/b[i];
			while(now>1) cnt[k][num[low[now]]]++,now/=low[now];
			// cout<<i<<" "<<b[i]<<" "<<f[i]<<" "<<g[i]<<endl;
		}
	}
	return;
}
void fun(int x,int y,int z)//同一块内暴力对 [x,y]*z
{
	// cout<<"[update] "<<x<<" "<<y<<" "<<z<<endl;
	for(int i=y;i>=x;i--)
	{
		a[i]=(long long)a[i]*z%mod;
		if(i/b[i]%z==0) b[i]=b[i]*z,cnt[bel[x]][num[z]]--;
	}
	for(int i=R[bel[x]];i>=L[bel[x]];i--)
	{
		int nxt=i+b[i];
		if(nxt>R[bel[x]]) f[i]=a[i],g[i]=nxt;
		else f[i]=(a[i]+f[nxt])%mod,g[i]=g[nxt];
		// cout<<"[now] "<<i<<" "<<b[i]<<" "<<f[i]<<" "<<g[i]<<endl;
	}
	return;
}
void update(int x,int y,int z)
{
	if(bel[x]==bel[y])
	{
		fun(x,y,z);
		return;
	}
	fun(L[bel[y]],y,z);
	for(int i=bel[y]-1;i>bel[x];i--)
	{
		if(cnt[i][num[z]]==0) tag[i]=(long long)tag[i]*z%mod;
		else fun(L[i],R[i],z);
	}
	fun(x,R[bel[x]],z);
	return;
}
int query(int x)
{
	int res=0;
	while(x<=n) res=(res+(long long)f[x]*tag[bel[x]])%mod,x=g[x];
	return res;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	// freopen("9.in","r",stdin);
	// freopen("9.out","w",stdout);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];
	prime(250000);
	init();
	while(m--)
	{
		int op,x,y,z;
		cin>>op>>x;
		if(op==1)
		{
			cin>>y>>z;
			while(z>1) update(x,y,low[z]),z/=low[z];
		}
		else cout<<query(x)<<"\n";
	}
	return 0;
}
/*
分块
对于操作 1：
区间 gcd 有改变的话直接整块暴力修改，O(n ln ln n * B)
修改时倒着改就可以 dp 了
没有的话，打标记，f[i]*=z,g[i] 不变

f[i] 表示跳到 i 中在该块内的贡献
g[i] 表示第一个跳出这个块到的点

对于操作 2
每个块暴力跳，复杂度 O(n/B)
*/
```
