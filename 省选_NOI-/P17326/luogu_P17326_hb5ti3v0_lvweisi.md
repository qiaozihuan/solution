### 题目大意
给定 $n$ 个英雄以及 $m$ 个怪兽，每一个英雄可以击败多个不同的怪物但只能击败一次，你有 $k$ 次机会让某一个英雄多击败一次怪物，但是对于某一个英雄只能使用一次加强机会，求问最多可以击败几种不同种类的怪物。
### 解题思路
~~注意到~~ $n$ 和 $m$ 并不大，考虑网络流。

先考虑 $k=0$ 的情况，我们可以把击败怪兽看作流量，那么就有对应英雄指向对应怪物流量为 $1$ 的边，表示每一个英雄可以花费 $1$ 的代价，也就是不使用药水可以击败的怪兽，当然，每一个怪兽向汇点连接流量为 $1$ 的边，以及把源点流向每一个英雄流量为 $1$ 的边，这样子就可以表示每一个英雄拥有一次的机会去消灭怪兽，就成了最大匹配问题，那么这样子就游刃而解了。

但是这仅仅只是 $k=0$ 的特殊情况，~~如果是这样就不会是蓝题了~~，对于这多出来的 $k$ 次操作机会，我们可以新建一个 $K$ 节点，表示可以借助此节点向英雄分发再一次打败怪兽的机会，那么根据题面的限制可以知道，这个 $K$ 节点最多只能分发 $k$ 次机会，且对于每一个英雄最多给予一次机会，那么就有了如下的建模，对于源点，我们向 $K$ 连接流量为 $k$ 的边，表示分发次数，然后我们将 $K$ 与每一个英雄连接流量为 $1$ 的边，表示分发一次，那么这道题目就完美解决了！

总结连边情况如下（令源点为 $s$，汇点为 $t$）：

1. $s$ 向每一个英雄连接流量为 $1$ 的边，表示可以有一次机会；
2. 每一个怪兽向 $t$ 连接流量为 $1$ 的边，表示击败后可获得的答案奖励（击败怪兽个数增加一）；
3. 每一个英雄向对应怪兽连接流量为 $1$ 的边，表示选择击败怪兽后需要花费的次数；
4. $s$ 向 $K$ 连接流量为 $k$ 的边，表示可以分发 $k$ 次机会；
5. $K$ 向每一个英雄连接流量为 $1$ 的边，表示 $k$ 向英雄分发最多一次的机会。

### 代码如下
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,s,t,cur[100005],dp[100005],dl[100005];
struct sbb{//个人变量名爱好，勿喷...
	int a,ne,qz;
};
vector<sbb>bian;
vector<int>qu[100005];
void add(int x,int y,int z){
	bian.push_back({x,y,z}),bian.push_back({y,x,0});
	int sz=bian.size();
	qu[x].push_back(sz-2),qu[y].push_back(sz-1);
	return ;
}
int bfs(){
	for(int i=0;i<=t;i++)cur[i]=0,dp[i]=-1;
	dl[0]=1,dl[1]=s,dp[s]=1;
	int f=0;
	while(f<dl[0]){
		int wz=dl[++f];
		for(auto I:qu[wz]){
			sbb nwz=bian[I];
			if(dp[nwz.ne]!=-1||nwz.qz==0)continue;
			dp[nwz.ne]=dp[wz]+1,dl[++dl[0]]=nwz.ne;
		}
	}
	return (dp[t]!=-1);
}
int dfs(int wz,int x){
	if(wz==t)return x;
	int nans=0;
	for(int &I=cur[wz];I<qu[wz].size();I++){
		int i=qu[wz][I];
		sbb nwz=bian[i];
		if(nwz.qz==0||dp[nwz.ne]!=dp[wz]+1)continue;
		int z=dfs(nwz.ne,min(x,nwz.qz));
		bian[i].qz-=z,bian[(i^1)].qz+=z;
		nans+=z,x-=z;
		if(x==0)break;
	}
	return nans;
}
int dn(){
	int ans=0;
	while(bfs()==1)ans+=dfs(s,1e14);
	return ans;
}
int k,K;
signed main(){
	cin>>n>>m>>k;
	K=n+m+1;
	t=n+m+2;
	for(int i=1;i<=m;i++)add(n+i,t,1);
	for(int i=1;i<=n;i++){
		int gs,z;
		cin>>gs;
		for(int j=1;j<=gs;j++)cin>>z,add(i,z+n,1);
	}
	add(s,K,k);
	for(int i=1;i<=n;i++)add(K,i,1),add(s,i,1);
	cout<<dn();
	return 0;
}
```
