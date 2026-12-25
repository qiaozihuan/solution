首先哈希一遍，$h_i=10h_{i-1}+s_i$。然后有朴素 dp：$f_{i,0/1}$ 表示划分完前 $i$ 个字符，最后一段是否能被 $d$ 整除的方案数。

若 $[j+1,i]$ 是 $d$ 的倍数，即 $h_i\equiv h_{j}10^{i-j}\pmod d$，那么有转移 $f_{i,1}\leftarrow f_{j,0}+f_{j,1}$。否则若不是 $d$ 的倍数，有 $f_{i,0}\leftarrow f_{j,1}$。

考虑 $\gcd(d,10)=1$，此时原来判断区间合法的条件可以变成：$h_i10^{-i}\equiv h_{j}10^{-j}\pmod d$，这是因为此时 $10$ 在模 $d$ 意义下有逆元，开一个桶维护可以做到线性。

若 $\gcd(d,10)\neq1$，那么没有逆元，并且 $0$ 会让我们无法使用等式的性质，因此把 $d$ 拆分为 $ab$，其中 $a=2^{c_1}5^{c_2}$。

这样由于 $a,b$ 互质，那么 $h_i\equiv h_{j}10^{i-j}\pmod d$ 就等价于 $h_i\equiv h_{j}10^{i-j}\pmod a\land h_i\equiv h_{j}10^{i-j}\pmod b$，因为 $d=\operatorname{lcm}(a,b)$。

然后对于 $h_i\equiv h_{j}10^{i-j}\pmod a$ 这个条件，由于 $10$ 同时包含 $2,5$ 两个因子，而 $a$ 最多包含 $20$ 个，因此当 $i-j>20$ 的时候，这个条件就等价于 $h_i=0$。

对于 $h_i\equiv h_{j}10^{i-j}\pmod b$ 这个条件，此时 $\gcd(b,10)=1$，因此 $10$ 在模 $b$ 意义下有逆元，和前面的方法一样做就行，由于 $b$ 不一定是质数所以求逆元需要 exgcd。

也就是对于离 $i$ 最近的 $20$ 个 $j$ 暴力，对于其他的 $j$ 只考虑条件 $2$ 再用桶维护，关键在于逆元。

时间复杂度 $O(Tn\log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define mod 1000000007
#define N 100005
#define M 1000005
using namespace std;
string s;
int n,m1,m2,tag,h1[N],h2[N],p1[N],p2[N],p3[N],f[N][2],g[M],h[M];
void exgcd(int a,int b,int &x,int &y)
{
	if(a%b==0) x=0,y=1;
	else exgcd(b,a%b,y,x),y-=a/b*x;
	return;
}
int inv(int a,int m)
{
	int x,y;
	exgcd(a,m,x,y);
	return (x+m)%m;
}
void solve(int T)
{
	cin>>s>>m2;
	n=s.size();
	s=" "+s;
	m1=1;
	while(m2%2==0) m2/=2,m1*=2;
	while(m2%5==0) m2/=5,m1*=5;
	h1[0]=h2[0]=0,p1[0]=p2[0]=1;
	f[0][0]=0,f[0][1]=1;
	for(int i=1;i<=n;i++) h1[i]=(h1[i-1]*10+s[i]-'0')%m1,p1[i]=p1[i-1]*10%m1;
	for(int i=1;i<=n;i++) h2[i]=(h2[i-1]*10+s[i]-'0')%m2,p2[i]=p2[i-1]*10%m2;
	p3[1]=inv(10,m2);
	for(int i=2;i<=n;i++) p3[i]=p3[i-1]*p3[1]%m2;
	tag=0;
	for(int i=1;i<=n;i++)
	{
		f[i][0]=f[i][1]=0;
		for(int j=max(0ll,i-20);j<i;j++)
		{
			if(h1[i]==h1[j]*p1[i-j]%m1&&h2[i]==h2[j]*p2[i-j]%m2) f[i][1]=(f[i][1]+f[j][0]+f[j][1])%mod;
			else f[i][0]=(f[i][0]+f[j][1])%mod;
		}
		if(i>=21)
		{
			int j=i-21;
			g[h2[j]*p3[j]%m2]=(g[h2[j]*p3[j]%m2]+f[j][0]+f[j][1])%mod;
			tag=(tag+f[j][1])%mod;
			h[h2[j]*p3[j]%m2]=(h[h2[j]*p3[j]%m2]-f[j][1])%mod;
		}
		if(h1[i]==0)
		{
			f[i][1]=(f[i][1]+g[h2[i]*p3[i]%m2])%mod;
			f[i][0]=(f[i][0]+h[h2[i]*p3[i]%m2]+tag)%mod;
		}
		else f[i][0]=(f[i][0]+tag)%mod;
	}
	for(int i=0;i<=n;i++) g[h2[i]*p3[i]%m2]=h[h2[i]*p3[i]%m2]=0;
	cout<<"Case #"<<T<<": "<<((f[n][0]+f[n][1])%mod+mod)%mod<<"\n";
	return;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int t;
	cin>>t;
	for(int i=1;i<=t;i++) solve(i);
	return 0;
}
```
