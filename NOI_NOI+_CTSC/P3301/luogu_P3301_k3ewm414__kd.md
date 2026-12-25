# P3301 [SDOI2013] 方程
首先考虑如果没有限制条件，答案显然为  $	{n-1\choose m-1}$ 。 
再来考虑限制条件二，我们可以转化为求  $x_{n1+i}-a_{x1+i}+1>0$ 的构造方案。针对条件一，我们无法直接求得，考虑容斥，用整体方案数去掉不合法方案数即可。

本题的难点主要在于 $p$ 不是质数，无法直接求逆元，考虑拓展卢卡斯，再略微记忆化卡常即可。 


```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int T,P,n,n1,n2,m,mod,tot;
map<pair<int,int>,int> mp;
struct node
{
	int x,y;
}cnt[1000005];
int a[1000005],p[1000005],ans[1000005];
int ksm(int x,int y,int p)
{
	int sum=1;
	while(y)
	{
		if(y&1) sum=sum*x%p;
		x=x*x%p;
		y>>=1;
	}
	return sum;
}//快速幂 
int fac(int x,int p,int pk)
{
	int tmp=1;
	if(!x) return 1;
	if(mp.count({p,pk})) tmp=mp[{p,pk}];
	else{
		for(int i=1;i<pk;i++)
			if(i%p)
				tmp=tmp*i%pk;
		mp[{p,pk}]=tmp;
	}//记忆化 
	tmp=ksm(tmp,x/pk,pk);
	int maxn=x%pk;
	for(int i=1;i<=maxn;i++)
		if(i%p)
			tmp=tmp*i%pk;
	return tmp*fac(x/p,p,pk)%pk;
}//求n!的阶乘去掉所有p的因子在模pk意义下大小 
void exgcd(int a,int b,int &x,int &y)
{
	if(!b)
	{
		x=1,y=0;
		return ;
	}
	int xx,yy;
	exgcd(b,a%b,xx,yy);
	x=yy;
	y=xx-a/b*yy;
}//拓展欧拉函数，即求a*x+p*y=1中x,y大小 
int inv(int a,int p)
{
	int x,y;
	exgcd(a,p,x,y);
	return (x%p+p)%p;
}//求逆元 
int C(int a,int b,int p,int pk)
{
	if(a<b) return 0;
	int f1=fac(a,p,pk),f2=fac(b,p,pk),f3=fac(a-b,p,pk),tmp=0,flag=a-b;
	while(a) tmp=tmp+a/p,a=a/p;//寻找a!阶乘中p因子个数 
	while(b) tmp=tmp-b/p,b=b/p;
	while(flag) tmp=tmp-flag/p,flag=flag/p;
	return f1%pk*inv(f2,pk)%pk*inv(f3,pk)%pk*ksm(p,tmp,pk)%pk;
}
inline int read(){
	int x=0,f=1;char ch=getchar();
	while(ch>'9'||ch<'0'){if(ch=='-')f=-1;ch=getchar();}
	while(ch<='9'&&ch>='0')x=x*10+ch-'0',ch=getchar();
	return x*f;
}//快读 
int exlucas(int n,int m,int p)
{
	int total=0;
	swap(n,m);
	if(n<m) return 0;
	if(!m) return 0;
	for(int i=1;i<=tot;i++)
		ans[i]=C(n,m,cnt[i].x,cnt[i].y);
	for(int i=1;i<=tot;i++)
		total=(total+ans[i]*(mod/cnt[i].y)%mod*inv(mod/cnt[i].y,cnt[i].y)%mod)%mod;//中国剩余定理（CRT） 
	return total;
}
signed main()
{
	T=read();P=read();
	mod=P;
	for(int i=2;i<=P;i++)
	{
		int now=1;
		while(P%i==0)
			P=P/i,now=now*i;
		if(now>1) cnt[++tot]=((node){i,now});
	}
	if(P>1) cnt[++tot]=((node){P,P});//预处理p的因子 
	P=mod;
	int sum=0,sum1=0,w=0,total=0;
	while(T--)
	{
		sum=0,sum1=0,w=0,total=0;
		n=read();n1=read();n2=read();m=read();
		for(int i=1;i<=n1;i++) a[i]=read();
		for(int i=1;i<=n2;i++) m=m-read()+1;
		int len=(1<<n1);
		for(int i=0;i<len;i++)
		{
			int flag=0,tmp=m;
			for(int j=0;j<n1;j++)
				if(i&(1<<j))
					flag++,tmp-=a[j+1];
			if(flag&1) total=(total-exlucas(n-1,tmp-1,P)+mod)%mod;
			else total=(total+exlucas(n-1,tmp-1,P))%mod;
		}//容斥原理 
		printf("%lld\n",total);
	}
	return 0;
}
```
