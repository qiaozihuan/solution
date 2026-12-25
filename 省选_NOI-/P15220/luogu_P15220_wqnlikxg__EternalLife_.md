模拟赛 T1。

先考虑 $N,M\le 8$ 咋做。

数据范围这么小，考虑状压。容易联想到[蒙德里安的梦想](https://www.luogu.com.cn/problem/P10975)，于是相同的，定义 $dp_{i,S}$，表示转移到第 $i$ 列，且这一列的状态为 $S$ 的方案数。状态 $S$ 表示这一列上有哪些位置摆放**长为 $2$，宽为 $1$** 的矩形。

接着考虑什么时候合法。根据做蒙德里安的梦想的经验，如果这一列的某一行选择摆放长为 $2$，宽为 $1$ 的矩形，则上一列的同一行必然没有放，即 $S\cap T=$ 滚木，$T$ 即上一行的状态。但是，所有连续着空着的小方格必须是偶数个这一约束显然在此题不适用，因为我们可以搭配放置 $1\times 1$ 和 $2\times1$ 的矩形。

发现放完 $1\times2$ 的矩形后，会剩下长短不一的长为 $1$ 的矩形，此时我们要计算放置 $1\times 1$ 和 $2\times1$ 的矩形的方案数，那么就转化为了一个经典问题：
> 有一个 $1\times n$ 的长方形方格，有 $1\times1$ 和 $2\times1$ 的骨牌去铺满方格，请问有多少种铺法。

斐波那契数列呼之即出。

则我们得到了转移方程
$$
dp_{i,S}=\sum_T\text{sum}_{S\cup T}\times dp_{i-1,T}
$$
$\text{sum}_{S}$ 即状态为 $S$ 时放置 $1\times 1$ 和 $2\times1$ 的矩形的方案数。

时间复杂度 $O(4^N+M3^N)$。

回到此题，发现 $M$ 竟然达到了惊人的 $10^{18}$！能过我吃。

考虑优化。发现并不能用什么高级数据结构来优化转移，不过我们还能矩阵加速！

考虑构建一个 $2^N\times2^M$ 的矩阵 $\text{Matrix}$，第 $T$ 行 $S$ 列即为 $\text{sum}_{S\cup T}$，矩阵快速幂即可，答案即为 $\text{Matrix}^M[0][0]$。
:::success[Code]
```
#include<bits/stdc++.h>
#define endl '\n'
using namespace std;
const int H=8;
const int p=1e9;
int n;
long long m;
int fib[(1<<H)+10];
int check(int x){
	int sum=1,cnt=0;
	for(int i=0;i<n;i++){
		if(x>>i&1){
			sum=1LL*sum*fib[cnt]%p;
			cnt=0;
		}
		else cnt++;
	}
	return 1LL*sum*fib[cnt]%p;
}
int sum[(1<<H)+10];
vector<int> vt[(1<<H)+10];
struct jz{
	int m[(1<<H)+1][(1<<H)+1];
	jz(){memset(m,0,sizeof(m));}
	jz operator*(jz b){
		jz c;
		for(int i=0;i<(1<<n);i++){
			for(int k=0;k<(1<<n);k++){
				long long aik=m[i][k];
				if(!aik) continue;
				for(int j=0;j<(1<<n);j++){
					long long bkj=b.m[k][j];
					if(!bkj) continue;
					c.m[i][j]=(c.m[i][j]+1LL*aik*bkj)%p;
				}
			}
		}
		return c;
	}
}ans;
int qpow(jz x,long long k){
	jz base;
	for(int i=0;i<(1<<n);i++) base.m[i][i]=1;
	while(k){
		if(k&1) base=base*x;
		x=x*x;
		k>>=1;
	}
	return base.m[0][0];
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m;
	fib[0]=fib[1]=1;
	for(int i=2;i<=n;i++) fib[i]=fib[i-1]+fib[i-2];
	for(int i=0;i<(1<<n);i++) sum[i]=check(i);
	for(int s=0;s<(1<<n);s++){
		for(int t=0;t<(1<<n);t++){
			if((s&t)==0) ans.m[t][s]=sum[s|t];
		}
	}
	cout<<qpow(ans,m);
	return 0;
}
```
:::
