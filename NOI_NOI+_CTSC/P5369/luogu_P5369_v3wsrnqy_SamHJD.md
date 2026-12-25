## [P5369 [PKUSC2018] 最大前缀和](https://www.luogu.com.cn/problem/P5369)

### 题意

求一个序列的所有排列的最大前缀和的和。

### 解法

看到 $n$ 的范围仅有 $20$，考虑状态压缩动态规划。为了方便，后面的数组中 $i$ 均为一个二进制下的数，表示全集序列的一个子集，某一位为 $1$ 意味着取。

首先思考最大前缀的性质：最大前缀一定没有一个负后缀，否则不为最优。同样的，最大前缀后面的部分一定没有一个正前缀。

我们设 $f_i$ 表示子集 $i$ 所有排列中，最大前缀和为 $sum_i$ 的情况，设 $sum_i$ 为子集 $i$ 所有元素的和。并设 $g_i$ 表示子集 $i$ 的所有排列中，没有正前缀和的情况。

这样，对于一个子集 $i$，他对答案的贡献为 $f_i\times g_{n-i}\times sum_i$。接下来考虑如何更新 $f,g$。

$$g_i=\begin{cases}0\ (sum_i>0)\\\sum\limits_{j\in i} g_{i-j}\end{cases}$$

如果 $i$ 的和大于 $0$，则其所有元素可以加入最大前缀和中，因此为 $0$，否则删掉任意一个 $1$ 来更新。

$$f_{i+j}=\begin{cases}\sum\limits_{j\not\in i}f_i\ (sum_i>0)\end{cases}$$

对于 $f$ 的转移，由于比 $g$ 的限制多些，我们不能直接枚举 $1$ 转移，考虑用 $f_i$ 更新其他 $f$。

我们枚举一个不属于 $i$ 集合中的一个元素 $j$，$j$ 将放在排列的最前面。这样，如果 $sum_i>0$，那么这个排列的最大前缀和一定是 $j+i$ 这些元素。否则不可能最大前缀和为 $sum_{i_j}$，而因该是 $j$ 加 $i$ 当前排列的最大前缀和的元素构成 $i+j$ 当前排列的最大前缀和。

所以，如果 $sum_i>0$，那么可以用 $f_i$ 更新 $f_{i+j}$，否则不行。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MOD=998244353,N=1<<20;
int n,f[N],g[N],ans,sum[N];
int lowbit(int x){
	return x&-x;
}
signed main(){
	scanf("%lld",&n);
	for(int i=0;i<n;++i){
		scanf("%lld",&sum[1<<i]);
		f[1<<i]=1;
	}
	for(int i=1;i<(1<<n);++i) sum[i]=sum[i^lowbit(i)]+sum[lowbit(i)];
	//每次获取i的最低位1，将其删去后的那个sum更新这个sum，当然你也可以dfs
	g[0]=1;
	for(int i=1;i<(1<<n);++i){
		if(sum[i]>=0){//更新f
			for(int j=0;j<n;++j){//枚举不属于i的一个元素j
				if(!(i&(1<<j))) f[i|(1<<j)]=(f[i|(1<<j)]+f[i])%MOD;
			}
		}
		else{//更新g
			for(int j=0;j<n;++j){//枚举属于i的一个元素j
				if(i&(1<<j)) g[i]=(g[i]+g[i^(1<<j)])%MOD;
			}
		}
	}
	for(int i=1;i<(1<<n);++i) ans=(ans+((sum[i]*f[i])%MOD*g[(1<<n)-1^i]%MOD)+MOD)%MOD;
	//计算答案
	printf("%lld",ans);
	return 0;
}
```
