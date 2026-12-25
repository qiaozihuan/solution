感谢怪兽老师的指导，我真是唐完了。

## 分析

首先容易想到对行列建二分图，对同行同列的 $1$ 连边，则图与矩阵一一对应，矩阵合法当且仅当没有孤立点，且每个连通块的形态都是环或链。

注意到二分图上环所经过的左右部点数量一定相等，链所经过的左右部点数量至多相差 $1$，所以先考虑算出 $f_{k,i}(k=-1/0/1)$ 表示把 $i$ 个左部点、$i+k$ 个右部点连成一个连通块的方案数。这可以通过枚举左右部点的排列得出简单公式：

$$
\begin{aligned}
&f_{0,i}=(i-1)!\times i!\times\frac{1}{2}+i!\times i!\\
&f_{1,i}=i!\times (i+1)!\times \frac{1}{2}\\
&f_{-1,i}=i!\times (i-1)!\times \frac{1}{2}
\end{aligned}
$$

于是我们可以尝试简单递推。记 $ans_{i,j}$ 表示原问题在 $n=i,m=j$ 时的答案，则枚举第一行所在连通块的形态，可以得到多项式复杂度的做法：

$$ans_{i,j}=\sum\limits_{k,p} ans_{i-p,j-p-k}f_{k,p}C_{i-1,p-1}C_{j,p+k}$$

显然以上做法时间复杂度为 $O(n^3)$，需要优化。

考虑把递推拆成两个部分。注意到 $k=1$ 与 $k=-1$ 的连通块个数的差可以确定，而 $k=0$ 本身就具有 $i=j$ 的良好性质，于是记 $g_i$ 表示仅考虑 $k=0$ 的连通块时的 $ans_{i,i}$，$h_i$ 表示仅考虑 $k=1/-1$ 的连通块时的 $ans_{i,i+m-n}$，则答案即为 $\sum g_ih_{n-i}C_n^iC_m^i$，而 $g_i$ 和 $h_i$ 都可以 $O(n^2)$ 地求出：

- $g_i$ 直接采用 $ans_{i,j}$ 的递推即可，由于状态数除以了 $n$，时间复杂度 $O(n^2)$。

- $h_i$ 需要我换个角度考虑。注意到 $f_{1,i},f_{-1,i}$ 的 EGF 每一项系数都是相等的常数（$F_1(x)=\sum\limits_{i\geq 1}\frac{1}{2}x^i,F_{-1}(x)=\sum\limits_{i\geq 2}\frac{1}{2}x^i$），那么由插板法可知 $[x^p]F_1(x)^{k_1}F_2(x)^{k_2}=\frac{1}{2^{k_1+k_2}}C_{p-k_2-1}^{k_1+k_2-1}$，可以 $O(1)$ 计算。于是 $h_i=i!\times(i+m-n)!\times \sum\limits_{p} [x^i]F_1(x)^pF_{2}(x)^{p-m+n}\times\frac{1}{p!}\times\frac{1}{(p-m+n)!}$ 也可以在 $O(n^2)$ 的时间复杂度下算完（注意连通块无标号，所以式子最后要除两种连通块数量的阶乘）。

那么由此可见总时间复杂度变为 $O(n^2)$，可以通过本题。

## 代码

```cpp
/*
  author: honglan0301
  Sexy_goodier _ xiaoqing
 */
#include <iostream>
#include <cstring>
#include <algorithm>
#include <cstdio>
#include <cctype>
#include <queue>
#include <map>
#include <unordered_map>
#include <cstdlib>
#include <ctime>
#include <vector>
#include <cmath>
#include <random>
#include <set>
#include <bitset>
#include <assert.h>
using namespace std;
#define int long long
#define ll long long
#define ull unsigned long long
#define mod 1000000007

int ksm(int x,int k) {int na=1; for(int i=1;i<=k;i<<=1) {if(i&k) na=na*x%mod; x=x*x%mod;} return na;}

int n,m,f[3005],jc[3005],ny[3005],inv[3005],cfv[3005];

void init()
{
	jc[0]=1; for(int i=1;i<=3000;i++) jc[i]=jc[i-1]*i%mod;
	ny[3000]=ksm(jc[3000],mod-2); for(int i=2999;i>=0;i--) ny[i]=ny[i+1]*(i+1)%mod;
	for(int i=1;i<=3000;i++) inv[i]=jc[i-1]*ny[i]%mod;
	cfv[0]=1; for(int i=1;i<=3000;i++) cfv[i]=cfv[i-1]*inv[2]%mod;
}
int C(int x,int y) {if(x==y) return 1; return jc[x]*ny[y]%mod*ny[x-y]%mod;}
int Calc(int x,int y) {return C(x+y-1,y-1);}

int dp1[3005],fg[3005];

signed main()
{
	cin>>n>>m; init(); if(n>m) swap(n,m);
	f[1]=1; 
	for(int i=2;i<=n;i++) f[i]=(i+inv[2])%mod;
	for(int i=0;i<=n;i++)
	{
		int cg=m-n+i,ch=i;
		for(int j=cg+2*ch;j<=n;j++)
		{
			fg[j]=(fg[j]+cfv[cg+ch]*Calc(j-cg-2*ch,cg+ch)%mod*C(cg+ch,cg)%mod*ny[cg+ch]%mod)%mod;
		}
	}
	for(int i=0;i<=n;i++) fg[i]=fg[i]*jc[i]%mod*jc[i+m-n]%mod;
	dp1[0]=1;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=i;j++)
		{
			dp1[i]=(dp1[i]+dp1[i-j]*f[j])%mod;
		}
		dp1[i]=dp1[i]*inv[i]%mod;
	}
	for(int i=0;i<=n;i++) dp1[i]=dp1[i]*jc[i]%mod*jc[i]%mod;
	int ans=0;
	for(int i=0;i<=n;i++)
	{
		ans=(ans+dp1[i]*fg[n-i]%mod*C(n,i)%mod*C(m,i)%mod)%mod;
	}
	cout<<ans<<endl;
}
```
