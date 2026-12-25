## 思路分析：
DP，定义 $dp_{i,j}$ 表示经过了 $i$ 次连抽，第 $i$ 次的最后一抽抽中第 $j$ 张卡。有显然的转移：
$$dp_{i,j}=\max{dp_{i-1,k}+\sum_{t=k+1}^{j-c+1}a_t}$$
题目中限制很多，仔细分析一下有限制：$c\times i\le j\le\min(s,(c+d)\times i)$，$\max(c\times(i-1),j-c-d)\le k\le j-c$（$s=c\times n+m$）。前缀和优化一下得到了一个 $O(ns^2)$ 的转移，即 $a_i$ 表示前 $i$ 张牌欧气值之和，方程为：
$$dp_{i,j}=\max{dp_{i-1,k}-a_k+a_{j-c+1}}$$
不难发现 $a_{j-c+1}$ 是个常数，这个转移等价于滑动窗口，可以用小清新单调队列优化。如果一个决策点 $k$ 比你小且 $dp_{i-1,k}-a_k$ 也比你的小他就可以退役了。优化成了 $O(ns)$ 的时间复杂度，可以 AC 了。

记录转移路径是简单的，但别忘了。
## AC Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=50,S=2e5+10;
int n,m,c,d,s,a[S],dp[N][S],fr[N][S],p[N];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>c>>d,s=c*n+m;
	for(int i=1;i<=s;i++)cin>>a[i],a[i]+=a[i-1];
	memset(dp,-0x3f,sizeof(dp));
	dp[0][0]=0;
	for(int i=1;i<=n;i++){
		deque<int>q;
		for(int j=c*i;j<=min(s,(c+d)*i);j++){
#define F(i,k) (dp[i-1][k]-a[k])
			while(!q.empty()&&q.front()<j-c-d)q.pop_front();
			while(!q.empty()&&F(i,q.back())<=F(i,j-c))q.pop_back();
			q.push_back(j-c);
			dp[i][j]=F(i,q.front())+a[j-c+1];
			fr[i][j]=q.front();
		}
	}
	for(int i=max(c*n,s-d);i<=s;i++)
		if(dp[n][i]-a[i]>=dp[n][p[n]]-a[p[n]])
			p[n]=i;
	for(int i=n-1;i;i--)
		p[i]=fr[i+1][p[i+1]];
	cout<<dp[n][p[n]]+a[s]-a[p[n]]<<'\n';
	for(int i=1;i<=n;i++)
		cout<<p[i]-c+1<<' ';
	return 0;
}
```
完结撒花！！！
