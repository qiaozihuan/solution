## 理解题意

题意等价于：随意确定一个断边序列，求第一次树中所有节点度不超过 $2$ 的期望。

## 状态设计与转移方程

如果直接求解，设 $f_i$ 表示断掉 $i$ 条边且第一次满足条件的方案数。

答案公式为：
$$
\frac{\sum\limits_{i=1}^{n-1} f_i \times i}{(n-1)!}
$$

但是该状态并不好直接转移与维护，因此考虑**间接求解**。设 $g_i$ 表示断掉 $i$ 条边且满足上述条件的方案数，则有：
$$
f_i = g_i - \sum\limits_{j=1}^{i-1} f_j
$$

接下来思考如何求 $g$。这很像一个树形背包问题。定义 $dp_{i, j, k}$ 表示节点 $i$ 的子树已经断了 $j$ 条边，此时节点 $i$ 的度数为 $k$（$0 \le k \le 2$）。

转移时，令 $u$ 为当前节点 $i$ 的儿子，设 $sum = dp_{u, x, 0} + dp_{u, x, 1} + dp_{u, x, 2}$：
- 若不断边：$dp_{i, x+y+1, k} = dp_{i, y, k} \times sum$。
- 若断边：$dp_{i, x+y, k} = dp_{i, y, k-1} \times (sum - dp_{u, x, 2})$。由于度为 $2$ 的节点不能再被连边，故需减去该项。

最后，$g_i = \sum\limits_{k=0}^{2} dp_{1, i, k}$。

## 复杂度分析

- 时间复杂度：$O(n^2)$，参考树形背包的证明。
- 空间复杂度：$O(n^2)$。

## 代码实现

注意：本题 $dp$ 数组开不了 64 位长整型，须注意取模。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define LL long long
const int Kimi = 985661441, N = 5e3+67  ;
vector<int> tr[N] ;	int n ;
int dp[N][N][3] , now[N][3];
int fct[N], ifct[N];
int F[N];
int G[N];
int sz[N] ;
void dfs1(int idx,int fa)
{
	sz[idx]  = 1 ;
	dp[idx][0][0] = 1 ; 
	for(int i : tr[idx])
	{
		if(i == fa) continue ;
		dfs1(i, idx) ;
		for(int j=0;j<=n;++j)
		{
			now[j][0] = dp[idx][j][0] %Kimi;
			now[j][1] = dp[idx][j][1]%Kimi ;
			now[j][2] = dp[idx][j][2] %Kimi;
			dp[idx][j][0]  =dp[idx][j][1] =dp[idx][j][2] =0;
		}
		for(int j=0;j<=sz[idx] ; ++j)
		{
			for(int k=0;k<=sz[i] ; ++k)
			{
				LL t =( 0ll+1ll*dp[i][k][0] + dp[i][k][1] + dp[i][k][2]) %Kimi;
				dp[idx][j+k+1][0] += 1ll*t * now[j][0]%Kimi ;
				dp[idx][j+k+1][1] +=1ll* t * now[j][1] % Kimi ;
				dp[idx][j+k+1][2] += 1ll*t * now[j][2] % Kimi ;
				dp[idx][j+k][1] +=1ll* ((1ll* t - dp[i][k][2]%Kimi + Kimi) % Kimi)*1ll * now[j][0] %Kimi;
				dp[idx][j+k][2] += ((1ll*t - dp[i][k][2]%Kimi + Kimi) % Kimi) * 1ll*now[j][1]%Kimi ;
				dp[idx][j+k+1] [0] %= Kimi ;
				dp[idx][j+k+1] [1] %= Kimi ;
				dp[idx][j+k+1][2] %= Kimi ;
				dp[idx][j+k] [1] %= Kimi ;
				dp[idx][j+k][2] %= Kimi ; 
			}
		}
		sz[idx]+=sz[i];
	}
}
int qp(int a, int b)
{
	int mul = 1;
	while(b)
	{
		if(b & 1)
			mul = mul * 1ll * a % Kimi ;
		a = a * 1ll * a % Kimi; 
		b >>=1 ;
	}
	return mul ;
}
int main()
{

	cin>>n ;
	for(int i=1;i<n;++i)
	{
		int f ;
		cin>>f;
		tr[f].push_back(i+1) ;
	}
	dfs1(1, 0) ;
	for(int i=0;i<=n;++i)
		F[i] = (1ll*dp[1][i][0] + dp[1][i][1] + dp[1][i][2])%Kimi ; 
 	G[0] =F[0] ;
 	if(F[0] > 0)
 	{
 		cout <<  0;
 		return 0;
	 }
 	fct[0] = ifct[0] = 1;
 	for(int i=1;i<=n;++i)
 	{
 		fct[i]= fct[i-1] * 1ll * i % Kimi;
		ifct[i] = qp(fct[i], Kimi -2);  
 	}
	LL ans =0, sum = 0;
	for(int i=1;i<n;++i)
	{
		G[i] = F[i ]%Kimi* 1ll * fct[i] % Kimi * fct[n -i - 1] % Kimi ;
		for(int j=i-1;j>=1;--j)
		{
			G[i] = (Kimi + G[i]%Kimi - G[j]%Kimi) % Kimi ;	
		} 
		ans +=1ll* i * G[i] % Kimi ;
		ans %= Kimi ;
	}
	cout << 1ll* ans * qp(fct[n-1], Kimi -2) % Kimi ;
}
