省流：一个极其简单的 dp 的做法。

[题目](https://www.luogu.com.cn/problem/P4063)

#### Description

九条可怜手上有一个长度为 $n$ 的整数数列 $r_i$，她现在想要构造一个长度为 $n$ 的，满足如下条件的整数数列 $A$ ：

- $1 \le A_i \le r_i$

- 对于任意 $3 \le i \le n$ ，令 $R$ 为 $A_1$ 至 $A_{i-2}$ 中大于等于 $A_{i-1}$ 的最小值，$L$ 为 $A_1$ 至 $A_{i-2}$ 中小于等于 $A_{i-1}$ 的最大值。$A_i$ 必须满足 $L \le A_i \le R$ 。如果不存在大于等于 $A_{i-1}$ 的，那么 $R=+\infty$ ；如果不存在小于等于 $A_{i-1} $ 的，那么 $L = -\infty$ 。

现在可怜想要知道共有多少不同的数列满足这个条件。两个数列 $A$ 和 $B$ 是不同的当且仅当至少存在一个位置 $i$ 满足 $A_i \neq B_i$ 。

 $n\le50$，$r_i\le150$ 

#### Solution

测试的时候写了一个很显然的 dp 。

从前往后填，前边的有效限制信息为：上一个是什么，下界，上界。

因此设 $dp[i][l][k][r]$ 表示填数范围 $l\sim r$ 且上一个填的是 $k$。

转移：

1. 填 $l$：$dp[i+1][l][l][l] \gets dp[i][l][k][r]$。

2. 填 $l+1\sim k-1$：$dp[i+1][l][k'][k] \gets dp[i][l][k][r]$。

3. 填 $k$：$dp[i+1][k][k][k] \gets dp[i][l][k][r]$。

4. 填 $k+1\sim r-1$：$dp[i+1][k][k'][r] \gets dp[i][l][k][r]$。

5. 填 $r$：$dp[i+1][r][r][r] \gets dp[i][l][k][r]$。

注意第 $1$ 条和第 $5$ 条转移分别要求 $l≠k$ 和 $r≠k$（否则就和第 $3$ 条重复了）。

```cpp
#include<bits/stdc++.h>
#define F(i,j,k) for(int i=j;i<=k;i++)
#define N 51
#define L 152
#define mod 998244353
using namespace std;
int dp[N][L][L][L],n,m[N],ans;
inline int mo(int x){return x<mod?x:x-mod;}
inline void add(int &x,int y){x=mo(x+y);}
inline void tran(int i,int l,int k,int r){
	if(l!=k)add(dp[i+1][l][l][l],dp[i][l][k][r]);
	F(j,l+1,k-1)add(dp[i+1][l][j][k],dp[i][l][k][r]);
	add(dp[i+1][k][k][k],dp[i][l][k][r]);
	F(j,k+1,r-1)add(dp[i+1][k][j][r],dp[i][l][k][r]);
	if(k!=r)add(dp[i+1][r][r][r],dp[i][l][k][r]);
}
int main(){
	cin>>n;
	F(i,1,n)cin>>m[i];
	F(i,1,m[1])dp[1][0][i][151]=1,tran(1,0,i,151);
	F(i,2,n-1)F(k,1,m[i])F(l,0,k)F(r,k,151)if(dp[i][l][k][r])tran(i,l,k,r);
	F(k,1,m[n])F(l,0,k)F(r,k,151)if(dp[n][l][k][r])add(ans,dp[n][l][k][r]);
	cout<<ans;
}
```

时间复杂度 $O(n\times r^4)$ 不过有剪枝跑不满。

（由于测试是 IOI 赛制，当时过了，就没再想）

然而后来打开题解发现正解时间复杂度 $O(n\times r^3)$。
