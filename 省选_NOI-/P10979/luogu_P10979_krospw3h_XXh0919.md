这个题算斜率优化 dp 里面比较简单的了吧，还是很容易能想到思路。

首先我们肯定能看出来这是 dp。方程也很好想：

$$dp_i=\text{min}\{dp_j+t_i(c_i-c_j)+s(c_n-c_j)\}$$

其中 $0\le j<i$，$t_i$ 和 $c_i$ 均已做前缀和处理。

但是显然这个方程的复杂度已经达到了 $O(n^2)$，对于这个题会爆炸，所以考虑优化。

我们把原方程转换一下：

$$dp_i=\text{min}\{dp_j+t_ic_i-t_ic_j+s\times c_n-s\times c_j\}$$

把与 $j$ 无关的都提到外面：

$$dp_i=\text{min}\{dp_j-c_j(t_i+s)\}+t_ic_i+s\times c_n$$

移项，得：

$$dp_i-t_ic_i-s\times c_n=\text{min}\{dp_j-c_j(t_i+s)\}$$

现在我们令 $k_i=t_i+s$，$x_j=c_j$，$b_i=dp_i-t_ic_i-s\times c_n$，$y_j=dp_j$，则式子就变成了：

$$b_i=\text{min}\{y_j-k_ix_j\}$$

这不就是斜率优化板子吗？！在本题中，斜率单调上升，维护下凸壳。

于是代码也就写出来了：

```cpp
#include<bits/stdc++.h>
#define int long long
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
#define per(i,a,b) for(int i=(a);i>=(b);--i)
#define pi pair<int,int>
#define mkp(a,b) make_pair((a),(b)) 
#define IOS cin.tie(0)->sync_with_stdio(0)
using namespace std;
const int N=1e6+15;

int n,s;
int t[N],c[N];
int q[N],hh,tt;
int dp[N];

signed main(){
	IOS;
	cin>>n>>s;
	rep(i,1,n){
		cin>>t[i]>>c[i];
		t[i]+=t[i-1];
		c[i]+=c[i-1];
	}
	hh=0,tt=-1;
	q[++tt]=0;
	rep(i,1,n){
		while(hh<tt&&dp[q[hh+1]]-dp[q[hh]]<(s+t[i])*(c[q[hh+1]]-c[q[hh]]))++hh;
		int j=q[hh];
		dp[i]=dp[j]-(s+t[i])*c[j]+t[i]*c[i]+s*c[n];
		while(hh<tt&&(dp[q[tt]]-dp[q[tt-1]])*(c[i]-c[q[tt]])>=(dp[i]-dp[q[tt]])*(c[q[tt]]-c[q[tt-1]]))--tt;
		q[++tt]=i; 
	}
	cout<<dp[n]<<endl;
	return 0;
} 
```
当然这个题保证了时间 $t_i$ 单调递增。那如果不保证了时间 $t_i$ 单调递增呢？（比如 [P5785](https://www.luogu.com.cn/problem/P5785)）

这个时候为了维护下凸壳，我们就需要二分了。当然代码就不放了，请各位自行求解。
