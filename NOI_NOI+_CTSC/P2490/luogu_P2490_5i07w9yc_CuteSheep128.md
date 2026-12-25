前文的 k-nim 分析略。这里只讲如何得将 $n$ 开到 $10^{18}$。

快进到 DP 部分，给出 $k^2\log n$ 的做法，也就是说 $n$ 可以来到 $10^{18}$。

为了表述方便，$k\gets \frac{k}2$。

求出后手必胜方案数，与 $\binom{n}{2k}$ 做差，这里的 $\binom n{2k}$ 可以做到 $O(k)$。

描述 DP 的问题，我们要寻找 $2k+1$ 的数列 $a$，使得 $a_{2k}$ 的二进制表示中每一位的 $1$ 个数在 $\pmod {(d+1)}$ 意义下为 $0$，数列总和为 $n-2k$。

下面认为 $n\gets n-2k$。

考虑记状态 $dp_{i,j}$，表示填完了前 $i$ 位，总和为 $j2^i+(n \mod 2^i)$ 的方案数。

显然 $i$ 的值域为 $O(\log_2n)$，$j$ 的值域为 $O(k)$。

然后考虑转移，共填了 $k$ 个 $1$，枚举 $j$ 个 $1$ 在 $a_{2k}$。有转移：

$[(l+k)\mod 2 = \lfloor\frac{n}{2^i}\rfloor \mod 2]\sum_{(d+1)\mid j}\binom kj\binom{k+1}{k-j}dp_{i,l}\to dp_{i+1,\lfloor \frac{l+k}{2} \rfloor}$

将和式提出，预处理出来，就可以得到 $O(k^2\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=1e9+7;
long long fpow(long long a,long long b){
	long long ans=1;
	while(b){
		if(b&1)ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
int n,k,m;
long long C[2005][2005],dp[2][4005];
long long g[2005];
void add(long long& x,long long y){x=(x+y)%mod;}
int main(){
	// freopen("chess.in","r",stdin);
	// freopen("chess.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>k>>m;
	n-=k;m++;
	k/=2;
	C[0][0]=1;
	for(int i=1;i<=k+1;i++){
		C[i][0]=1;
		for(int j=1;j<=i;j++)C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
	}
	for(int i=0;i<=2*k+1;i++){
		for(int j=0;j<=k;j+=m){
			g[i]=(g[i]+1ll*C[k][j]*C[k+1][i-j]%mod)%mod;
		}
//		cout<<g[i]<<" ";
	}
//	cout<<'\n';
	bool T=0;
	dp[0][0]=1;
	for(int i=0;i<=18;i++){
		memset(dp[T^1],0,sizeof(dp[T^1]));
		bool bi=((n>>i)&1);
		for(int j=0;j<=4*k;j++){
			if(dp[T][j]==0)continue;
			for(int l=0;l<=2*k+1;l++){
				if(((j+l)&1)!=bi)continue;
				add(dp[T^1][(j+l)>>1],1ll*dp[T][j]*g[l]%mod);
			}
		}
		T^=1;
	}
	long long ans=1,res=1;
	for(int i=n+2*k;i>n;i--)ans=ans*i%mod;	
	for(int i=1;i<=k*2;i++)res=(res*i)%mod;	
	ans=ans*fpow(res,mod-2)%mod;
	ans=(ans-dp[T][0]+mod)%mod;
	cout<<ans<<'\n';
	return 0;
}

```
