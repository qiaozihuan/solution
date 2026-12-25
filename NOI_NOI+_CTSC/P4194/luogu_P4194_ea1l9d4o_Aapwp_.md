哇题解的建图还是太厉害了，~~所以写一篇题解记录一下这道我完全想偏了的题。~~

首先看到最大值最小，想到二分答案。

然后考虑对于每个 $x$ 如何进行 check。题意就是让我们构造出的这个 $B$ 矩阵，每一行/列与 $A$ 矩阵差的和的最大值，让这个最大值 $\le x$。所以每一行/列的和被限制在了 $[sum_l-x,sum_l+x]$ 和 $[sum_r-x,sum_r+x]$ 之间。加上每个元素也有限制，可以把原问题转化成有源汇的上下界可行流模型。

令每行 $i$ 对应一个行节点 $X_i$，每列 $j$ 对应一个列节点 $Y_j$。从源点像每个行节点连边，容量为对应行的区间约束。从每个列节点向汇点连边，容量为对应列的区间约束。然后每个行节点 $X_i$ 向每个列节点 $Y_j$ 连边，容量为 $[L,R]$，表示矩阵元素 $b_{i,j}$ 的取值范围。

思考为什么要这么连边。从 $X_i$ 流出的总流量等于第 $i$ 行的所有元素之和，源点 $S$ 到 $X_i$ 的边限制了总流出量在指定区间内。流入 $Y_j$ 的总流量等于第 $j$ 列的所有元素之和，$Y_j$ 到汇点 $T$ 的边限制了总流入量在指定区间内。所以从源点 $S$ 到汇点 $T$ 的流量守恒，为整个矩阵的元素和。而行节点 $X_i$ 到列节点 $Y_j$ 的流量 $f_{i,j}$ 就对应矩阵位置中 $(i,j)$ 的值，限制其流量为 $[L,R]$，就保证了每个元素在指定范围内。

然后跑有源汇上下界可行流即可。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e6+10,inf=1e9;

int n,m,a[205][205],fl[maxn],L,R;
int sl[205],sr[205];
struct edge{
	int nxt,to,val;
}e[2*maxn];
int head[maxn],edgenum=1;
void add(int u,int v,int w){
	e[++edgenum].nxt=head[u];
	e[edgenum].to=v;
	e[edgenum].val=w;
	head[u]=edgenum;
}
void add_edge(int u,int v,int w){
	add(u,v,w),add(v,u,0);
} 
void add(int u,int v,int l,int r){
	add_edge(u,v,r-l);
	fl[u]-=l,fl[v]+=l; 
}

int S,T,s,t;
int dep[maxn],cur[maxn];
bool bfs(){
	memset(dep,0,sizeof(dep));
	queue<int> q;
	q.push(S),dep[S]=1;
	while(!q.empty()){
		int x=q.front();q.pop();
		for(int i=head[x];i;i=e[i].nxt){
			int v=e[i].to;
			if(dep[v] || e[i].val<=0) continue;
			dep[v]=dep[x]+1;
			q.push(v);
		}
	}
	return dep[T]>0;
}

int dfs(int u,int flow){//flow指从u流出的流量 
	if(u==T || !flow) return flow;
	int res=0;
	for(int i=cur[u];i;i=e[i].nxt){
		cur[u]=i;
		int v=e[i].to;
		if(dep[v]==dep[u]+1 && e[i].val>0){
			int f=dfs(v,min(e[i].val,flow));
			e[i].val-=f,e[i^1].val+=f;
			flow-=f,res+=f;
			if(flow==0) break;
		} 
	} 
	return res; 
}
int dinic(){
	int res=0;
	while(bfs()){
		memcpy(cur,head,sizeof(head));
		res+=dfs(S,inf);
	}
	return res;
}

void init(){
	memset(fl,0,sizeof(fl)),memset(head,0,sizeof(head));
	edgenum=1;
}
bool check(int x){
	init();
	s=n*m+1,t=n*m+2,S=t+1,T=S+1;
	int cnt=0;
	for(int i=1;i<=n;i++){
		add(s,++cnt,max(0,sl[i]-x),sl[i]+x);
	}
	for(int i=1;i<=m;i++){
		add(++cnt,t,max(0,sr[i]-x),sr[i]+x);
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++)
			add(i,j+n,L,R);
	}
	add_edge(t,s,inf); 
	int ans=0;
	for(int i=1;i<=t;i++){
		if(fl[i]>0) add_edge(S,i,fl[i]),ans+=fl[i];
		else if(fl[i]<0) add_edge(i,T,-fl[i]);
	} 
	if(ans!=dinic()) return 0;
	return 1;
} 
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>a[i][j];
		}
	}
	cin>>L>>R;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			sl[i]+=a[i][j];
		}
	}
	for(int i=1;i<=m;i++){
		for(int j=1;j<=n;j++){
			sr[i]+=a[j][i];
		}
	}
	
	int l=0,r=2e5,ans=0;
	while(l<=r){
		int mid=(l+r)>>1;
		if(check(mid)) ans=mid,r=mid-1;
		else l=mid+1;
	}
	cout<<ans<<endl;
}
```
