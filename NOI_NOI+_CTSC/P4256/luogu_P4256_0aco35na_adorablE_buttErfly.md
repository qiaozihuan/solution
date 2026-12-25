其实还是需要一点思维的（？

我们发现，题目预估值的范围有一点可疑，在 $1$ 和 $100$ 之间。

这就启示我们将质因数压起来。

具体来讲，

$2^7=128>100$，所以只用 $6$ 个二进制位就能表示所有 $2$ 的个数。

对于其他质数同理。于是我们需要 $6+4+2\times2+1\times(25-1-1-2)=35$ 位二进制位就可以表示一个数，而这显然可以用 long long 来存。

之后就可以用线段树做到 $O(n\log n)$。

Code:

```
#include<bits/stdc++.h>
using namespace std;
int p[35]={2,2,2,2,2,2,3,3,3,3,5,5,7,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97};
int n,q,a[300005];
long long getnum(int x)
{
	long long res=0;
	for(int i=0;i<35;i++)
	{
		if(x%p[i])continue;
		res|=(1ll<<i);
		x/=p[i];
	}
	return res;
}
int getans(long long x,int mod)
{
	int res=1;
	for(int i=0;i<35;i++)if(x&(1ll<<i))(res*=p[i])%=mod;
	return res;
}
struct node
{
	long long lcm,gcd;
	int lazy;
	bool hslz;
	node operator+(node a)
	{
		node p;
		p.lcm=lcm|a.lcm;
		p.gcd=gcd&a.gcd;
		return p;
	}
}sg[1200005];
void pushup(int u)
{
	bool lz=sg[u].hslz;
	sg[u]=sg[u<<1]+sg[u<<1|1];
	sg[u].hslz=lz;
}
void pushlazy(int u,int lz)
{
	sg[u].lazy=lz;
	sg[u].hslz=true;
	sg[u].lcm=sg[u].gcd=getnum(lz);
}
void pushdown(int u)
{
	if(sg[u].hslz)
	{
		pushlazy(u<<1,sg[u].lazy);
		pushlazy(u<<1|1,sg[u].lazy);
		sg[u].hslz=false;
	}
}
void build(int u,int l,int r)
{
	if(l==r)
	{
		sg[u].hslz=false;
		sg[u].lcm=sg[u].gcd=getnum(a[l]);
		return;
	}
	int mid=l+r>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	pushup(u);
}
void update(int u,int l,int r,int L,int R,int c)
{
	if(L<=l&&r<=R)
	{
		pushlazy(u,c);
		return;
	}
	pushdown(u);
	int mid=l+r>>1;
	if(L<=mid)update(u<<1,l,mid,L,R,c);
	if(R>mid)update(u<<1|1,mid+1,r,L,R,c);
	pushup(u);
}
node query(int u,int l,int r,int L,int R)
{
	if(L<=l&&r<=R)return sg[u];
	pushdown(u);
	node res;
	res.lcm=0;
	res.gcd=(1ll<<35)-1;
	int mid=l+r>>1;
	if(L<=mid)res=res+query(u<<1,l,mid,L,R);
	if(R>mid)res=res+query(u<<1|1,mid+1,r,L,R);
	return res;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i];
	build(1,1,n);
	while(q--)
	{
		string op;
		int l,r,p;
		cin>>op>>l>>r>>p;
		if(op=="C")update(1,1,n,l,r,p);
		if(op=="L")cout<<getans(query(1,1,n,l,r).lcm,p)%p<<'\n';
		if(op=="G")cout<<getans(query(1,1,n,l,r).gcd,p)%p<<'\n';
		if(op=="S")
		{
			long long s=query(1,1,n,l,r).gcd;
			int ans=1,pre=1;
			for(int i=0;i<6;i++)if(s&(1ll<<i))pre++;
			(ans*=pre)%=p;
			pre=1;
			for(int i=6;i<10;i++)if(s&(1ll<<i))pre++;
			(ans*=pre)%=p;
			pre=1;
			for(int i=10;i<12;i++)if(s&(1ll<<i))pre++;
			(ans*=pre)%=p;
			pre=1;
			for(int i=12;i<14;i++)if(s&(1ll<<i))pre++;
			(ans*=pre)%=p;
			for(int i=14;i<35;i++)if(s&(1ll<<i))(ans*=2)%=p;
			cout<<ans<<'\n';
		}
	}
}
```
