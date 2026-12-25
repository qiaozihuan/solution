被线段树优化建图折磨了一下午，又卡了一下午常。

### 题目解析

二分图最大权匹配，但是左边的每个点会连接右边的 $l_i$ 到 $r_i$ 的点。

因为网络流算法从不屈服于和 KM 的淫威之下，所以我们放弃神秘 KM 科技，使用费用流算法解决。

首先我们依照题目模拟建图的话，边数是 $O(n^2)$ 的。看一眼我们费用流 $O(nmf)$ 的复杂度，再看一眼 $n\le 5\times 10^3$ 的数据范围，显然不能过。所以我们需要一个线段树优化建图，所以打上了之后交一发，喜提 33pts，原来这题这么卡常。

我们想到了一个费用流算法就是 zkw 费用流，但是这个东西是基于 KM 的重标号做的，而且没法处理负权边，非常的不美丽，于是我们手动魔改 zkw 费用流。

首先多路增广是必须的，所以把 spfa 倒着跑。

然后对着这个 spfa 一顿卡常，具体地就是加上 slf 和 lll 优化。

slf 其实很简单，就是每次入队的时候，如果这个点的 dis 比队头的 dis 大，就把他塞到队头，不然就塞到队尾。

lll 其实也很简单，存储整个队列所有的 dis 总和，每次出队的时候，如果队列 dis 平均值小于现在出队的队头，就把这个队头扔到队尾去。

但是这题的图没有恶意构造，所以不加优化也可以，最主要的是要倒着跑 spfa 多路增广，当前弧也可以不加，因为反正多路增广，跑这个 dfs 的次数很少，当前弧还会增加常数，不如不加了。

然后跑一个最大费用最大流即可，把所有费用取反就行。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+10;
const int inf=0x3f3f3f3f;
int s,t,mncos=0;
struct node{
	int to,nxt,flow,cost;
}edge[N*2]; int head[N],cnt=-1;
inline void add(int u,int v,int w,int c){
	edge[++cnt].to=v;
	edge[cnt].flow=w;
	edge[cnt].cost=c;
	edge[cnt].nxt=head[u];
	head[u]=cnt;
}
inline void adde(int u,int v,int w,int c){
	add(u,v,w,c); add(v,u,0,-c);
}

bitset<N>vis; int dis[N];
inline bool spfa(){
	vis=0; memset(dis,0x3f,sizeof dis);
	dis[t]=0; vis[t]=1; int sum=dis[s],num=1;
	deque<int>q; q.push_front(t);
	while(!q.empty()){
		int u=q.front(); 
		while(dis[u]*num>sum){//lll
			q.pop_front();
			q.push_back(u);
			u=q.front();
		}
		q.pop_front();
		sum-=dis[u];
		num--;
		for(int i=head[u];~i;i=edge[i].nxt){
			int v=edge[i].to;
			if(edge[i^1].flow&&dis[v]>dis[u]-edge[i].cost){//倒着跑 spfa
				dis[v]=dis[u]-edge[i].cost;
				if(!vis[v]){
					vis[v]=1;//slf
					if(!q.empty()&&dis[v]<dis[q.front()]) q.push_front(v);
					else q.push_back(v);
				} 
			}
		}
		vis[u]=0;
	}
	return dis[s]<inf;
}

inline int dfs(int u,int f){
	if(u==t){
		vis[t]=1; return f;
	}
	vis[u]=1;int r=f;
	for(int i=head[u];~i;i=edge[i].nxt){
		int v=edge[i].to; if(!vis[v]&&edge[i].flow&&dis[u]-edge[i].cost==dis[v]){//这边也要倒着枚举
			int tmp=dfs(v,min(edge[i].flow,r));
			if(tmp){
				mncos+=tmp*edge[i].cost;
				edge[i].flow-=tmp;
				edge[i^1].flow+=tmp;
				r-=tmp;
			}
			if(r==0) break;
		}
	}
	return f-r;
}

inline int zkw(){
	int mxflo=0;
	while(spfa()){
		vis[t]=1;
		while(vis[t]){
			vis=0;
			mxflo+=dfs(s,inf);
		}
	}
	return mxflo;
}

void build(int x,int l,int r){//线段树优化建图，只需要一个入树就行。
	if(l==r){
		adde(x,t,1,0);
		return;
	} int mid=(l+r)/2;
	build(x*2,l,mid); build(x*2+1,mid+1,r);
	adde(x,x*2,inf,0); adde(x,x*2+1,inf,0);
}

void modify(int x,int l,int r,int L,int R,int f){//从 f 连到 [l,r] 区间，[L,R] 是当前节点 x 的负责区间
	if(l<=L&&R<=r){
		adde(f,x,inf,0);
		return;
	}
	if(L>r||R<l) return;
	int mid=(L+R)/2;
	modify(x*2,l,r,L,mid,f);
	modify(x*2+1,l,r,mid+1,R,f);
}

void fake_main(){
	memset(head,-1,sizeof head);
	int n; cin>>n; s=N-1,t=s-1; n--;//注意读题，每个人对应的是区间不是点。
	build(1,1,n);
	for(int i=1;i<=n+1;i++){
		int l,r,w; cin>>l>>r>>w; r--;
		modify(1,l,r,1,n,n*4+i);
		adde(s,n*4+i,1,-w);
	}
	zkw();
	cout<<-mncos<<"\n";
}

signed main(){
	ios::sync_with_stdio(false);
	int t; t=1;
	while(t--) fake_main();
}

```

跑了个总用时 6.6s 左右的成绩，被 KM 拉爆了，只是勉强能过，哭了。
