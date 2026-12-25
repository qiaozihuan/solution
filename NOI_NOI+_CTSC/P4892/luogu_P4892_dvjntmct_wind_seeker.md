是没有发现性质的 dp。

考虑 $dp_{i,j,k}$，$i$ 表示最后的点，$j$ 表示点的集合，$k$ 表示 $w,sum$ 的状态，计算 $k$ 是 $w,sum$ 在模 $2$ 意义下组合成的二进制转十进制。

然后直接按照题意转移即可。

然后我们来证明一下楼上题解没给证明的性质：

- 不难发现，其实计算 $w$ 就是将排列的每一位和前缀和相乘，则每两位都相乘了 $1$ 次，所以只要路径集合确定，无论集合的数是怎么排列的，最后答案都是一样的。

```cpp
/*********************************************************************
    作者: wind_seeker
    日期: 2023-10-05 09:26 
*********************************************************************/
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=20,mod=19260817;

int n,m,ans;
int e[N][N],dp[N][1<<N][4],op;

inline int read(){
	int res=0,f=1;char c=getchar();
	for(;!isdigit(c);c=getchar()) if(c=='-') f=-1;
	for(;isdigit(c);c=getchar()) res=(res<<3)+(res<<1)+(c^48);
	return res*f;
}
//  w sum
//0:0 0
//1:0 1
//2:1 0
//3:1 1

signed main(){
	n=read(),m=read();
	for(int i=1,u,v;i<=m;i++){
		u=read(),v=read();
		e[u][v]++,e[v][u]++;
	}
	op=read();
	int S=(1<<n);
	dp[1][1][1]=1;
	for(int i=1;i<S;i++){
		for(int j=1;j<=n;j++){
			if(!((i>>(j-1))&1)) continue;
			for(int k=1;k<=n;k++){
				if((i>>(k-1))&1||e[j][k]==0) continue;
				int w,sum,now;
				w=0,sum=k%2,now=w*2+sum;
				dp[k][i+(1<<(k-1))][now]=(dp[k][i+(1<<(k-1))][now]+dp[j][i][0]*e[j][k])%mod;
				w=k%2,sum=(k+1)%2,now=w*2+sum;
				dp[k][i+(1<<(k-1))][now]=(dp[k][i+(1<<(k-1))][now]+dp[j][i][1]*e[j][k])%mod;
				w=1,sum=k%2,now=w*2+sum;
				dp[k][i+(1<<(k-1))][now]=(dp[k][i+(1<<(k-1))][now]+dp[j][i][2]*e[j][k])%mod;
				w=(k+1)%2,sum=(k+1)%2,now=w*2+sum;
				dp[k][i+(1<<(k-1))][now]=(dp[k][i+(1<<(k-1))][now]+dp[j][i][3]*e[j][k])%mod;
			}
		}
		if(op==0) ans=(ans+dp[n][i][0]+dp[n][i][1])%mod;
		if(op==1) ans=(ans+dp[n][i][2]+dp[n][i][3])%mod;
	}
	/*for(int i=1;i<S;i++)
		for(int j=1;j<=n;j++)
			for(int k=0;k<=3;k++)
				if(dp[j][i][k]) printf("dp[%lld][%lld][%lld]:%lld\n",j,i,k,dp[j][i][k]);*/
	printf("%lld\n",ans);
	return 0;
}
/*
3 3
1 2
2 3
1 3
1
*/
/*
4 4
1 2
1 2
2 3
2 4
0
*/

```
