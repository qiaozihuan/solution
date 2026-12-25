> 你有 $n(\sum n\le 1500)$ 张强化牌和 $n$ 张攻击牌，数值分别为 $a_i(a_i>1),b_i(b_i\ge 1)$。随机抽 $m$ 张牌，再用最优策略打出 $k$ 张牌，问造成的伤害之和（原题等价求伤害之和）。
>
> 其中，强化牌可以是手中所有攻击牌攻击力 $b_i\gets b_i\times a_i$，攻击牌造成 $b_i$ 伤害。
### hint 1
> 如果现在有 $i$ 张强化牌和 $k-i$ 张攻击牌，如何造成最大的伤害。

显然，先把强化牌都打出去一定是赚的，因为先打攻击牌不能获得强化牌的加成，伤害一定更低。
### hint 2
> 如果现在 $m$ 张牌已经抽出来了，如何选牌造成最大的伤害。

假设选择的强化牌有 $c_1,c_2,\cdots,c_i$，攻击牌有 $d_1,d_2,\cdots,d_{m-i}$。

首先从大到小排序是显然的，不妨考虑选择了 $x$ 张强化牌，伤害为：
$$S_1=\prod_{i=1}^x c_i\times \sum_{i=1}^{k-x}d_i$$
如果现在多选一张强化牌呢？
$$S_2=\prod_{i=1}^{x+1} c_i\times \sum_{i=1}^{k-x-1}d_i$$
如何比较这两个数呢？考虑做差：
$$\begin{aligned}
S_1-S_2
&=\prod_{i=1}^x c_i\times \sum_{i=1}^{k-x}d_i-\prod_{i=1}^{x+1} c_i\times \sum_{i=1}^{k-x-1}d_i\\
&=\prod_{i=1}^x c_i \sum_{i=1}^{k-x-1}d_i\left(d_{k-x}-(c_{x+1}-1)\sum_{i=1}^{k-x-1}d_i\right)\end{aligned}$$
由于经过了从大到小的排序，$(c_{x+1}-1)\sum\limits_{i=1}^{k-x-1}d_i\ge d_{k-x}$，所以 $S_1-S_2<0$ 也就是 $S_1<S_2$。

所以，在保证至少有 $1$ 张攻击牌时，选的强化牌越多，伤害越大。
### Solution
定义辅助数组 $f_{i,j,0}$ 表示：
- 前 $i$ 张强化牌中，选择 $j$ 张强化牌，且第 $i$ 张强制选择。$f_{i,j,0}$ 就是如上所有方案中强化牌上的数字积之和。

同理，辅助数组 $g_{i,j,0}$ 表示：
- 前 $i$ 张攻击牌中，选择 $j$ 张攻击牌，且第 $i$ 张强制选择。$g_{i,j,0}$ 就是如上所有方案中攻击牌上的数字和之和。

考虑转移，不妨枚举上一张牌的位置，则：

$$f_{i,j,0}=a_i\sum_{l=1}^{i-1} f_{l,j-1,0}$$

对于 $g$，我们需要计算方案数，也就是 $\dbinom {i-1}{j-1}$，所以：

$$g_{i,j,0}=\binom{i-1}{j-1}b_i+\sum_{l=1}^{i-1} g_{l,j-1,0}$$

时间复杂度是 $O(n^3)$ 的，需要优化。其实不难发现只需要使用一个前缀和优化即可。预处理代码如下：
```cpp
f[0][0][0]=f[0][0][1]=1;
for(int i=1;i<=n;i++)
{
  f[i][0][1]=1;
  for(int j=1;j<=n;j++)
    f[i][j][0]=a[i]*f[i-1][j-1][1]%mod,
    f[i][j][1]=(f[i][j][0]+f[i-1][j][1])%mod,
    g[i][j][0]=(C[i-1][j-1]*b[i]+g[i-1][j-1][1])%mod,
    g[i][j][1]=(g[i][j][0]+g[i-1][j][1])%mod;
}
```

由于强化牌的数量不知道，考虑分类讨论。设强化牌的数量为 $x$。
#### 强化牌的数量 $x< k-1$
此时选择所有的强化牌和前几张攻击牌。

枚举 $i$ 表示只选了前 $i$ 张强化牌，且第 $i$ 张选了；$j$ 表示选了前 $j$ 张攻击牌，且第 $j$ 张选了。

不难发现，强化牌的贡献为 $f_{n,i,1}$，攻击牌的贡献为 $g_{j,k-i,0}$。

剩下的 $m-k$ 张中，只能选择第 $j$ 张后面的攻击牌，方案数为 $\dbinom{n-j}{m-k}$。

所以 $i,j$ 的贡献为 $\binom{n-j}{m-k}f_{n,i,1}g_{j,k-i,0}$。

```cpp
for(int i=0;i<k-1;i++)
  for(int j=1;j<=n;j++)
    ans=(ans+f[n][i][1]*g[j][k-i][0]%mod*C[n-j][m-k]%mod)%mod;
```
#### 强化牌的数量 $x\ge k-1$
此时选择前 $k-1$ 张强化牌，以及一张攻击牌。

枚举 $i$ 表示最后一张攻击牌为 $i$；$j$ 表示选了第 $j$ 张攻击牌。

强化牌的贡献为 $f_{i,k-1,0}$，攻击牌的贡献为 $b_j$。

剩下的 $m-k$ 张中，可以选择 $i$ 后的强化牌、$j$ 后的攻击牌，方案数 $\dbinom{2n-i-j}{m-k}$。

所以 $i,j$ 的贡献为 $\binom{2n-i-j}{m-k}f_{i,k-1,0}b_j$。

```cpp
for(int i=k-1;i<=n;i++)
  for(int j=1;j<=n;j++)
    ans=(ans+f[i][k-1][0]*b[j]%mod*C[2*n-i-j][m-k]%mod)%mod;
```
### Code
答案就是上面两个加起来，时间复杂度 $O(Tn^2)$。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353,N=3e3+5;
int C[N][N],f[N][N][2],g[N][N][2],a[N],b[N];
void init(int n=3000)
{
	C[0][0]=1;
	for(int i=1;i<=n;i++)
	{
		C[i][0]=1;
		for(int j=1;j<=i;j++)
			C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
	}
}
void work()
{
	int n,m,k,ans=0;
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) cin>>b[i];
	auto cmp=[](int a,int b){return a>b;};
	sort(a+1,a+n+1,cmp);sort(b+1,b+n+1,cmp);
	f[0][0][0]=f[0][0][1]=1;
	for(int i=1;i<=n;i++)
	{
		f[i][0][1]=1;
		for(int j=1;j<=n;j++)
			f[i][j][0]=a[i]*f[i-1][j-1][1]%mod,
			f[i][j][1]=(f[i][j][0]+f[i-1][j][1])%mod,
			g[i][j][0]=(C[i-1][j-1]*b[i]+g[i-1][j-1][1])%mod,
			g[i][j][1]=(g[i][j][0]+g[i-1][j][1])%mod;
	}
	for(int i=0;i<k-1;i++) for(int j=1;j<=n;j++) ans=(ans+f[n][i][1]*g[j][k-i][0]%mod*C[n-j][m-k]%mod)%mod;
	for(int i=k-1;i<=n;i++) for(int j=1;j<=n;j++) ans=(ans+f[i][k-1][0]*b[j]%mod*C[2*n-i-j][m-k]%mod)%mod;
	cout<<ans<<'\n';
}
signed main()
{
	int T;
	cin>>T;
	init();
	while(T--) work();
	return 0;
}
```
