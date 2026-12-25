被 CSP 打击到了，做个交互。

给的 $1000000\approx43000\times\log_{2}43000\times1.5$，应该是一个分治相关的东西。

我们可以先用 $2N$ 次操作把这些矿物分成两部分使得每个部分的矿物不同（没想到这一步，看的官方题解）。

显然我们可以对于 $N$ 种矿物，然后分成单独的 $L$ 种矿物和单独的 $(N-L)$ 种矿物，接着递归处理。其中，我们可以选第一部分的 $L$ 个矿物和第二部分的所有矿物进行操作，每次会消耗 $(N+L)$ 次操作。

令 $L=\frac{N}{2}$ 好像会爆炸，不妨设 $dp_N$ 表示对于总共有 $N$ 种矿物时消耗的最小操作数，$d_N$ 表示 $L$ 的值。我们有：$dp_N=\min_{i=1}^{N-1}(dp_i+dp_{N-i}+N+i)$。决策点有单调性，直接预处理每种情况下的决策点，或者是发现决策点在 $\frac{3-\sqrt5}{2}N$ 附近。随机打乱后再加一个第一部分的矿石全部匹配就退出的剪枝即可通过。

update on 2026.9.2：等会，我们的 dp 似乎有问题！

如果你直接这么写决策点发现甚至比取 $\frac{3-\sqrt5}{2}N$ 还劣，因为我们这个剪枝其实是很管用的（不加次数会超），需要把我们的剪枝算进 dp 里。

根据经典结论：随机一个 $1\sim N$ 的排列，使得 $1\sim i$ 在 $1\sim p$ 中都出现且 $p$ 最小，$p$ 的期望为 $\frac{i(N+1)}{i+1}$。将式子改为 $dp_N=\min_{i=1}^{N-1}(dp_i+dp_{N-i}+\frac{i(N+1)}{i+1}+i)$ 就可以通过了，当然这个的决策点也依旧有单调性。

补一下代码吧还是：

```cpp
#include "bits/stdc++.h"
using namespace std;
constexpr int N=1e5+5;
mt19937 rnd(time(NULL));
int Query(int x);
void Answer(int a, int b);
int nowans,col[N],typ[N],L[N];
double dp[N];
inline int query(int x){return col[x]^=1,Query(x);}
inline void solve(vector<int>v){
	if(v.size()==2){Answer(v[0],v[1]);return;}
	vector<int>l(0),r(0),p(0),q(0);
	int cnt=0;
	int pl=L[v.size()/2],k=0;
	for(auto it:v)typ[it]?p.push_back(it):q.push_back(it);
	for(int i=0;i<pl;++i)nowans=query(q[i]),r.push_back(q[i]),++cnt;
	for(int i=pl;i<(int)(q.size());++i)l.push_back(q[i]);
	for(auto it:p){
		if(k==pl)l.push_back(it);
		else{
			int x=query(it);
			if((nowans!=x)==col[q[0]])l.push_back(it);
			else r.push_back(it),++k;
			nowans=x;++cnt;
		}
	}solve(l),solve(r);
}
void Solve(int N){
	vector<int>v(0);
	for(int i=1;i<=(N<<1);++i)v.push_back(i);
	shuffle(v.begin(),v.end(),rnd);
	for(auto it:v){int x=query(it);typ[it]=(x==nowans),nowans=x;}
	dp[0]=0,dp[1]=0,L[0]=L[1]=1;
	for(int i=2,now=1;i<=N;++i){
		while(now+1<i&&
		dp[now]+dp[i-now]+now*1.0/(now+1)*(i+1)+now>dp[now+1]+dp[i-now-1]+(now+1)*1.0/(now+2)*(i+1)+now+1)++now;
		dp[i]=dp[now]+dp[i-now]+now*1.0/(now+1)*(i+1)+now,L[i]=now;
	}solve(v);
}
```
