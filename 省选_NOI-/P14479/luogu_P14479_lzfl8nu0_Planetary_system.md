## 前言：
本题解为本人赛时通过这题的做法，有正确性但复杂度不是正解。
## 思路分析：
首先有朴素 DP：
```cpp
for(int i=l;i<=r;i++){dp[i]=0;
	for(int j=l;2*j<=i+l-1;j++)
		dp[i]=max(dp[i],dp[j]+w(l,j));
}
```
$w$ 为 $l\sim j$ 与 $j+1\sim i$ 的贡献。这是显然的。至此获得 $29$ 分。

考虑优化。当 $i$ 变为 $i+1$ 时，我们可以还是从原来最优的 $j$ 转移，也就是说 $dp_{i+1}$ 一定不小于 $dp_i$。前缀最大值之后只用从新增的 $j$ 转移即可，双指针实现。至此获得 $39$ 分。

注意到每个没过的子任务都只有 $1$ 个点时间超限，这说明这个做法很有潜力！还是利用 $dp$ 的单调性，$dp_j\le dp_i(j<i)$，有可能让 $dp_i$ 变大仅当 $dp_j=dp_i$，在相等的基础上再去判断 $w$ 是否为 $1$。

提交发现过了！来想想这样为什么快。答案不超过 $\log n$ 次，每次都是 $+1$，当数据随机时 $w$ 的判断次数是 $\log n$ 级别的。这似乎还不足以通过，但是 $w$ 判断的长度是倍增的，仅最后一组可能达到 $\frac{r-l+1}{2}$ 的级别，类似迭代加深搜索。所以这个代码在随机数据下跑出了接近 $O(qn)$ 的复杂度！再加上这种写法优秀的常数……
## AC Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+10;
int n,q,a[N],dp[N];
bool w(int l,int r){
	for(int i=l,j=r+1;i<=r;i++,j++)
		if(a[i]==a[j])return 1;
	return 0;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++)
		cin>>a[i];
	while(q--){
		int l,r;cin>>l>>r;dp[l]=0;
		for(int i=l+1,j=l;i<=r;i++){
			dp[i]=dp[i-1];
			while(2*j<=i+l-1){
				if(dp[j]==dp[i]&&w(l,j))dp[i]=dp[j]+1;
				j++;
			}
		}cout<<dp[r]<<'\n';
	}
	return 0;
}
```
完结撒花！！！
