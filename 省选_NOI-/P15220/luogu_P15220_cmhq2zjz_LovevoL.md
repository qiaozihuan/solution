NOIP 模拟赛 T1 放这个合适吗。

# Solution

棋盘覆盖问题，考虑状压。

$dp_{i,s}$ 表示第 $i$ 列，状态为 $s$ 的集合放的是横向的 $1\times2$ 矩形的方案数，即会影响到下一列。

转移时，枚举上一行的状态 $s'$，并且要求 $s'\& s =0$，这是因为一个位置不能重复放。

令 $S=s'|s$，那么根据状态的定义，$S$ 为 $0$ 的位置只能放纵向的 $1\times 2$ 或者 $1\times 1$。

预处理出对于每个 $S$ 的覆盖方案数，也就是转移系数，这里令 $f_{s,i}$ 表示状态为 $S$，铺到第 $i$ 个格子的方案数，当 $i,i-1$ 位均不是 $1$ 时，$f_{s,i}=f_{s,i-1}+f_{s,i-2}$，否则 $f_{s,i}=f_{s,i-1}$，代码如下：

```cpp line-numbers
for(int s=0;s<(1<<n);s++){
	f[s][0]=1,f[s][1]=1;
	for(int i=2;i<=n;i++)if(s&(1<<(i-1))||s&(1<<(i-2)))f[s][i]=f[s][i-1]; else f[s][i]=(f[s][i-1]+f[s][i-2])%mod;
}
```

于是有一个暴力的 DP，是 $O(m2^{2n})$ 的，显然无法通过，注意到 $m$ 相当大，于是考虑矩阵加速。

容易发现对于矩阵中 $(i,j)$，它的系数是 $f_{i|j,n}$，这个由上面的定义即可得到。

于是直接矩阵快速幂即可。

时间复杂度 $O(2^{3n}\log m)$，由于实现较劣，所以有点卡常。

# Code

```cpp line-numbers
#include<bits/stdc++.h>
#define int long long 
#define YUANSHEN ios_base::sync_with_stdio(0);
#define QIDONG cin.tie(0);
#define inf 1e18
#define endl '\n'
#define mod 1000000000
#define frein freopen("shield.in","r",stdin);
#define freout freopen("shield.out","w",stdout);
using namespace std;
const int maxn=1e5+10;
const int N=9;

int ANS=0,n,m,f[1<<N][N];

struct Matrix{
	int M[1<<N][1<<N];
	void init(){for(int i=0;i<(1<<n);i++)for(int j=0;j<(1<<n);j++)M[i][j]=0;}
	void init_(){for(int i=0;i<(1<<n);i++)M[i][i]=1;}
	friend Matrix operator *(Matrix A,Matrix B){
		Matrix ans; ans.init();
		for(int i=0;i<(1<<n);i++)
			for(int k=0;k<(1<<n);k++)
				for(int j=0;j<(1<<n);j++)			
					ans.M[i][j]=(ans.M[i][j]+A.M[i][k]*B.M[j][k]>=mod)?((ans.M[i][j]+A.M[i][k]*B.M[j][k])%mod):(ans.M[i][j]+A.M[i][k]*B.M[j][k]);
		return ans;
	}
}A,ans;

Matrix qpow(Matrix A,int x){
	Matrix res; res.init(); res.init_();
	for(;x;x>>=1,A=A*A)if(x&1)res=res*A;
	return res;
}

signed main(){
	YUANSHEN QIDONG
	// frein freout
	cin>>n>>m;
	for(int s=0;s<(1<<n);s++){
		f[s][0]=1,f[s][1]=1;
		for(int i=2;i<=n;i++)if(s&(1<<(i-1))||s&(1<<(i-2)))f[s][i]=f[s][i-1]; else f[s][i]=(f[s][i-1]+f[s][i-2])%mod;
	}
	for(int i=0;i<(1<<n);i++)
		for(int j=0;j<(1<<n);j++)
			if(i&j)continue;
    	else A.M[i][j]=f[i|j][n];
	ans=qpow(A,m);
	cout<<ans.M[0][0];
	return 0;
}
```
