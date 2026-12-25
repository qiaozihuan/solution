发现题解区全是容斥，提供一个不需要容斥的做法。建议理解完容斥做法题解的建图后再观看本题解。

首先，将一个点拆成两点仍是必要的。此时我们若考虑仅通过一次快速幂解决问题，就需在每个点上增设 $2^k$ 种状态。我们令原材料的种类数为 $k$。此时大部分题解认为，跑矩阵快速幂的复杂度为 $O(2^{3k+3}n^3\log T)$ 的。这种做法是将 $2^k$ 种状态都建成点，显然是不优秀的。我们不妨将矩阵里的每个元素从数更改为一个大小 $16$ 的数组，思考状态转移，我们发现原本矩阵中两数乘法的操作变成了两个数组的或运算卷积，而加法操作则为两个数组中元素一一对应相加。由于或运算卷积对于加法有分配率，所以我们重定义的矩阵乘法也是有结合律的。此时我们的复杂度降为 $O(2^{2k+3}n^3\log T)$，但仍不够优秀，但或运算卷积是可以使用 FWT 的，预处理出矩阵中所有元素进行 FWT 后的结果，单次卷积的复杂度变为 $O(2^k)$，总时间复杂度为 $O(2^{k+3}n^3\log T+2^kkn^2)$，与容斥做法效率相当。

代码实现如下：
``` cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=5557;
int n,m,T,g[51][51][16],dp[51][16],tmpdp[51][16],tmpg[51][51][16];
inline void FWT(int *a){
	for(int p=0;p<16;p++)
		for(int msk=0;msk<16;msk++)
			if(msk>>p&1){
				a[msk]+=a[msk^(1<<p)];
				if(a[msk]>=mod) a[msk]-=mod;
			}
}
inline void IFWT(int *a){
	for(int p=0;p<16;p++)
		for(int msk=0;msk<16;msk++)
			if(msk>>p&1){
				a[msk]-=a[msk^(1<<p)];
				if(a[msk]<0) a[msk]+=mod;
			}
}
inline void qpow(int ind){
	while(ind){
		if(ind&1){
			memset(tmpdp,0,sizeof(tmpdp));
			for(int i=0;i<=50;i++)
				for(int j=0;j<=50;j++)
					for(int p=0;p<16;p++)
						tmpdp[j][p]=(tmpdp[j][p]+dp[i][p]*g[i][j][p])%mod;
			memcpy(dp,tmpdp,sizeof(dp));
		}
		ind>>=1;
		memset(tmpg,0,sizeof(tmpg));
		for(int i=0;i<=50;i++)
			for(int j=0;j<=50;j++)
				for(int k=0;k<=50;k++)
					for(int p=0;p<16;p++)
						tmpg[i][j][p]=(tmpg[i][j][p]+g[i][k][p]*g[k][j][p])%mod;
		memcpy(g,tmpg,sizeof(g));
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;dp[1][0]=1;FWT(dp[1]);
	for(int i=1;i<=n;i++) g[i+n][i][0]=1;
	g[0][0][0]=g[1][0][0]=1;
	for(int i=1;i<=m;i++){
		int u,v,msk=0;
		string s;
		cin>>u>>v>>s;
		if(s.find('B')!=string::npos) msk|=1;
		if(s.find('P')!=string::npos) msk|=2;
		if(s.find('J')!=string::npos) msk|=4;
		if(s.find('M')!=string::npos) msk|=8;
		g[u][v][0]=1;g[u][v+n][msk]=1;
	}
	cin>>T;
	for(int i=0;i<=2*n;i++)
		for(int j=0;j<=2*n;j++) FWT(g[i][j]);
	qpow(T);IFWT(dp[0]);IFWT(dp[1]);
	cout<<(dp[0][15]+dp[1][15])%mod;
	return 0;
}
```
