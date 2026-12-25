[传送门](https://www.luogu.com.cn/problem/P15251)

直接数合法的点对，枚举它们的 gcd，复杂度肯定会炸。此时注意到 $V$ 的范围很小，所以如果一个数 $x$ 是不自由的，记它所含的某个平方因子为 $p^2$，则 $p\le 100$。那么考虑去数不合法的点对，枚举它们的 gcd 的某些不含平方因子的 $p$，此时复杂度就会对很多。

具体地，对于某个不含平方因子的 $p$，去算出 gcd 是 $p^2$ 的倍数的点对数，但是此时会算重，简单容斥一下即可。容斥的式子就是，记容斥前 $p$ 上存的点对数为 $f_p$，容斥后 $p$ 上存的点对数为 $g_p$，则 $g_p=f_p-\sum_{p\mid d,p<d} g_d$。

当然了，在算不合法的点对总数的时候，可以直接考虑把 $f_p$ 乘上某个容斥系数，然后加起来。容易发现这个容斥系数就是 $-\mu(p)$。没发现也没事，也可以直接算这个容斥系数，由于 $p\le 100$ 所以这么做复杂度也是对的。

于是现在只需要对于每个 $p$ 快速求出有多少个 $i\in[l,r]$ 满足 $p^2\mid a_i$。有一种想法是对于每个 $p$ 都开一个树状数组，然后修改 $a_i$ 的时候枚举所有满足 $p^2\mid a_i$ 的 $p$，对它的树状数组进行修改。

但是复杂度还能更优。

注意到每次修改的次数是常数量级的，每次查询的次数是 $\sqrt{V}$ 量级的。所以考虑使用分块平衡修改与查询之间的时间复杂度。

考虑维护每块块内的前缀和，和整块之间的前缀和，那么每次查询对于散块部分使用前者查询，对于整块部分使用后者查询，于是单次修改的时间复杂度是 $O(\sqrt{n})$，单次查询的时间复杂度是 $O(1)$。

那么整体的时间复杂度就做到了 $O(m(\sqrt{n}+\sqrt{V}))$。

# CODE：
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
vector<int> ddy[10010];
vector<int> pp[110];
int cnt[110];
ll f[110];
int n,m,B;
int dy[300010];
int a[300010];
int s[101][300001],v[110][560];
ll S[110];
inline void change(int k,int pos,int c)
{
	for(register int i=pos;i<=min(dy[pos]*B,n);i++) s[k][i]+=c;
	for(register int i=dy[pos];i<=dy[n];i++) v[k][i]+=c;
}
inline int Get(int k,int l,int r)
{
	if(l==(dy[l]-1)*B+1) return s[k][r];
	return s[k][r]-s[k][l-1];
}
inline int query(int k,int l,int r)
{
	if(dy[l]==dy[r]) return Get(k,l,r);
	return Get(k,l,dy[l]*B)+Get(k,(dy[r]-1)*B+1,r)+(v[k][dy[r]-1]-v[k][dy[l]]);
}
int main()
{
	for(register int i=2;i<=100;i++)
	{
		if(ddy[i].size()) continue;
		for(register int j=1;1ll*(i*i)*j<=1e4;j++) ddy[(i*i)*j].push_back(i);
	}
	for(register int i=2;i<=100;i++)
		for(register int j=1;1ll*i*j<=100;j++)
			pp[i*j].push_back(i);
	for(register int i=2;i<=100;i++)
	{
		if(cnt[i]) continue;
		for(register int j=1;1ll*i*j<=100;j++) cnt[i*j]++;
	}
	for(register int i=2;i<=100;i++)
	{
		if(ddy[i].size()) continue;
		for(register int j=0;j<pp[i].size();j++)
		{
			int x=pp[i][j];
			if((cnt[x]&1)==(cnt[i]&1)) f[i]++;
			else f[i]--;
		}
	}
	scanf("%d%d",&n,&m),B=sqrt(n);
	for(register int i=1;i<=n;i++) dy[i]=(i-1)/B+1;
	for(register int i=1;i<=n;i++) scanf("%d",&a[i]);
	for(register int i=1;i<=n;i++)
		for(register int j=0;j<ddy[a[i]].size();j++)
			change(ddy[a[i]][j],i,1);
	while(m--)
	{
		char op;
		cin>>op;
		if(op=='U')
		{
			int pos,x;
			scanf("%d%d",&pos,&x);
			for(register int i=0;i<ddy[a[pos]].size();i++) change(ddy[a[pos]][i],pos,-1);
			a[pos]=x;
			for(register int i=0;i<ddy[a[pos]].size();i++) change(ddy[a[pos]][i],pos,1);
		}
		if(op=='Q')
		{
			int l,r;
			scanf("%d%d",&l,&r);
			for(register int i=2;i<=100;i++) if(!ddy[i].size()) S[i]=query(i,l,r);
			for(register int i=2;i<=100;i++) if(!ddy[i].size()) S[i]=(S[i]+1)*S[i]/2;
			ll len=r-l+1;
			ll ans=(len+1)*len/2;
			for(register int i=2;i<=100;i++)
			{
				if(!ddy[i].size())
				{
					if(f[i]>0) ans-=S[i];
					else ans+=S[i];
				}
			}
			printf("%lld\n",ans);
		}
	}
	return 0;
}
```
