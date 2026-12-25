先考虑如何表示每个点能够处理的点。考虑以每只羊为起点的最短路到每个点的最短距离，处理后此时考虑 "深度"，即距离大的一定能够 "控制" 相邻距离小的点，如此反复到底部就是控制的羊。这一复杂度直接 bfs 就是 $O(n)$。

此时，考虑先求出答案。$dp_{i,???}$ 表示第 $i$ 个点的信息。我们还没有确定问号的内容，但应当是个 $O(1)$ 信息。

考虑转移。只考虑儿子的信息。儿子分为以下三类：
- dep 比他小的。
- dep 等于他的。
- dep 大于他的。

如图表示，箭头表示控制关系。

![](https://cdn.luogu.com.cn/upload/image_hosting/rt1rj3dq.png)

考虑二三类儿子节点。此时无论这个目前变化及其祖先变化如何，都不会改变状态，故应当在转移前局部满足。

再考虑一类儿子节点，此时这个儿子节点控制的地方应当至少局部合法，即可能通过祖父或其他转移达到满足。

这里还不够，再次考虑三类儿子节点，若从该儿子节点能够有牧羊人满足跳出子树控制这个节点，那么可能目前节点无需放牧羊人。

故定义 $dp_{i,0/1/2}$ 表示节点 $i$ 局部合法/局部满足/可跳出子树的答案。

特别的，如果这个节点不是要被控制的，那么让其局部满足可以是各个子树局部满足。

转移方程为

$$
dp_{i,0}\gets\sum _{v \in \text{childs},\text{dep}_v<\text{dep}_i}dp_{i,0}+\sum _{v \in \text{childs},\text{dep}_v\geq\text{dep}_i}dp_{i,1}\\
dp_{i,1},dp_{i,2}\gets\sum _{v \in \text{childs},\text{dep}_v<\text{dep}_i}dp_{i,0}+\sum _{v \in \text{childs},\text{dep}_v\geq\text{dep}_i}dp_{i,1}+\min(1,\min_{v \in \text{childs},\text{dep}_v>\text{dep}_i}(dp_{i,2}-dp_{i,1}))。

$$
当 $dep_i\neq 0$ 的时候，$dp_{i,1}$ 还可取 $\sum_{v \in \text{childs}}dp_{i,1}$。

考虑如何输出方案，只需要按照以上步骤再次 dfs，根据应当取得 $dp_{i,0/1/2}$ 进行操作，放入答案继续递归即可。

时间复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace _wrk{;
vector<int>g[1000006];
bool u[1000006];
int dep[1000006];
bool vis[1000006];
int dp[1000006][3];
int cnt[1000006];
int q[1000006],w[1000006],e[1000006],t[1000006];
void dfs(int now,int fa){
	for(auto x:g[now])if(x!=fa){
		dfs(x,now);
	}
	t[now]=1;
	for(auto x:g[now])if(x!=fa){
		if(dep[x]<dep[now]){
			q[now]+=dp[x][0];
			w[now]+=dp[x][1];
		} else{
			e[now]+=dp[x][1];
		}
		if(dep[x]>dep[now]){
			t[now]=min(t[now],dp[x][2]-dp[x][1]);
		} 
	} 
	dp[now][0]=e[now]+q[now];
	dp[now][1]=e[now]+q[now]+t[now];
	if(dep[now])dp[now][1]=min(dp[now][1],e[now]+w[now]);
	dp[now][2]=e[now]+q[now]+t[now];
}
vector<int>ans;
void findsol(int now,int fa=0,int type=1){
	if(type==0){
		for(auto x:g[now])if(x!=fa){
			if(dep[x]<dep[now]){
				findsol(x,now,0);
			}else{
				findsol(x,now,1);
			}
		}
		
	}else if(type==1){
		if(dep[now]&&dp[now][1]==e[now]+w[now]){
			for(auto x:g[now])if(x!=fa){
				findsol(x,now,1);
			}
		}else{
			int p=now;
			for(auto x:g[now])if(x!=fa&&dep[x]>dep[now]&&dp[x][2]-dp[x][1]==t[now]){
				p=x;
				break;
			}
			if(p==now)ans.push_back(now);
			else findsol(p,now,2);
			for(auto x:g[now])if(x!=fa&&x!=p){
				if(dep[x]<dep[now]){
					findsol(x,now,0);
				}else{
					findsol(x,now,1);
				}
			}
			
		}
	}else if(type==2){
		int p=now;
		for(auto x:g[now])if(x!=fa&&dep[x]>dep[now]&&dp[x][2]-dp[x][1]==t[now]){
			p=x;
			break;
		}
		if(p==now)ans.push_back(now);
		else findsol(p,now,2);
		for(auto x:g[now])if(x!=fa&&x!=p){
			if(dep[x]<dep[now]){
				findsol(x,now,0);
			}else{
				findsol(x,now,1);
			}
		}
		
	}else{
		cout<<type<<endl;
		assert(0);
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	int n,k;
	cin>>n>>k;
	for(int i=1;i<n;i++){
		int a,b;
		cin>>a>>b;
		g[a].push_back(b);
		g[b].push_back(a); 
	} 
	queue<int>c;
	for(int i=1;i<=k;i++){
		int x;
		cin>>x;
		u[x]=1;
		c.push(x);
		vis[x]=1;
	}
	while(c.size()){
		auto u=c.front();c.pop();
		for(auto v:g[u]){
			if(!vis[v]){
				vis[v]=1;
				dep[v]=dep[u]+1;
				c.push(v); 
			}
		}
	}
	dfs(1,0);
	cout<<dp[1][1]<<'\n';
	findsol(1,0);
	for(auto x:ans)cout<<x<<' ';
	
	
	return 0;
}
}
signed main(){
	   return _wrk::main();
}
```
[AC](https://www.luogu.com.cn/record/178456780) 记录。
