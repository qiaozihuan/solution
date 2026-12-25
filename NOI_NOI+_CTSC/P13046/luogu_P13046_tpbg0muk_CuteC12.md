简单 dp，写一个简短且无需 exgcd 的做法。本文全部同余式以 $D$ 为模。

原串记做 $a_i$。暴力 dp 中，记 $dp0_i$ 表示以 $i$ 结尾，最后一段不被 $D$ 整除的方案数，$dp1_i$ 表示以 $i$ 结尾，最后一段被 $D$ 整除的方案数。枚举转移点 $j \in [1,i]$ 转移。为方便，设 $s0_i$ 为 $dp0_i$ 的前缀和数组，$s1_i$ 类似。于是有式子

$$ dp0_i=s1_{i-1}-\sum_{j=1}^{i}[D|区间 [j,i]形成的数字]dp1_{j-1} $$

$$ dp1_i=\sum_{j=1}^{i}[D|区间 [j,i]形成的数字]dp0_{j-1}+\sum_{j=1}^{i}[D|区间 [j,i]形成的数字]dp1_{j-1} $$

为了使式子整齐，记 

$$S0_i=\sum_{j=1}^{i}[D|区间 [j,i]形成的数字]dp0_{j-1}$$

$$S1_i=\sum_{j=1}^{i}[D|区间 [j,i]形成的数字]dp1_{j-1}$$

我们应当找到快速维护 $S$ 的方法哦。

从 $\gcd(D,10)=1$ 切入。前缀和一下，尝试用字符串哈希的形式。$s_i=\sum\limits_{j=1}^{i}10^{i-j}a_j$。整除的条件就是 $s_i \equiv s_{j-1}\times 10^{i-j+1}$。不太对称呢。需要更改 $s_i$ 的定义。

$s_i=\sum\limits_{j=1}^{i}10^{n-j}a_j$。同余的条件就是 $\frac{s_i}{10^{n-i}} \equiv \frac{s_{j-1}}{10^{n-i}}$，下面不就消掉了吗，开两个以 $s_j$ 为下标的桶就好啦。

否则呢，说明 $D$ 有 $2$ 和 $5$ 作为因子。然后三权分立。$D=D' \times 2^{c_2} \times 5^{c_5}$。原来的同余式拆分成了三个，需要同时满足。然后发现模 $2$ 的次幂和模 $5$ 的次幂都非常的棍，因为太高的数位的模一定是 $0$。也就是说，如果转移点 $j$ 距离 $i$ 很远，它对 $2$ 的次幂和 $5$ 的次幂的模的情况都是相同的，只需要判对 $D'$ 的模就好啦，同部分分做法。很近的呢，需要距离小于 $\max(c2,c5)$ 才需要暴力转。最终，复杂度是 $O(T(n \log D+D))$。

放上代码。模拟赛中只开了一秒，不过稍微卡卡问题不大哦。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+8,D=1e6+8,M=1e9+7;
int T,n,dy,d,d2,d5,c2,c5,k,a[N],s[N],s2[N],s5[N],dp0[N],dp1[N],SS0[D],SS1[D];
string S;
long long p10[N];
void check(int &x,int y,int &x_,int y_)	{x=(x+y)%M;x_=(x_+y_)%M;}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>T;
	for(int Tc=1;Tc<=T;Tc++)
	{
		cin>>S>>d;dy=d;
		n=S.size();
		for(int i=1;i<=n;i++)	a[i]=S[i-1]-48;
		p10[0]=1;
		for(int i=1;i<=n;i++)	p10[i]=p10[i-1]*10%d;
		d2=d5=1;c2=c5=0;
		while(d%2==0)	d2<<=1,d>>=1,c2++;
		while(d%5==0)	d5*=5,d/=5,c5++;
		k=max(c2,c5)+1;
		for(int i=1;i<=n;i++)
		{
			s[i]=(s[i-1]+p10[n-i]*a[i])%d;
			s2[i]=(s2[i-1]*10+a[i])&(d2-1);
			s5[i]=(s5[i-1]*10+a[i])%d5;
		}
		memset(SS0,0,sizeof(SS0));
		memset(SS1,0,sizeof(SS1));
		dp1[0]=1;
		for(int i=1,s0=0,s1=1;i<=n;i++)
		{
			int S0=0,S1=0;
			for(int j=i,s=0;j>=max(i-k,1);j--)
			{
				s=(s+a[j]*p10[i-j])%dy;
				if(!s)	check(S0,dp0[j-1],S1,dp1[j-1]);
			}
			if(s2[i]==0&&s5[i]==0)	check(S0,SS0[s[i]],S1,SS1[s[i]]);
			if(i>k)	check(SS0[s[i-k-1]],dp0[i-k-1],SS1[s[i-k-1]],dp1[i-k-1]);
			dp0[i]=(s1-S1)%M;
			dp1[i]=(S0+S1)%M;
			check(s0,dp0[i],s1,dp1[i]);
		}
		cout<<((dp0[n]+dp1[n])%M+M)%M<<'\n';
	}
	return 0;
}
```
