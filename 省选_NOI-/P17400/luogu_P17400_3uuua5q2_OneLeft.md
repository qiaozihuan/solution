## 题意
给定非负整数 $a_1,a_2,\dots,a_6$，有 $A_1\in[0,a_1],A_2\in[0,a_2],\dots,A_6\in[0,a_6]$，对于每一种不同的 $A_1,A_2,\dots,A_6$，求 $\max(|A_1-A_4|,|A_2-A_5|,|A_3-A_6|)\oplus A_1\oplus A_2\oplus A_3\oplus A_4\oplus A_5\oplus A_6$ 之和。
## 做法
直接算贡献很难算，考虑把贡献拆开。具体的，设二进制表达下第 $i$ 位在所有可能的情况中的出现次数为 $f_i$，则总答案为 $\sum2^if_i$。

考虑对于每一个 $2_i$ 求出其对应的 $f_i$。设 $cnt1_{i,j,0/1}$ 为：对于每一种不同的 $(A_1,A_4)$，满足 $|A_1-A_4|=i$，$A_1\oplus A_4$ 的第 $j$ 位为 $0/1$ 的方案数；$sum1_{i,j,0/1}$ 为绝对值不超过 $i$ 的，同理有 $cnt2$、$sum_2$、$cnt3$ 和 $sum3$。显然枚举 $\max(|A_1-A_4|,|A_2-A_5|,|A_3-A_6|)$，然后直接计算方案数即可，具体的式子见代码。

预处理时间复杂度为 $O(n^2\log n)$，算答案时间复杂度为 $n\log n$，可以通过此题。
## 代码
```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
using namespace std;
const int N=2e3+5,M=15;
ull cnt1[N][M][5],sum1[N][M][5],cnt2[N][M][5],sum2[N][M][5],cnt3[N][M][5],sum3[N][M][5];
void work()
{
	int a,b,c,d,e,f;cin>>a>>b>>c>>d>>e>>f;
	int mx=max({a,b,c,d,e,f});
	for(int i=0;i<=a;i++)
	for(int j=0;j<=d;j++)
	for(int k=0;k<=11;k++)
		cnt1[abs(i-j)][k][(i^j)>>k&1]++;
	for(int i=0;i<=b;i++)
	for(int j=0;j<=e;j++)
	for(int k=0;k<=11;k++)
		cnt2[abs(i-j)][k][(i^j)>>k&1]++;
	for(int i=0;i<=c;i++)
	for(int j=0;j<=f;j++)
	for(int k=0;k<=11;k++)
		cnt3[abs(i-j)][k][(i^j)>>k&1]++;
	for(int i=0;i<=mx;i++)
	for(int j=0;j<=11;j++)
	for(int k:{0,1})
	{
		sum1[i][j][k]=(i?sum1[i-1][j][k]:0)+cnt1[i][j][k];
		sum2[i][j][k]=(i?sum2[i-1][j][k]:0)+cnt2[i][j][k];
		sum3[i][j][k]=(i?sum3[i-1][j][k]:0)+cnt3[i][j][k];
	}
	ull ans=0;
	for(int i=0;i<=11;i++)
	{
		ull res=+cnt1[0][i][1]*cnt2[0][i][0]*cnt3[0][i][0]
			    +cnt1[0][i][0]*cnt2[0][i][1]*cnt3[0][i][0]
				+cnt1[0][i][0]*cnt2[0][i][0]*cnt3[0][i][1]
				+cnt1[0][i][1]*cnt2[0][i][1]*cnt3[0][i][1];
		for(int j=1;j<=mx;j++)
		{
			if(j&(1<<i))res+=cnt1[j][i][0]*sum2[j-1][i][0]*sum3[j-1][i][0]
							+cnt1[j][i][1]*sum2[j-1][i][1]*sum3[j-1][i][0]
							+cnt1[j][i][1]*sum2[j-1][i][0]*sum3[j-1][i][1]
							+cnt1[j][i][0]*sum2[j-1][i][1]*sum3[j-1][i][1]
							+sum1[j-1][i][0]*cnt2[j][i][0]*sum3[j-1][i][0]
							+sum1[j-1][i][1]*cnt2[j][i][1]*sum3[j-1][i][0]
							+sum1[j-1][i][1]*cnt2[j][i][0]*sum3[j-1][i][1]
							+sum1[j-1][i][0]*cnt2[j][i][1]*sum3[j-1][i][1]
							+sum1[j-1][i][0]*sum2[j-1][i][0]*cnt3[j][i][0]
							+sum1[j-1][i][1]*sum2[j-1][i][1]*cnt3[j][i][0]
							+sum1[j-1][i][1]*sum2[j-1][i][0]*cnt3[j][i][1]
							+sum1[j-1][i][0]*sum2[j-1][i][1]*cnt3[j][i][1]
							+cnt1[j][i][0]*cnt2[j][i][0]*sum3[j-1][i][0]
							+cnt1[j][i][1]*cnt2[j][i][1]*sum3[j-1][i][0]
							+cnt1[j][i][1]*cnt2[j][i][0]*sum3[j-1][i][1]
							+cnt1[j][i][0]*cnt2[j][i][1]*sum3[j-1][i][1]
							+cnt1[j][i][0]*sum2[j-1][i][0]*cnt3[j][i][0]
							+cnt1[j][i][1]*sum2[j-1][i][1]*cnt3[j][i][0]
							+cnt1[j][i][1]*sum2[j-1][i][0]*cnt3[j][i][1]
							+cnt1[j][i][0]*sum2[j-1][i][1]*cnt3[j][i][1]
							+sum1[j-1][i][0]*cnt2[j][i][0]*cnt3[j][i][0]
							+sum1[j-1][i][1]*cnt2[j][i][1]*cnt3[j][i][0]
							+sum1[j-1][i][1]*cnt2[j][i][0]*cnt3[j][i][1]
							+sum1[j-1][i][0]*cnt2[j][i][1]*cnt3[j][i][1]
							+cnt1[j][i][0]*cnt2[j][i][0]*cnt3[j][i][0]
							+cnt1[j][i][1]*cnt2[j][i][1]*cnt3[j][i][0]
							+cnt1[j][i][1]*cnt2[j][i][0]*cnt3[j][i][1]
							+cnt1[j][i][0]*cnt2[j][i][1]*cnt3[j][i][1];
			else res+=cnt1[j][i][1]*sum2[j-1][i][0]*sum3[j-1][i][0]
					 +cnt1[j][i][0]*sum2[j-1][i][1]*sum3[j-1][i][0]
					 +cnt1[j][i][0]*sum2[j-1][i][0]*sum3[j-1][i][1]
					 +cnt1[j][i][1]*sum2[j-1][i][1]*sum3[j-1][i][1]
					 +sum1[j-1][i][1]*cnt2[j][i][0]*sum3[j-1][i][0]
					 +sum1[j-1][i][0]*cnt2[j][i][1]*sum3[j-1][i][0]
					 +sum1[j-1][i][0]*cnt2[j][i][0]*sum3[j-1][i][1]
					 +sum1[j-1][i][1]*cnt2[j][i][1]*sum3[j-1][i][1]
					 +sum1[j-1][i][1]*sum2[j-1][i][0]*cnt3[j][i][0]
					 +sum1[j-1][i][0]*sum2[j-1][i][1]*cnt3[j][i][0]
					 +sum1[j-1][i][0]*sum2[j-1][i][0]*cnt3[j][i][1]
					 +sum1[j-1][i][1]*sum2[j-1][i][1]*cnt3[j][i][1]
					 +cnt1[j][i][1]*cnt2[j][i][0]*sum3[j-1][i][0]
					 +cnt1[j][i][0]*cnt2[j][i][1]*sum3[j-1][i][0]
					 +cnt1[j][i][0]*cnt2[j][i][0]*sum3[j-1][i][1]
					 +cnt1[j][i][1]*cnt2[j][i][1]*sum3[j-1][i][1]
					 +cnt1[j][i][1]*sum2[j-1][i][0]*cnt3[j][i][0]
					 +cnt1[j][i][0]*sum2[j-1][i][1]*cnt3[j][i][0]
					 +cnt1[j][i][0]*sum2[j-1][i][0]*cnt3[j][i][1]
					 +cnt1[j][i][1]*sum2[j-1][i][1]*cnt3[j][i][1]
					 +sum1[j-1][i][1]*cnt2[j][i][0]*cnt3[j][i][0]
					 +sum1[j-1][i][0]*cnt2[j][i][1]*cnt3[j][i][0]
					 +sum1[j-1][i][0]*cnt2[j][i][0]*cnt3[j][i][1]
					 +sum1[j-1][i][1]*cnt2[j][i][1]*cnt3[j][i][1]
					 +cnt1[j][i][1]*cnt2[j][i][0]*cnt3[j][i][0]
					 +cnt1[j][i][0]*cnt2[j][i][1]*cnt3[j][i][0]
					 +cnt1[j][i][0]*cnt2[j][i][0]*cnt3[j][i][1]
					 +cnt1[j][i][1]*cnt2[j][i][1]*cnt3[j][i][1];
		}
		ans+=(1ll<<i)*res;
	}
	cout<<ans<<'\n';
	for(int i=0;i<=mx;i++)
	for(int j=0;j<M;j++)
	for(int k:{0,1})
		sum1[i][j][k]=cnt1[i][j][k]=sum2[i][j][k]=cnt2[i][j][k]=sum3[i][j][k]=cnt3[i][j][k]=0;
}
signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	int _,num=0;cin>>_;
	for(;_;_--)cout<<"Case #"<<++num<<": ",work();
	return 0;
}
```
