# Solution

简单计数题。

首先考虑判定一个序列是否合法。

注意如果我们选择了 $i$ 使得 $a_i \leftarrow a_i-1$，$a_{i+1} \leftarrow a_{i+1}+1$。在 $a_{i+1} \neq a_i-1$ 的情况下，一定有操作前的序列 $\{a\}$ 的字典序（比较可重集，从大到小比较）比 $\{a'\}$ 大。而字典序在操作后显然不会变大，这样不就倒闭了吗。

所以要求任意时刻，若操作了 $i$ 一定有 $a_i - 1 = a_{i+1}$。

这个等价于：$a_i \ge \max_{1 \le j < i} a_j + 1$（对 $i=1$ 没有限制。）

这样会想到一个 DP：设 $dp_{i,j}$ 表示，前 $i$ 个数的最大值为 $j$。

转移是 $dp_{i,j} = 2 dp_{i-1,j} + \sum_{k < j}dp_{i-1,k}$。

有限制的情况稍微处理一下就行，这样得到了 $O(n V)$ 的做法。考虑优化。

只在关键点处记录 $dp_{i,0/1}$ 表示，当前最大值是 $a_i$ 还是 $a_i+1$。

考虑关键点之间的转移。如果转移到 $a_i$ 上，那么枚举最大值何时变为 $a_i$（其实只有在 $i$ 和不在 $i$ 两种本质不同的手段）。枚举之后，钦定 $(lst,i)$ 中某 $k$ 个时间点发生了最大值变化，最大值怎么变的就是一个组合数。而其他位置都能带来 $2$ 的贡献，再乘上二的幂即可。

如果转移到 $a_{i}+1$ 上，反而更加简单，因为你不用枚举是否在 $i$ 发生了最大值变化。

复杂度 $O(n)$。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=5e6+10,MOD=1e9+7,MAXM=100+10;
int n,q,c[MAXM],v[MAXM],frac[MAXN],inv[MAXN],pw[MAXN];
int qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return ans;
}
int dp[MAXM][2];
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q; frac[0]=1;ffor(i,1,n) frac[i]=frac[i-1]*i%MOD;
	inv[n]=qpow(frac[n],MOD-2); roff(i,n-1,0) inv[i]=inv[i+1]*(i+1)%MOD;
	pw[0]=1; ffor(i,1,n) pw[i]=pw[i-1]*2%MOD;
	ffor(i,1,q) cin>>c[i]>>v[i];
	dp[1][0]=1;
	ffor(i,2,q) {
		ffor(lst,0,1) {
			if(v[i-1]+lst<v[i]) {
				//在 (v[i-1]+lst,v[i]) 中钦定 t 个数
				//在 (c[i-1],c[i]) 中钦定 t 个位置
				//乘上 2^{c[i]-c[i-1]-1-t}
				int len1=v[i]-v[i-1]-lst-1,len2=c[i]-c[i-1]-1,mul=1;
				ffor(t,0,min(len1,len2)) {
					dp[i][0]=(dp[i][0]+mul*inv[t]%MOD*inv[t]%MOD*pw[len2-t]%MOD*dp[i-1][lst])%MOD;
					mul=mul*(len1-t)%MOD*(len2-t)%MOD;
				}
			}
			//Case 2. 在中间变为最大值，包括之前 
			if(v[i-1]+lst<=v[i]) {
				//在 (v[i-1]+lst,v[i]) 中钦定 t 个数
				//在 (c[i-1],c[i]) 中钦定 t+1 个位置
				//乘上 2^{c[i]-c[i-1]-t-2} 
				if(v[i-1]+lst==v[i]) dp[i][0]=(dp[i][0]+dp[i-1][lst]*pw[c[i]-c[i-1]-1])%MOD;
				else {
					int len1=v[i]-v[i-1]-lst-1,len2=c[i]-c[i-1]-1,mul=len2;
					ffor(t,0,min(len1,len2-1)) {
						dp[i][0]=(dp[i][0]+mul*inv[t]%MOD*inv[t+1]%MOD*pw[len2-t-1]%MOD*dp[i-1][lst])%MOD;
						mul=mul*(len1-t)%MOD*(len2-t-1)%MOD;
					}
				}
			}
			//转移到 1
			if(v[i-1]+lst<=v[i]+1) {
				//在 (v[i-1]+lst,v[i]] 中钦定 t 个数
				//在 (c[i-1],c[i]) 中钦定 t+1 个位置
				//乘上 2^{c[i]-c[i-1]-t-2} 
				if(v[i-1]+lst==v[i]+1) dp[i][1]=(dp[i][1]+dp[i-1][lst]*pw[c[i]-c[i-1]-1])%MOD;
				else {
					int len1=v[i]-v[i-1]-lst,len2=c[i]-c[i-1]-1,mul=len2;
					ffor(t,0,min(len1,len2-1)) {
						dp[i][1]=(dp[i][1]+mul*inv[t]%MOD*inv[t+1]%MOD*pw[len2-t-1]%MOD*dp[i-1][lst])%MOD;
						mul=mul*(len1-t)%MOD*(len2-t-1)%MOD;
					}
				}
			}
		}
	}
	cout<<(dp[q][0]+dp[q][1])%MOD;
	return 0;
}
```
