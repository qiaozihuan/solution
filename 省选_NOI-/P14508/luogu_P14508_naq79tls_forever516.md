花了两个小时打出来的，结果最短路太劣了，超时了。
# 题意
有一个无限长的数轴，起点在一，目标位置在区间 $[1, n]$ 内。每次可以选择一种移动方式（移动距离 $a_i$，花费 $b_i$），并得知移动过程中是否经过目标位置。问在最坏情况下，确定目标位置的最小总花费，无法确定则输出 -1。

# 解法
首先，我们从特殊性质入手。特殊性质 A 的部分分，我们只需要取代价最小的走即可。对于特殊性质 B，它简化了动规思路，让我们不用记录最小花费，只需要知道走了多少步，就可以算代价。

发现特殊性质 B 的计算有点像动规，我们考虑设计动规方程 $f_i$ 表示 $n=i$ 时问题的解。此时我们不难发现，这个东西可以从前面转移而来。即满足最优子结构。

设 $dis_i$ 表示走长度为 $i$ 的最小代价，这个可以用最短路求（没想到我挂在了这里），然后题目询问的是最坏情况下，我们考虑从较劣的情况转移而来，综上转移式为:
$$f_i=\min_{j=1}^{i}(f_i,\max(f_{i-j},f_j)+dis_j)$$

考虑初始化，显然长度为一时根本不需要找，一定会出现在点一，所以 $f_1=0$。

代码不难得到，具体如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define vi vector<int>
#define pt array<int,2>
const int inf=1e18;
int c,t,n,m;
signed main() {
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>c>>t;
	while(t--) {
		cin>>n>>m;
		bool ji=1,ou=1,tp=0;
		vi a(m+1),b(m+1),dis(2*n+10,inf),vis(n+1,0),f(n+1,inf);
		F(i,1,m)cin>>a[i],(a[i]&1?ou=0:ji=0),tp=(a[i]==1);
		F(i,1,m)cin>>b[i];
		priority_queue<pt,vector<pt>,greater<pt>>pq;
		F(i,1,m)if(dis[a[i]]>b[i])dis[a[i]]=b[i],pq.push({b[i],a[i]});
		dis[0]=0,pq.push({0,0});f[1]=0;
		while(!pq.empty()){
			auto tp=pq.top();pq.pop();
			int d=tp[0],u=tp[1];
			if(d!=dis[u])continue;
			F(i,1,m){
				int v1=u+a[i],v2=abs(u-a[i]);
				if(v1<=n&&dis[v1]>d+b[i])dis[v1]=d+b[i],pq.push({dis[v1],v1});
				if(v2<=n&&dis[v2]>d+b[i])dis[v2]=d+b[i],pq.push({dis[v2],v2});
			}
		}
		F(i,1,n)F(j,1,i)f[i]=min(f[i],max(f[i-j],f[j])+dis[j]);
		cout<<(f[n]>=inf?-1:f[n])<<"\n";
	}
	return 0;
}
```
