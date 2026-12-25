刚开始看到这道题，观察到一些可行的转移和这些转移的限制，就可以想到用网络流来做。那就考虑怎么建图了：
1. 首先源点与光明程度为 $1$ 的点相连，容量为 $n$，表示有 $n$ 个蜈蚣的光明程度等待被改变。
2. 再考虑第一个操作，就是把光明程度为 $a$ 的点连向光明程度为 $b$ 的点，容量为 $l$，表示可以使用 $l$ 次此操作把光明程度为 $a$ 的蜈蚣变为光明程度为 $b$ 的蜈蚣。
3. 第二个操作要把光明程度为 $a_1$ 到 $a_2$ 的点连向光明程度为 $b_1$ 的点。但是如果暴力地去连边，时间复杂度肯定不够，只能优化连边的过程。考虑建出两个虚点，并分为一个入点和一个出点，入点向出点连一条边，容量为 $l$，这样就把只能使用 $l$ 次的限制考虑进来了。再考虑用线段树优化建图过程，用线段树让所有 $a_1$ 到 $a_2$ 的点连向入点，再把出点连向 $b_1$ 点，这样就把这一操作考虑清楚了，则第三个操作同理。
4. 第四个操作在第二和第三两个操作的基础上把有一个单独的点也改成一个区间的连边就好了。
5. 最后让光明程度为 $k$ 的点连向汇点，容量为 $n$，则最后的答案就是最大流。

我这里求最大流用的是 dinic，题目不太卡常，其他更优的做法是肯定不会被卡掉的，只要你线段树优化建图没写错，应该就没什么大问题了。拜拜题目！
```cpp
#include<bits/stdc++.h>
#define pl1 lson[p1]
#define pr1 rson[p1]
#define pl2 lson[p2]
#define pr2 rson[p2]
#define pl lson[p]
#define pr rson[p]
#define int long long
using namespace std;
constexpr int N=3000000+10,M=5000000+10,inf=0x3f3f3f3f3f3f3f3f,base=46313246,mod=1000000007,B=350;
int n,m,k,s,t,flow,cnt=n,rt1,rt2;
int rtu[N<<2],rtd[N<<2],lson[N<<2],rson[N<<2];
int dep[N],head[N],cur[N],to[M],nxt[M],val[M],tot=1;
inline void add(int x,int y,int w){
	to[++tot]=y;
	val[tot]=w;
	nxt[tot]=head[x];
	head[x]=tot;
}
inline bool bfs(){
	memset(dep,0,sizeof dep);
	queue<int> q; q.push(s);
	dep[s]=1;
	while(!q.empty()){
		int x=q.front(); q.pop();
		for(int i=head[x];i;i=nxt[i]){
			int y=to[i];
			if(!dep[y]&&val[i]){
				dep[y]=dep[x]+1;
				q.push(y);
			}
		}
	}
	return dep[t]!=0;
}
inline int dfs(int x,int mf){
	if(x==t) return mf;
	int sum=0;
	for(int i=cur[x];i;i=nxt[i]){
		cur[x]=i;
		int y=to[i];
		if(dep[y]==dep[x]+1&&val[i]){
			int f=dfs(y,min(val[i],mf));
			mf-=f; sum+=f;
			val[i]-=f;
			val[i^1]+=f;
			if(!mf) break;
		}
	}
	if(!sum) dep[x]=0;
	return sum;
}
inline void dinic(){
	while(bfs()){
		memcpy(cur,head,sizeof head);
		flow+=dfs(s,inf);
	}
}
int ps1,psk;
inline void build(int &p1,int &p2,int L,int R){
	p1=++cnt;
	p2=(L==R)?p1:++cnt;
	if(L==R){
		if(L==1) ps1=cnt;
		if(L==k) psk=cnt;
		return;
	}
	int mid=(L+R)>>1;
	build(pl1,pl2,L,mid); build(pr1,pr2,mid+1,R);
	add(pl1,p1,inf); add(p1,pl1,0);
	add(pr1,p1,inf); add(p1,pr1,0);
	add(p2,pl2,inf); add(pl2,p2,0);
	add(p2,pr2,inf); add(pr2,p2,0);
}
inline void update(int p,int L,int R,int l,int r,int x,bool opt){
	if(l<=L&&R<=r){
		if(opt) add(p,x,inf),add(x,p,0);
		else add(x,p,inf),add(p,x,0);
		return;
	}
	int mid=(L+R)>>1;
	if(l<=mid) update(pl,L,mid,l,r,x,opt);
	if(r>mid) update(pr,mid+1,R,l,r,x,opt);
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie();
	cin>>n>>m>>k;
	build(rt1,rt2,1,k);
	s=0; t=cnt+2*m+1;
	add(s,ps1,n); add(ps1,s,0);
	add(psk,t,n); add(t,psk,0);
	for(int i=1,opt,w,l,r,x,y;i<=m;i++){
		cin>>opt>>w;
		if(opt==1){
			cin>>l>>x;
			cnt++;
			add(cnt,cnt+1,w); add(cnt+1,cnt,0);
			update(rt1,1,k,l,l,cnt,1);
			update(rt2,1,k,x,x,cnt+1,0);
			cnt++;
		}else if(opt==2){
			cin>>l>>r>>x;
			cnt++;
			add(cnt,cnt+1,w); add(cnt+1,cnt,0);
			update(rt1,1,k,l,r,cnt,1);
			update(rt2,1,k,x,x,cnt+1,0);
			cnt++;
		}else if(opt==3){
			cin>>l>>x>>y;
			cnt++;
			add(cnt,cnt+1,w); add(cnt+1,cnt,0);
			update(rt1,1,k,l,l,cnt,1);
			update(rt2,1,k,x,y,cnt+1,0);
			cnt++;
		}else{
			cin>>l>>r>>x>>y;
			cnt++;
			add(cnt,cnt+1,w); add(cnt+1,cnt,0);
			update(rt1,1,k,l,r,cnt,1);
			update(rt2,1,k,x,y,cnt+1,0);
			cnt++;
		}
	}
	dinic();
	cout<<flow<<"\n";
	return 0;
}
```
