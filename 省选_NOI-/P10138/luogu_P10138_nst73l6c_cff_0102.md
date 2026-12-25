注：下面所说的“前缀最大值”均为严格最大值。

对于每一对 $(a_i,h_i)$，我们有：

- 对于 $1\sim a_i$ 的数，（如果只考虑这个条件的话）它们可以是前缀最大值，也可以不是；
- 对于 $a_i+1\sim h_i-1$ 的数，它们不可能是前缀最大值；
- 对于 $h_i$，它必须是前缀最大值。

注意到如果有一个 $h_i$ 在其它的 $a_j+1\sim h_j-1$ 中，那么是无解的。如果有一对 $(a_i,h_i),(a_j,h_j)$ 满足 $h_i=h_j$，$a_i<a_j$，那么 $(a_i,h_i)$ 的要求更严格，后者就可以直接忽略。

把无解情况排除并忽略掉上面所说的情况后，剩下的区间必然互不相交。

先抛开 $N\le10^9$ 的数据范围不谈，来看看假设我们为每头奶牛设计一个状态，应该怎么进行 dp。

显然，这头奶牛有三种可能：

- 它可以是前缀最大值，也可以不是；
- 它不能是前缀最大值；
- 它必须是前缀最大值；

分别记这三种情况为 $0,-1,1$，第 $i$ 头奶牛的状态记为 $sta_i$。设 $dp_{i,j}$ 表示考虑前 $i$ 头奶牛，且前 $i$ 头奶牛中的最大值为 $j$ 时，有几种填法。那么可以推出如下状态转移方程：

$$dp_{i,j}=\begin{cases}\sum\limits^{j-1}_{k=1}dp_{i-1,k}&sta_i=1\\\sum\limits^{j-1}_{k=1}dp_{i-1,k}+dp_{i-1,j}\times j&sta_i=0\\dp_{i-1,j}\times j&sta_i=-1\end{cases}$$

其中求和的部分可以使用前缀和解决，这样就能在 $O(NC)$ 的时间复杂度内解决。

但是本题的 $N\le10^9$，显然不能直接设状态。注意到每一对 $(a_i,h_i)$ 都可以导致状态多出一块的 $0,-1,1$（分别是 $h_{i-1}+1\sim a_i$，$a_i+1\sim h_i-1$ 和 $h_i$），又注意到本题的 $Q\le100$，显然可以把每一块这样相同的状态合在一起考虑，因为这些格子可以选取的数的范围是相同的，直接使用快速幂即可求出这一整块的方案数。

设 $dp_{i,j}$ 为考虑前 $i$ 块，且这 $i$ 块的最大值为 $j$ 时，有几种填法，再设 $len_i$ 为第 $i$ 段的长度，那么可以得出：

$$dp_{i,j}=\begin{cases}\sum\limits^{j-1}_{k=1}dp_{i-1,k}&sta_i=1\\\sum\limits^{j-1}_{k=1}dp_{i-1,k}\times(j^{len_i}-(j-1)^{len_i})+dp_{i-1,j}\times j^{len_i}&sta_i=0\\dp_{i-1,j}\times j^{len_i}&sta_i=-1\end{cases}$$

$h_Q\sim N$ 的 $sta_i$ 全部为 $0$，这一块也是需要计算的，方法相同，不要忘了。

这里同样可以用前缀和优化，最后的复杂度就变为 $O(QC\log N)$ 了（其中 $\log N$ 是快速幂的复杂度）。这个转移方程式可以参照代码理解。

需要注意的是，如果跳过了一个本文开头所说的可以忽略的区间，那么需要把上一个区间的最后一个答案复制过来，否则处理下一块的答案时读到的之前的答案就是 $0$ 了。另外，还要注意数组的初始化，特别不要忘记初始化前缀和数组。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=105,M=1e4+5,mod=1e9+7;
pair<int,int>p[N];
int dp[N*3][M],sdp[N*3][M],len[N*3];
int ksm(int a,int b){
	int base=a,ans=1;
	while(b){
		if(b&1)ans*=base,ans%=mod;
		base*=base;base%=mod;
		b>>=1;
	}
	return ans;
}
int cal(int l,int r){
	return r-l+1;
}
int cal2(int n,int x){
	//有 n 个数，每个数的范围是 1-x，且这 n 个数的最大值是 x，求方案数 
	return (ksm(x,n)-ksm(x-1,n)+mod)%mod;
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int n,q,c;cin>>n>>q>>c;
    for(int i=1;i<=q;i++)cin>>p[i].first>>p[i].second;
    sort(p+1,p+1+q);
    p[0].second=0;
    dp[0][0]=1;
    for(int j=0;j<=c;j++)sdp[0][j]=1;
    for(int i=1;i<=q;i++){
		int i1=i*3-2,i2=i*3-1,i3=i*3;
        if(p[i].second==p[i-1].second){
        	for(int j=1;j<=c;j++)sdp[i3][j]=sdp[i1-1][j],dp[i3][j]=dp[i1-1][j];
        	continue;
        }
        if(p[i].first<p[i-1].second)return cout<<0<<endl,0;
        int __1=cal(p[i].first+1,p[i].second-1),_0=cal(p[i-1].second+1,p[i].first);
		for(int j=1;j<=c;j++){
			//第一段的 0
			dp[i1][j]=(dp[i1-1][j]*ksm(j,_0)%mod/*不是前缀最大值*/+sdp[i1-1][j-1]*cal2(_0,j)%mod/*是前缀最大值*/)%mod;
			//第二段的 -1
			dp[i2][j]=dp[i1][j]*ksm(j,__1)%mod;//不是前缀最大值
			//第三段的 1
			dp[i3][j]=sdp[i2][j-1]/* *cal2(1,j) */;//是前缀最大值
			sdp[i1][j]=(sdp[i1][j-1]+dp[i1][j])%mod;
			sdp[i2][j]=(sdp[i2][j-1]+dp[i2][j])%mod;
			sdp[i3][j]=(sdp[i3][j-1]+dp[i3][j])%mod;
		}
    }
    for(int j=1;j<=c;j++){
    	int _0=cal(p[q].second+1,n);
    	dp[q*3+1][j]=(dp[q*3][j]*ksm(j,_0)%mod+sdp[q*3][j-1]*cal2(_0,j)%mod)%mod;
    	if(_0==0)dp[q*3+1][j]=dp[q*3][j];
    	sdp[q*3+1][j]=(sdp[q*3+1][j-1]+dp[q*3+1][j])%mod;
	}
	cout<<sdp[q*3+1][c];
    return 0;
}
```
