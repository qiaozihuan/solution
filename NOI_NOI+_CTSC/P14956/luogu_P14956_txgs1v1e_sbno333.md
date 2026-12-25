本题只有两档最有意义度部分分。

首先本题肯定容斥，但是容斥容哪里呢？

我们不可能直接在字符串上枚举字符串每个字符，没有前途。

所以我们对每种元素，尝试容斥。

具体的，容斥状态为不存在某种元素的在字符串中所有这种元素排名为某个数的元素，满足以这个元素为结尾，有一个长为 $k$ 的全相同子串。

考虑恰好有 $p$ 个元素不满足容斥条件，对答案的贡献应该为 $(-1)^p$ 乘上此条件下的方案数。

方案数怎么算？当 $p=0$ 的时候，就是多重集排列，容易计算。

当 $p\not=0$ 时，其实也是多重集排列，发现统计要知道这 $p$ 个的元素的种类才好统计。

然而我们发现其实更主要的就是每种元素在满足若干条件时，相当于几个元素。

啥意思？比如本来这种元素有 $a$ 个元素，满足一个条件，那就等价于 $a-k+1$，为啥呢？因为可以认为这 $k$ 个元素合体成 $1$ 个元素了，满足若干条件时就考虑一些元素合体。

但其实我们不需要枚举 $p$，只需要每种元素合体成的最终元素个数，这样好算。

对于每种元素我们考虑只考虑这种元素时当它合体为 $c$ 个元素的时候的所有方案的权值。

一个方案的权值为 $(-1)^p$，$p$ 为满足几个条件。

这个可以 dp，设 $dp_{i,j}$ 表示合体前为 $i$ 个元素，合体后为 $j$ 个元素的权值和。

设 $f_i$ 表示将 $i$ 个元素合成 $1$ 个元素的权值和。

由于远古写的代码转移看不懂了，这里写新的想法。

设 $g_i$ 表示当选了第 $i+1$ 个元素的时候，将 $i$ 个元素合成 $1$ 个元素的权值和。

$g_{k-1}=1$。

$g_i=-\sum_{j=1}^{k-1}g_{i-j}$。

数学归纳法可得对于任意非负整数 $p$，满足 $g_{pk-1}=1$，$g_{pk}=-1$，其他情况下都是 $0$，显然有 $f_i=-g_{i-1}$。

于是 $f$ 求出来了。

然后用 $f$ 求 DP。

```cpp
for(int i=1;i<=nn;i++){
	if(f[i]%k==0)f[i]=-1;
    if(f[i]%k==1)f[i]=1;
}
dp[0][0]=1;
for(int i=1;i<=nn;i++){
	for(int j=1;j<=i;j++){
		for(int c=1;c<=i;c++){
			dp[i][j]+=dp[i-c][j-1]*f[c];
			dp[i][j]%=mod;
		}
	}
}
```

此时复杂度为立方。

发现 $f$ 数组很好，可以前缀和优化。

```cpp
dp[0][0]=1;
for(int i=k;i<=nn;i++){
	dp[i][0]+=dp[i-k][0];
	dp[i][0]%=mod;
}
for(int j=1;j<=nn;j++){
	for(int i=1;i<=nn;i++){
		if(i>=k)
		dp[i][j]+=mod-dp[i-k][j-1];
		dp[i][j]+=dp[i-1][j-1];
		dp[i][j]%=mod;
	}
	for(int i=k;i<=nn;i++){
		dp[i][j]+=dp[i-k][j];
		dp[i][j]%=mod;
	}
}
for(int j=0;j<=nn;j++){
	for(int i=nn;i>=k;i--){
		dp[i][j]-=dp[i-k][j];
		dp[i][j]+=mod;
		dp[i][j]%=mod;
	}
}
```

现在正常人可能接下来会再次 DP，但我不正常，这里我自然的想到多项式。

对于每种元素，其可以为一个多项式 $a_i$ 次 $F(x)$。

对于 $x^p$ 项，其系数为合成 $p$ 部分的权值，不过不够，因为还需要计算多重集排列，观察多重集排列，最后把所有多项式乘起来得到的多项式 $G(x)$，对于 $x^c$ 项，表示是 $c$ 部分组成的，要除以 $c!$。

其它的就是组成 $x^c$ 项每一种方案，$x^p$ 要带一个 $p!$ 系数，这样多重集排列就能算了，时间复杂度 $O((\max a_i)^2+(\sum a_i)^2)$。

如果 NTT 可以优化到 $O((\max a_i)^2+\sum a_i\log^2 a_i)$，但没必要。 

```cpp
#include<bits/stdc++.h>//std
using namespace std;
#define int long long
#define mod 998244353ll
int n,k;
int a[5009];
struct st{
	int f[25000009];
	int n;
}F,g;
inline int ksm(int a,int b){
	int ans;
	ans=1;
	while(b){
		if(b&1){
			ans*=a;
			ans%=mod;
		}
		a*=a;
		a%=mod;
		b>>=1;
	}
	return ans;
}
inline void fft(){
	int n;
	n=F.n+g.n;
	for(int i=n;i>=0;i--){
		int p;
		p=0;
		for(int j=max(i-g.n,0ll);j<=i&&j<=F.n;j++){
			p+=F.f[j]*g.f[i-j]%mod;
			p%=mod;
		}
		F.f[i]=p;
	}
	F.n=n;
}
int jc[1000009];
int dp[5009][5009];
signed main(){
    std::ios::sync_with_stdio(0);
    cin.tie(0);
	cin>>n>>k;
	int nn;
	nn=0;
    int sm;
    sm=0;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		nn=max(nn,a[i]);
        sm+=a[i];
	}
	dp[0][0]=1;
	for(int i=k;i<=nn;i++){
		dp[i][0]+=dp[i-k][0];
		dp[i][0]%=mod;
	}
	for(int j=1;j<=nn;j++){
		for(int i=1;i<=nn;i++){
			if(i>=k)
			dp[i][j]+=mod-dp[i-k][j-1];
			dp[i][j]+=dp[i-1][j-1];
			dp[i][j]%=mod;
		}
		for(int i=k;i<=nn;i++){
			dp[i][j]+=dp[i-k][j];
			dp[i][j]%=mod;
		}
	}
	for(int j=0;j<=nn;j++){
		for(int i=nn;i>=k;i--){
			dp[i][j]-=dp[i-k][j];
			dp[i][j]+=mod;
			dp[i][j]%=mod;
		}
	}
	jc[0]=1;
	for(int i=1;i<=10000;i++){
		jc[i]=jc[i-1]*i;
		jc[i]%=mod;
	}
	F.n=0;
	F.f[0]=1;
	for(int t=1;t<=n;t++){
		g.n=a[t];
		for(int i=a[t];i>=0;i--){
			int gs;
			gs=dp[a[t]][i];
			g.f[i]=gs;
			g.f[i]*=ksm(jc[i],mod-2);
			g.f[i]%=mod;
		}
		fft();
	}
	int ans;
	ans=0;
	for(int i=0;i<=sm;i++){
		ans+=jc[i]*F.f[i]%mod;
		ans%=mod;
	}
	cout<<ans;
	return 0;
}
```
