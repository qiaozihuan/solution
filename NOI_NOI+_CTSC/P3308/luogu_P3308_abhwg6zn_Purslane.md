# Solution

对于第一问，这是很典的网络流模型。

考虑先求出每个点的 $dp_i$ 表示以 $i$ 结尾的最长上升子序列的长度。$j$ 是 $i$ 的**前驱**当且仅当 $j<i$ 且 $a_j < a_i$ 且 $dp_j+1=dp_i$。

然后对于所有 $dp_k=\max_{i=1}^n dp_i$，$k$ 的所有沿前驱走到 $0$ 的这一串数中间必须有一个数被删掉。于是就是拆点最小割问题。

上面的内容是普及组内容，非常简单。

但是我本人才疏学浅，根本不知道怎么求字典序最小的最小割。

但是考虑我从小到大枚举最小割的每一位。如果当前图 $s$ 和 $t$ 已经分开，那么直接结束过程。

否则，假设当前我们要删去数 $t$。考虑把 $t$ 拆点后那条边给**删掉**（相当于直接钦定它是最小割中的一个点），求出新的最小割，看看他们之间差的是不是恰好为删掉的那条边的价值。如果差的很少，那么说明这条边不可能存在于最小割之中。（由于“字典序”严重依赖最前面的位置，所以我们这么贪心的做是对的。）

非常简单粗暴。但是好像和题解中的东西不大一样。

题解如何判断当前状态下一条边是否可以在最小割中出现呢？

我们看一个不等式放缩。对于任何一个割（假设两个集合是 $S$ 和 $T$），都有：

$$\sum_{u\in S,v\in T,(u,v)\in E} c(u,v) \ge \sum_{u \in S,v\in T,(u,v) \in E} f(u,v) = w$$

其中 $w$ 是最大流。（至于右边那个等式为啥对，考虑你是一个流量，你每次从 $S$ 到 $T$ 会给 $\sum f$ 带来 $1$ 的贡献，穿回去会带来 $-1$ 的贡献。而最终你在 $t$，因此总的贡献就是 $1$。）

> 个人认为这个不等式是处理“最小割问题”的一个很重要的手段。

因此，如果我们这个割是最小割，那么必须有 $f(u,v)=c(u,v)$，也就是这条边**满流**。

不过呢，事情并非总是这样。因为我这条边满流，不代表我能找到一个穿过这条边的割，使得其他割上的边都满流啊！

因此还有一个限制条件：不存在 $u$ 到 $v$ 的**增广路**。因为如果存在，那么每次我们都必须断掉这条增广路上的一条边。你发现第二个限制包含了第一个，因此我们只需要看一看 $u$ 能不能到 $v$，通过有容量的边。

> 注：这个条件实际上是充要的。必要性显然，因为如果存在一个把 $u$ 和 $v$ 隔开的割，那么所有 $u$ 到 $v$ 的路径必然都至少有一条边是满流的。相反，如果 $u$ 到 $v$ 的路径每一条都至少有一条边是满流的，那么至少只关注这些满流边，他们足以把 $s$ 到 $t$ 给堵起来。然后你删掉其中赘余的，总能形成一个割，把 $u$ 和 $v$ 隔开。

PS：上面的东西都是我根据网上的资料自己胡言乱语几句，并没有系统学习过。如果有错，轻喷。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1400+10;
int T,n,tot,a[MAXN],b[MAXN],c[MAXN],hd[MAXN],id[MAXN],dp[MAXN],s,t; 
struct Edge {int to,nxt,w;}edge[MAXN*MAXN*2];
int add_edge(int u,int v,int f) {
	edge[++tot]={v,hd[u],f},hd[u]=tot;
	edge[++tot]={u,hd[v],0},hd[v]=tot;	
	return tot-1;
}
int cur[MAXN],dis[MAXN];
int bfs(int s,int t) {
	memset(dis,-1,sizeof(dis)),dis[s]=0;
	queue<int> q; q.push(s);
	while(!q.empty()) {
		int u=q.front(); q.pop();
		cur[u]=hd[u];
		for(int i=hd[u];i;i=edge[i].nxt) {
			int to=edge[i].to,w=edge[i].w;
			if(dis[to]!=-1||!w) continue ;
			dis[to]=dis[u]+1,q.push(to);
		}
	}
	return dis[t]!=dis[n+n+2];
}
int dinic(int u,int res) {
	int ans=0;
	if(u==n+n+1) return res;
	for(int i=cur[u];i;i=edge[i].nxt) {
		cur[u]=i;
		int to=edge[i].to,w=edge[i].w;
		if(!w||dis[to]!=dis[u]+1) continue ;
		int tmp=dinic(to,min(res,w));
		if(tmp) {
			edge[i].w-=tmp,edge[i^1].w+=tmp,ans+=tmp,res-=tmp;
			if(res==0) break;	
		} else dis[to]=-1;
	}
	return ans;
}
void solve(void) {
	cin>>n,tot=1,memset(hd,0,sizeof(hd));
	ffor(i,1,n) cin>>a[i];
	ffor(i,1,n) cin>>b[i];
	ffor(i,1,n) cin>>c[i];	
	ffor(i,1,n) id[i]=add_edge(i,i+n,b[i]);
	ffor(i,1,n) {
		dp[i]=0;
		ffor(j,0,i-1) if(a[i]>a[j]) dp[i]=max(dp[i],dp[j]+1);
		ffor(j,0,i-1) if(a[i]>a[j]&&dp[i]==dp[j]+1) if(j) add_edge(j+n,i,998244353); else add_edge(0,i,998244353);
	}
	int k=*max_element(dp+1,dp+n+1);
	ffor(i,1,n) if(dp[i]==k) add_edge(i+n,n+n+1,998244353);
	vector<int> ans;
	int flow=0,tmp=0;
	while(bfs(0,n+n+1)) while(tmp=dinic(0,998244353)) flow+=tmp;
	cout<<flow<<' ';
	vector<pair<int,int>> vc;
	ffor(i,1,n) vc.push_back({c[i],i});
	sort(vc.begin(),vc.end());
	ffor(i,0,n-1) {
		int idx=vc[i].second;
		if(bfs(idx,idx+n)==0) {
			ans.push_back(idx);	
			edge[id[idx]].w=edge[id[idx]^1].w=0;
			for(int j=2;j<=tot;j+=2) edge[j].w+=edge[j^1].w,edge[j^1].w=0;
			flow=0;
			while(bfs(0,n+n+1)) while(tmp=dinic(0,998244353)) flow+=tmp;
			if(flow==0) break;
		}
	}
	cout<<ans.size()<<'\n';
	sort(ans.begin(),ans.end());
	for(auto id:ans) cout<<id<<' ';
	cout<<'\n';
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--) solve();
	return 0;
}
```
