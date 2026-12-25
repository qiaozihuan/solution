出题人来写个题解。

做法的核心是分块。将序列分为长度为 $B$ 的一些块，并维护块内每个位置不断向后跳时第一次跳出块时对应的位置和这个过程中 $a_x$ 的总和，则可以 $O\left(\dfrac{n}{B}\right)$ 的处理一次查询。修改虽然是区间修改，但维护新的跳到的位置时，$\gcd(x,a_x)$ 的改变次数最多是 $x$ 质因子分解后对应幂次的总和，可以说明总的改变次数是 $O(n\log\log n)$ 的，因此可以用 set 对每个质数维护还可能被修改的位置，每次修改时暴力重构整个块；而对于维护一路上的权值和，可以对整块的修改打标记、散块的修改直接暴力，复杂度为 $O\left(B+\dfrac{n}{B}\right)$。因此总的复杂度大致为 $O\left(q\left(B+\dfrac{n}{B}\right)+n\log\log n\cdot (B+\log n)\right)$，综合分析常数和理论结果，大致取 $B=200\sim250$ 时最优。

原题时限 $4s$，std 即使开 $B=500$ 也能 $2s$ 跑完，所以应该完全不卡常。事实上赛时一些 $O(q\sqrt n\log n)$ 复杂度的都可以卡过去。

代码：


```cpp
#include<iostream>
#include<cstdio>
#include<set>
using namespace std;
const int B=250,mod=998244353;
int n,q,op,l,r,c,x,ks,a[250005],rs[250005],cd[250005],cv[250005],tag[1005];
int cnt,p[250005];bool v[250005];set<int> s[250005];
template<typename T> void Read(T &x)
{
	x=0;char ch=getchar();
	while(ch<'0'||ch>'9') ch=getchar();
	while(ch>='0'&&ch<='9') x=x*10+(ch^48),ch=getchar();
}
void init(int n)
{
	for(int i=2;i<=n;i++)
		if(!v[i])
		{
			p[++cnt]=i;
			for(int j=i*2;j<=n;j+=i) v[j]=1;
		}
}
int gcd(int x,int y){return y==0?x:gcd(y,x%y);}
void upd(int l,int r,int cs,int cp)
{
	auto be=s[cp].lower_bound(l);
	while(be!=s[cp].end()&&*be<=r)
	{
		int now=*be;int nr=now/rs[now],cc=0;
		while(nr%cp==0&&cc<cs) nr/=cp,rs[now]*=cp,cc++;
		int bl=(now-1)/B+1,L=(bl-1)*B+1,R=min(n,bl*B);int nto=now+rs[now];
		if(nto>n) cd[now]=n+1,cv[now]=a[now];
		else if(nto>R) cd[now]=nto,cv[now]=a[now];
		else cd[now]=cd[nto],cv[now]=(a[now]+cv[nto])%mod;
		for(int i=now-1;i>=L;i--)
		{
			int to=i+rs[i];
			if(to>n) cd[i]=n+1,cv[i]=a[i];
			else if(to>R) cd[i]=to,cv[i]=a[i];
			else cd[i]=cd[to],cv[i]=(a[i]+cv[to])%mod;
		}
		if(nr%cp) be=s[cp].erase(be);
		else be++;
	}
}
void rb(int x,int l,int r,int c)
{
	int L=(x-1)*B+1,R=min(n,x*B);
	for(int i=L;i<=R;i++)
	{
		a[i]=1ll*a[i]*tag[x]%mod;
		if(l<=i&&i<=r) a[i]=1ll*a[i]*c%mod;
	}
	for(int i=R;i>=L;i--)
	{
		int to=i+rs[i];
		if(to>n) cd[i]=n+1,cv[i]=a[i];
		else if(to>R) cd[i]=to,cv[i]=a[i];
		else cd[i]=cd[to],cv[i]=(a[i]+cv[to])%mod;
	}
	tag[x]=1;
}
int main()
{
	Read(n);Read(q);
	for(int i=1;i<=n;i++) Read(a[i]),rs[i]=gcd(i,a[i]);
	init(n);
	for(int i=1;i<=n;i++)
	{
		int tmp=i/rs[i];
		for(int j=1;p[j]*p[j]<=tmp;j++)
			if(tmp%p[j]==0)
			{
				s[p[j]].insert(i);
				while(tmp%p[j]==0) tmp/=p[j];
			}
		if(tmp>1) s[tmp].insert(i);
	}
	ks=(n-1)/B+1;
	for(int i=ks;i>=1;i--)
	{
		int L=(i-1)*B+1,R=min(n,i*B);
		for(int j=R;j>=L;j--)
		{
			int to=j+rs[j];
			if(to>n) cd[j]=n+1,cv[j]=a[j];
			else if(to>R) cd[j]=to,cv[j]=a[j];
			else cd[j]=cd[to],cv[j]=(a[j]+cv[to])%mod;
		}
		tag[i]=1;
	}
	while(q--)
	{
		Read(op);
		if(op==1)
		{
			Read(l);Read(r);Read(c);
			int tc=c;
			for(int j=1;p[j]*p[j]<=tc;j++)
				if(tc%p[j]==0) 
				{
					int cs=0;while(tc%p[j]==0) tc/=p[j],cs++;
					upd(l,r,cs,p[j]);
				}
			if(tc>1) upd(l,r,1,tc);
			int bl=(l-1)/B+1,br=(r-1)/B+1;
			for(int i=bl+1;i<=br-1;i++) tag[i]=1ll*tag[i]*c%mod;
			if(bl==br) rb(bl,l,r,c);
			else rb(bl,l,bl*B,c),rb(br,(br-1)*B+1,r,c);
		}
		if(op==2)
		{
			Read(x);
			int ans=0,dq=x;
			while(dq<=n)
			{
				int bl=(dq-1)/B+1;
				ans=(ans+1ll*tag[bl]*cv[dq])%mod;
				dq=cd[dq];
			}
			printf("%d\n",ans);
		}
	}
	return 0;
}
```
