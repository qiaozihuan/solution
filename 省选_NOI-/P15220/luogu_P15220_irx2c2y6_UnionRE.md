需要考虑矩阵优化状压 DP。

首先写出状压 DP：

设 $S$ 表示从当前列放置**横着**的 $1\times 2$（即 $2\times 1$ ）位置集合。也就是 $(i,j)$ 和 $(i+1,j)$ 这两个点。

显然有：

$$dp(i-1,S)\xrightarrow{\times f(S\to T)}dp(i,T)$$

~~这谁不知道~~。

但是问题是如何求出 $f(S\to T)$。

首先考虑一个限制：$S\cap T=\varnothing$。如果上一列放了这一列就会被占，放不了。

当前已覆盖的状态就是：$S\cup T$。

考虑另一个数组 $g(U)$（这里用 $U$ 来区分 $S,T$）表示**这一列**覆盖的状态为 $U$ 时，放满的方案数。

那么 $f(S\to T)=g(S\cup T)$。

现在又转化为了求 $g$！

我们**把竖着看成横着**（更好理解），大概就是这样一个问题：

![](https://cdn.luogu.com.cn/upload/image_hosting/xpp3n5wc.png)

对于一个状态 $S$：

记 $h(i)$ 表示到了第 $i$ 个格子的方案数。

那么有：
- 如果 $i\in\{0,1\}$，则 $h(i)=1$。
- 如果 $i\in S$（即 $S[i]=1$），则 $h(i)=h(i-1)$。
- 如果 $i-1\in S \land i\notin S$（即 $S[i-1]=1$），则 $h(i)=h(i-1)$。因为这一格只能放 $1\times 1$。
- 如果 $i-1\notin S\land i\notin S$，则 $h(i)=h(i-1)+h(i-2)$。

转移矩阵 $T$ 就是这样的。

初始向量 $A=[1,0,\cdots,0]$。

不过 $\left(A\times T^M\right)[0]=\left(T^M\right)[0][0]$。所以不用特殊考虑初始矩阵。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=8,M=(1<<N)+1;
const int mod=1e9;
#define int unsigned long long
struct matrix{
	int n,m,a[M][M];
	bool ie=0;//单位元
	matrix(){ie=0;memset(a,0,sizeof(a));}
	matrix(bool x){ie=x;}
	void print(){
		for(int i=1;i<=n;i++){
			cout<<'|';
			for(int j=1;j<=m;j++){
				cout<<a[i][j]<<' ';
			}
			cout<<'|'<<endl;
		}
	}
	friend matrix multiply(matrix a,matrix b){
		matrix c;
		c.n=a.n;
		c.m=b.m;
		// a.print();
		// cout<<"==multi=="<<endl;
		// b.print();
		for(int i=1;i<=a.n;i++){
			for(int j=1;j<=a.m;j++){//a.m=b.n
				for(int k=1;k<=b.m;k++){
					c.a[i][k]+=a.a[i][j]*b.a[j][k];
					c.a[i][k]%=mod;
				}
			}
		}
		// cout<<"equal"<<endl;
		// c.print();
		// cout<<"------"<<endl;
		return c;
	}
	friend matrix operator*(matrix a,matrix b){
		if(!a.ie&&!b.ie)return multiply(a,b);
		else if(a.ie&&b.ie)return matrix(1);
		else if(a.ie&&!b.ie)return b;
		else return a;
	}
};
matrix qpow(matrix a,int b){
	// cout<<b<<endl;
	if(b==1)return a;
	if(b==0)return matrix(1);
	matrix h=qpow(a,b>>1);
	return h*h*(b%2?a:matrix(1));
}
int dp[N],n,f[1<<N][1<<N],g[1<<N];
inline int calc_g(int S){
	memset(dp,0,sizeof(dp));
	dp[0]=dp[1]=1;
	for(int i=2;i<=n;i++){
		int las=S&(1<<(i-2));
		int now=S&(1<<(i-1));
		if(now||(!now&&las))dp[i]=dp[i-1];
		else if(!now&&!las)dp[i]=dp[i-1]+dp[i-2];
	}
	return dp[n];
}
signed main(){
	// freopen("shield.in","r",stdin);
	// freopen("shield.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int m;
	cin>>n>>m;
	for(int S=0;S<(1<<n);S++)g[S]=calc_g(S);
	for(int S=0;S<(1<<n);S++){
		for(int T=0;T<(1<<n);T++){
			if(S&T)continue;
			f[S][T]=g[S|T];
			// cout<<f[S][T]<<endl;
		}
	}
	matrix ma;
	ma.n=1<<n,ma.m=1<<n;
	for(int i=1;i<=(1<<n);i++){
		for(int j=1;j<=(1<<n);j++){
			ma.a[i][j]=f[i-1][j-1];
		}
	}
	ma=qpow(ma,m);
	cout<<ma.a[1][1];
	return 0;
}
```
