## 前言

首先这个时间限制是何意味。

还有某个市的同学应该知道这题是什么吧......

## 正文

首先考虑一个暴力的分段 $\text{dp}$，我们令 $f_{i,0/1}$ 表示说当前划分段结尾为 $i$ 时是否合法，$1$ 表示合法，$0$ 表示不合法，转移只需要枚举断点 $j$ 判断这一段是否合法然后加上即可，时间复杂度 $O(n^2)$。

考虑合法串的本质，令 $a_i$  前缀 $[1,i]$ 所代表的数字模 $D$ 的结果，区间 $[l,r]$ 合法的充要条件是 $\text{sum}_r-\text{sum}_{l-1} \times 10^{r-l+1} \equiv 0 \ (\text{mod } D)$。

在 $\gcd(D,10)=1$ 时，上面的条件等价 $\text{sum}_r = \text{sum}_{l-1}$，开一个桶优化转移即可。否则，我们对 $10 = 2 \times 5$ 的性质利用起来，令 $D = 2^x\times 5^y \times d$，此时有 $\gcd(d,10)=1$，这里我们按照刚刚的做法开个桶就可以了。

反之，我们发现 $2^x\times 5^y$ 一定是 $10^{\max(x,y)}$ 的因子，这一部分直接暴力做就可以了，长度不会超过 $\log D$ 级别。

时间复杂度 $O(n \log D)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+5,mod=1e9+7;
int t,n,D,a[N],dp[N][2],h[N],pow1[N],pow2[N],sum[N],g[N][2];
string s;
void work(int wyt){
	cin >> s >> D;n=s.size();s=" "+s;s[n+1]='0';
	for(int i = 1;i <= n;i++)a[i]=s[i]-'0';
	int m = D,cnt1=0,cnt2=0,mul=1;
	while(m%2==0)m/=2,mul*=2,cnt1++;
	while(m%5==0)m/=5,mul*=5,cnt2++;
	pow1[0]=1%m,pow2[0]=1%mul;
	for(int i = 1;i <= n;i++){
		pow1[i]=pow1[i-1]*10%m;
		pow2[i]=pow2[i-1]*10%mul;
	}sum[n+1]=0;
	for(int i = n;i >= 1;i--)sum[i]=(sum[i+1]+a[i]*pow1[n-i])%m;
	for(int i = 1;i <= n+1;i++)dp[i][0]=dp[i][1]=0;
	for(int i = 0;i <= m;i++)g[i][0]=g[i][1]=0;
	dp[0][0]=0,h[0]=dp[0][1]=1;g[sum[1]][0]=0,g[sum[1]][1]=1;
	for(int i = 1;i <= n;i++){
		int num=0,tag1=0,tag2=0;
		for(int j = i;j >= max(1ll,i-max(cnt1,cnt2)-1)&&pow2[i-j]!=0 ;j--){
			num=(num+pow2[i-j]*a[j])%mul;
			if(sum[i+1]==sum[j]){
				tag1=(tag1+dp[j-1][1])%mod;
				tag2=(tag2+dp[j-1][0])%mod;
			}
			if(!num&&sum[i+1]==sum[j]){
				dp[i][0]=(dp[i][0]-dp[j-1][1]+mod)%mod;
				dp[i][1]=(dp[i][1]+dp[j-1][0]+dp[j-1][1])%mod;
			}
		}
		if(!num){
			dp[i][0]=(dp[i][0]+tag1-g[sum[i+1]][1]+mod)%mod;
			dp[i][1]=(dp[i][1]+g[sum[i+1]][1]+g[sum[i+1]][0]-tag1-tag2+mod)%mod;
		}
		dp[i][0]=(dp[i][0]+h[i-1])%mod;h[i]=(h[i-1]+dp[i][1])%mod;
		g[sum[i+1]][0]=(g[sum[i+1]][0]+dp[i][0])%mod;
		g[sum[i+1]][1]=(g[sum[i+1]][1]+dp[i][1])%mod;
	}
	cout <<"Case #" << wyt<<": "<< (dp[n][1]+dp[n][0])%mod << "\n";
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> t;
	for(int i = 1;i <= t;i++)work(i);	
	return 0;
}
```
