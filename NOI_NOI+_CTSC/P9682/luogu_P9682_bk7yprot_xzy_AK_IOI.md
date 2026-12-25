#### 思路分析

这种计数类问题，都要先知道一种情况的答案怎么算在去计数，那么我们考虑全是正负号的序列答案为多少。

应该可以推到一个结论：
- 一个拥有 $m$ 个正号的序列经过足够的时间后最终向左飞行的是从左往右的前 $m$ 个电子。

略微证一下：我们从左往右依次插入每个电子，设现在有 $k$ 个电子向右飞行，分两类情况：

- 若现在插入一个向左飞行的电子，那么这 $k$ 个电子都会被它后面的电子碰一下，并且最左边的电子会向左飞行，而插入的电子会向右飞行，也就是说**插入向左飞行的电子会让最后向左飞的电子多一**。

- 若现在插入一个向右飞行的电子，比较简单，$k \leftarrow k+1$ 即可。

通过上面的推导，我们只需知道前 $m$ 个电子中有多少个会变成 b 电子即可。尝试推广一下上面关于向左飞行的结论，我们知道前 $m$ 个电子最后都会往左飞，而插入一个向左飞行的电子会让前面向右飞的 $k$ 个电子都和它后面的电子碰一下。


那么对于前 $m$ 个电子中的一个，设它为第 $i$ 个，它与它后面的一个电子相撞的次数就等于前 $i$ 个电子中向右飞行的电子的电子数目。因为它向左飞行前那些电子都会比它先飞走。


那么我们就可以进行 dp 了。设 $dp_{i,j,k,p}$ 为前 $i$ 个电子，有 $j$ 个正电子，且第 $i$ 个电子为 $k$，第 $i-1$ 和第 $i$ 个电子相撞次数取模 $2$ 为 $p$，那么状态转移方程容易得到，可以看代码，而统计第 $i$ 个电子的答案还要满足正电子个数大于等于 $i$，预处理组合数容易做到 $\mathcal{O(n^2)}$。



#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=2e3+10;
const int M=21;
const int inf=1e18;
const int mod=998244353;
string s;
int n;
int ans=0;
int p[N];
int C[N][N];
int sumc[N][N];
bool color[N];
int sum0[N],sum1[N];
int dp[N][N][2][2];//0-,1+,几个+,现在有没有变
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>s;
	n=(int)s.size();
	s=" "+s;
	R(i,n,1){
		if (s[i]=='-') sum0[i]=sum0[i+1]+1;
		else sum0[i]=sum0[i+1];
		if (s[i]=='+') sum1[i]=sum1[i+1]+1;
		else sum1[i]=sum1[i+1];
	}
	C[0][0]=sumc[0][0]=1;
	F(i,1,n){
		C[i][0]=1;
		F(j,1,i) C[i][j]=C[i-1][j-1]+C[i-1][j],C[i][j]%=mod;
		R(j,i,0) sumc[i][j]=sumc[i][j+1]+C[i][j],sumc[i][j]%=mod;
	}
	if (s[1]!='+') dp[1][0][0][0]=1;
	if (s[1]!='-') dp[1][1][1][0]=1;
	F(i,1,n-1){
		F(j,0,i){
			F(k,0,1) F(p,0,1) dp[i][j][k][p]%=mod;
			if (s[i+1]!='+' && (i-j)%2==0) ans+=(dp[i][j][1][1])*sumc[n-i-1-sum0[i+2]-sum1[i+2]][max(0ll,i-j-sum1[i+2])]%mod;
			if (s[i+1]!='+' && (i-j)%2==1) ans+=(dp[i][j][1][0])*sumc[n-i-1-sum0[i+2]-sum1[i+2]][max(0ll,i-j-sum1[i+2])]%mod;
			if (s[i+1]!='-' && (i-j)%2==0) ans+=(dp[i][j][0][1])*sumc[n-i-1-sum0[i+2]-sum1[i+2]][max(0ll,i-j-sum1[i+2]-1)]%mod;
			if (s[i+1]!='-' && (i-j)%2==1) ans+=(dp[i][j][0][0])*sumc[n-i-1-sum0[i+2]-sum1[i+2]][max(0ll,i-j-sum1[i+2]-1)]%mod;
			if (s[i+1]!='-') ans+=(dp[i][j][1][1])*sumc[n-i-1-sum0[i+2]-sum1[i+2]][max(0ll,i-j-sum1[i+2]-1)]%mod;
			if (s[i+1]!='+') ans+=(dp[i][j][0][1])*sumc[n-i-1-sum0[i+2]-sum1[i+2]][max(0ll,i-j-sum1[i+2])]%mod;
			ans%=mod;
			if (s[i+1]!='-'){
				dp[i+1][j+1][1][0]+=dp[i][j][1][0]+dp[i][j][1][1];
				if ((i-j)%2==0) dp[i+1][j+1][1][0]+=dp[i][j][0][1]+dp[i][j][0][0];
				else dp[i+1][j+1][1][1]+=dp[i][j][0][1]+dp[i][j][0][0];
			}
			if (s[i+1]!='+'){
				dp[i+1][j][0][0]+=dp[i][j][0][0]+dp[i][j][0][1];
				if ((i-j)%2==0) dp[i+1][j][0][0]+=dp[i][j][1][1]+dp[i][j][1][0];
				else dp[i+1][j][0][1]+=dp[i][j][1][1]+dp[i][j][1][0];
			}
		}
	}
	ans+=dp[n][n][1][1];
	ans+=dp[n][n][0][1];
	ans%=mod;
//	int now=0;
//	F(i,1,n){
//		now+=(s[i]=='-');
//		p[i]=now;
//	}
//	F(i,1,n-1){
//		if (s[i]!=s[i+1]){
//			color[i]^=(p[i]%2);
//			color[i+1]^=(p[i]%2);
//		}
//	}
//	F(i,1,n-now){
//		ans+=color[i];
//	}
	cout<<ans;
	return 0;
}
```
