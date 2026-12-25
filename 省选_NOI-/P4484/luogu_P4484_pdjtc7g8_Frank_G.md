蒟蒻通过的第 **400** 题，写个题解庆祝一下。

[题目传送门](https://www.luogu.com.cn/problem/P4484)。

我看题解里巨佬都用杨表做。

那我就用~~杨表（bushi~~ 打表的方法来吧。

### 简述题意：

求长度为 $n(n\le 28)$ 的排列的最长上升子序列的**期望**。

### Solve：

#### PART 1:

由于我们求的是最长上升子序列，所以我们其实并不关注每一个数的值具体是多少，而是关注**两数之间的大小关系（即大于或小于等于）**。

**因此，我们可以将这个问题转化成将排列 $1,2,3……n$ 随机重排后的排列的最长上升子序列的期望。**

#### PART 2:

此时我们可以对状态进行描述（用 $n$ 位二进制的数表示），即**每一位用 $1$ 表示以这一位结尾的序列的最长上升子序列中包含这一位，用 $0$ 表示不包含**，将重排后的状态进行压缩（且显然每一个状态对应的序列的最长上升子序列的长度就是**这个二进制数中 $1$ 的个数**），之后用 **dp** 的方法求出所有重排的排列的最长上升子序列的长度和 $\sum\limits_{i=0}^{2^{n-1}-1} dp_{n,i}\times len(i)$。

这个方法的时间复杂度为 $O(n^2\times 2^n)$，几分钟就搞定了（蒟蒻亲测有效）。

#### PART 3：

最后再由数学期望的公式：$E(x)=\frac{\sum\limits_{i=1}^n X_i}{n}$，

得到最终的结果（此处需用逆元处理）：$ans=\frac{\sum\limits_{i=0}^{2^{n-1}-1} dp_{n,i}\times len(i)}{n!}$。

### 打表代码：


```cpp
const int mod=998244353;
freopen("P4484.out","w",stdout);
for(int n=1;n<=28;n++){
	for(int i=1,flag=1;i<=n;i++,flag^=1){
		fill(dp[flag],dp[flag]+(1<<i),0);
		for(int j=0;j<(pow(2,i-1));j++){
			dp[flag][pow(2,j)]=(dp[flag][pow[2,j]]+dp[flag^1][j])%mod;
			int flag1=-1;
			for(int l=i-1;l>=0;l--){
				int flag2=((j/pow(2,k))*pow(2,k+1))|pow(2,k)|(j&(pow(2,k)-1));
				if(j&(pow(2,k))) flag1=k;
				if(flag1) flag2^=(1<<(flag1+1));
				dp[flag][flag2]=(dp[flag][flag2]+dp[flag^1][j])%mod;
			}
		}
	}
	long long ans=0;
	for(int i=0;i<pow(2,n-1);ij++)ans=(ans+(__builtin_popcount(i)+1)*dp[n&1][i]%mod)%mod;
	for(int i=1;i<=n;i++)ans=ans*fpow(i,mod-2)%mod;
	cout << ans << ",";
}
	
```

### My code:

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
ll n,a[29]={0,1,499122178,2,915057326,540715694,946945688,422867403,451091574,317868537,200489273, 976705134,705376344,662845575,331522185,228644314,262819964,686801362,495111839,947040129,414835038,696340671,749077581,301075008,314644758,102117126,819818153,273498600,267588741};
int main(){
    cin >> n;
    cout << a[n];
    return 0;
}
```
[AC 记录](https://www.luogu.com.cn/record/197185684)。

完结撒花~~~
