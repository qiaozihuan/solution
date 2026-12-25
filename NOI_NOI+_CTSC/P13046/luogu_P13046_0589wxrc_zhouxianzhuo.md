令 $n=|S|$。

显然有朴素的 $O(n^2)$ DP。即设 $f_{i,0/1}$ 为将 $S$ 的前 $i$ 位分割，满足第 $i$ 位所在的段能或不能被 $D$ 整除的方案数。

定义 $pre_i$ 为 $S$ 的前 $i$ 位在 ${}\bmod D$ 意义下表示的数。

枚举 $0\le j<i$，那么转移显然：

* 若 $pre_i-10^{i-j}\times pre_j\not\equiv0\pmod{D}$，则
  $$
  f_{i,0}\leftarrow f_{i,0}+f_{j,1}
  $$

* 若 $pre_i-10^{i-j}\times pre_j\equiv0\pmod{D}$，则
  $$
  f_{i,1}\leftarrow f_{i,1}+f_{j,0}+f_{j,1}
  $$

考虑优化，以第二种转移为例，将其条件移项得：
$$
pre_i\equiv10^{i-j}\times pre_j\pmod{D}
$$

* 若 $D\perp10$，即 $10$ 在 ${}\bmod D$ 意义下存在逆元，则条件可化为：
  $$
  10^{-i}\times pre_i\equiv10^{-j}\times pre_j\pmod{D}
  $$

  此时可以 $(10^{-i}\times pre_i)\bmod D$ 为键值开桶 $O(1)$ 转移。

由上启发，将 $D$ 的所有 $2,5$ 因子提出，分解成 $a\times b$，其中 $a=2^{c_2}\times5^{c_5}$，$b\perp10$，则：
$$
pre_i\equiv10^{i-j}\times pre_j\pmod{D}\Leftrightarrow pre_i\equiv10^{i-j}\times pre_j\pmod{a}\land pre_i\equiv10^{i-j}\times pre_j\pmod{b}
$$

令 $c=\max(c_2,c_5)$，分类讨论：

* 若 $i-j\ge c$

  此时对于 ${}\bmod a$ 的条件，有
  $$
  pre_i\equiv10^{i-j}\times pre_j\pmod{a}\Leftrightarrow pre_i\equiv0\pmod{a}
  $$

  直接判即可。

  而对于 ${}\bmod b$ 的条件，可按上文做法开桶。

* 若 $i-j<c$

  由于 $c\le\log_2D$，所以对于每个 $i$，这样的 $j$ 不超过 $\log_2D$ 个，可以直接枚举转移。

结合两种情况转移即可，第一种转移同理，时间复杂度 $O(n\log_2D)$。

代码如下，具体看注释：
```cpp
#include<bits/stdc++.h>
#define id(x) ((long long)inv[x]*pre[x]%b)
using namespace std;
const int mod=1e9+7;
string s;
int n,d,c,a,b,pre[500010],inv[500010];
long long f[500010][2],tf[2][1000000],sum1;
void clear(){
	memset(tf,0,sizeof(tf));
	sum1=0;
}
//清空 
long long fp(long long x,int k,int mod){
	long long s=1;
	while(k>=1)
	{
		if(k&1)s=s*x%mod;
		x=x*x%mod;
		k>>=1;
	}
	return s;
}
void exgcd(int a,int b,long long &x,long long &y){
	if(b==0)
	{
		x=1;
		y=0;
		return;
	}
	long long xx,yy;
	exgcd(b,a%b,xx,yy);
	x=yy;
	y=xx-a/b*yy;
}
void init(){
	for(int i=1;i<=n;i++)
		pre[i]=(pre[i-1]*10+s[i]-'0')%d;
	//计算 pre 数组 
	b=d;
	int c2=0,c5=0;
	while(b%2==0)
	{
		c2+=1;
		b/=2;
	}
	while(b%5==0)
	{
		c5+=1;
		b/=5;
	}
	a=d/b;
	c=max(max(c2,c5),1);
	//计算 a,b,c 
	long long x,y;
	exgcd(fp(10,n,b),b,x,y);
	inv[n]=(x%b+b)%b;
	for(int i=n-1;i>=0;i--)
		inv[i]=inv[i+1]*10%b;
	//预处理 10 的幂在 mod b 意义下的逆元 
}
int main(){
	int t;
	scanf("%d",&t);
	for(int tt=1;tt<=t;tt++)
	{
		clear();
		cin>>s;
		scanf("%d",&d);
		n=s.size();
		s=' '+s;
		init();
		f[0][1]=1;
		for(int i=1;i<=n;i++)
		{
			sum1=(sum1+f[i-1][1])%mod;
			//计算 f[i][1] 的前缀和 
			if(i>=c)
			{
				int ti=id(i-c);
				tf[0][ti]=(tf[0][ti]+f[i-c][0])%mod;
				tf[1][ti]=(tf[1][ti]+f[i-c][1])%mod;
			}
			//将满足条件的 f 入桶 
			f[i][0]=sum1;
			f[i][1]=0;
			if(pre[i]%a==0)
			{
				int ti=id(i);
				f[i][0]=(f[i][0]-tf[1][ti]+mod)%mod;
				f[i][1]=(tf[0][ti]+tf[1][ti])%mod;
			}
			//第一种情况的转移 
			for(int j=i-1,pow=10;j>=max(i-c+1,0);j--,pow=pow*10%d)
			{
				if(pre[i]==(long long)pre[j]*pow%d)
				{
					f[i][0]=(f[i][0]-f[j][1]+mod)%mod;
					f[i][1]=(f[i][1]+f[j][0]+f[j][1])%mod;
				}
			}
			//第二种情况的转移 
		}
		printf("Case #%d: %lld\n",tt,(f[n][0]+f[n][1])%mod);
	}
	return 0;
}
```
