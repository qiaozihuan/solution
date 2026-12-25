## 前言

难点在于转换和最后求组合数。

[题目传送门。](https://www.luogu.com.cn/problem/P5481)

## 讲解

### 思路

首先容易发现每行可以拆出来看，出了不同其他的没什么要求。假设我们已经知道了每一行的方案数 $t$，则答案就是 $A^n_t$。这个容易解释，就是在 $t$ 种方案选出 $n$ 个来拼接。

因为每行是单调不减的，所以直接比较最后一个数就可以了。

然后有两种解法。第一种是动态规划转组合数，第二种是差分。这里讲第二种。

先把这个最终序列弄出来一个差分数组 $d$，容易发现最后一个数就是 $d$ 的所有数总和。那我们直接枚举最后一个数，然后可无球的插板法就可以了啊，这里要注意第一个数最少是 $1$，所以要先给第一个分配一个数。这一部分答案是 $\sum^k_{i=1}C^{m-1}_{i+m-2}$。这个可以杨辉三角化简啊，就成了 $C^m_{m+k-1}$。

然后发现 $i+m-1$ 过于大了啊，所以不能直接逆元和其他的方法。

我们考虑把他拆了，拆成 $\frac{1}{m!} \times \frac{(m+k-1)!}{(k-1)!}$。发现 $m!$ 可以用分解质因数解决，所以我们再想后面怎么分解质因数。

发现后面就是 $\prod^{m-1}_{i=0}k+i$，只有 $m$ 个数，而前面质因数最多是 $m$，所以枚举下面的质因数，然后再用下面的质因数筛上面的数的质因数，然后指数相减快速幂就可以了。

这样筛完上面还可能有比 $m$ 大的质因子，直接整体乘起来就可以了。

最大的一坨就直接暴力 $O(n)$ 算就行了。

### 代码

下面是我的代码。

```cpp
#include <iostream>
#define int long long
using namespace std;
const int N=1e5+5;
bool vis[N];
int cnt1[N],cnt2[N],g[N];
int n,m,k,p;
int qpow(int a,int b){//快速幂
	int base=a,ans=1;
//	cout<<a<<' '<<b<<endl;
	while (b){
		if (b&1) ans=ans*base%p;
		base=base*base%p;
		b>>=1;
	}	
	return ans;
}
signed main(){
	cin >> n >> m >> k >> p;
	for (int i=0;i<m;++i){
		g[i]=k+i;
	}
	for (int i=2;i<=m;++i){//枚举质数
		if (!vis[i]){
			for (int j=2;j*i<=m;++j){//正常筛质数
				vis[j*i]=1;
			}
			for (int j=i,t=1;j<=m;j*=i,++t){//筛前面质因数
				cnt1[i]+=(m/j);
			}
			for (int j=k/i*i;j<k+m;j+=i){//枚举所有的倍数
				if (j<k) continue;
				while (g[j-k]%i==0) ++cnt2[i],g[j-k]/=i;//剥开
			}
		}
	}
	int C=1;
	for (int i=0;i<m;++i) C=C*g[i]%p;//把剩下的乘起来
	for (int i=2;i<=m;++i){
		if (vis[i]) continue;
		C=C*qpow(i,cnt2[i]-cnt1[i])%p;//指数快速幂
		cnt1[i]=cnt2[i]=0;
	}
	C+=p;
	int ans=1;
	for (int i=0;i<n;++i) ans=ans*(C-i)%p;
	cout<<ans<<endl;
	return 0;
}  
```
