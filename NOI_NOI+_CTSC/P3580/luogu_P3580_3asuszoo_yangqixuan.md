一道很好的 dp 题。

观察可发现，每辆车的发车时间为 $\max(t_{i-1}+1,t_i)$。

### 引理1 列车要么同时返回，要么不回。

证明：如果无车阻碍，容易发现全过更好，如果发现有阻碍，那会浪费一分钟，但是放最后仍会浪费一分钟，所以同时返回更好。

那我们便可推出 dp 式为 $dp_i=\min(\max(dp_j+i-j-1,t_i)+2s+i-j-1)$。

但是同时有 $i$ 和 $j$ 不好搞，所以我们可以尝试分离 $i$ 和 $j$，得到 $dp_i=\min(\max(dp_j-j-1,t_i-i)+2s+2i-j-1)$。

注意由于我们前面处理的发车时间，所以显然 $dp_j-j$ 和 $t_i-i$ 单调，我们可以维护最后一个 $dp_j-j \le t_i-i$ 的 $j$，然后带入公式计算。

~别看推理含金量很高，其实代码巨短~

::::info[CODE]
~~~cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+10;
long long n,s,t[N];
long long dp[N];
int main() {
	cin>>n>>s;
	t[0]=-1;
	for(int i=1;i<=n;i++)cin>>t[i],t[i]=max(t[i],t[i-1]+1);
	int k=0;
	for(int i=1;i<=n;i++) {
		while(k+1<i&&dp[k+1]-k-2<=t[i]-i)k++;
		dp[i]=t[i]-i+2*s+2*i-k-1;
		if(k+1<i)dp[i]=min(dp[i],dp[k+1]+2*s+2*i-2*k);
	}
	cout<<dp[n];
}
~~~
::::
