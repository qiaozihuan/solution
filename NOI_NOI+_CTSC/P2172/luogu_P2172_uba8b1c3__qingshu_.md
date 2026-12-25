挺好的一道偏板子的最小路径覆盖，但是因为 fastio 调了一个上午 qwq。

# 题意：

给定一个 $N \times M$ 的由 ```.``` 与 ```x``` 构成的图，每一次可以在本图寻找任意 ```.``` 点作为起点，每一次可以向下走 $R \times C$ 格到达一个 ```.``` 点，且已经走过的格子不能再次行走，询问最少数量路径覆盖全部 ```.``` 点。

# 建模：

本题解虽然演示代码是 HLPP 做法，但于板子并未做改动，依旧仅需关注建模特点，这个是通用的。所以要用 Dinic 的可以放心食用。

首先考虑记录所有 ```.``` 点的个数为 $sum$。最后答案输出的时候会使用。

对于一个最小路径覆盖问题，我们考虑把一个点拆解成两个点称作**入点**与**出点**，但是与寻常拆点不同的是，两点之间并无连边。

考虑建立超级源 $s$ 与超级汇 $t$。因为本题所有 ```.``` 点均可作为起始点，所以给每一个入点与 $s$ 都连上一条流量为 1 的边。同理，给每一个出点与 $t$ 都连上一条流量为 1 的边。

对于每一个点往下可以走到的四个方向遍历一遍，如果可以到达就把该点与目标点的出点建立一条流量为 1 的边。

# 结论证明，思路：

这样，我们每一次寻找到的增广路（推进到的下一个点）的顺序应该是一定的。

```
源点、入点、出点、汇点。
```

这种顺序本质上可以理解为合并一条路径，为什么呢？首先考虑重复使用的问题，因为每一次仅仅会选择一个入点与一个出点，所以这个条边的流量一定会被清零，不会出现重复使用的情况（包括反悔，因为反悔不影响使用情况，依然成立）。

既然合并了两个点作为一条路径，只要其他的点与这两个点联系上，我们就可以看做再合并进来，所以把最大流表示出来其实是一条一条的路径。

因为最大流会把整张图的**最大**流量表示出来，而无法被计算进答案的可以看做是每一条路径的起点（比如说两个点之间建立路径，对最大流的贡献仅仅有 1），而我们询问的最小路径覆盖问题的答案就是起点的数量。也就是开始提到的 $sum$ 减去网络最大流。

# code：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,r,c,s,t,sum;
char mp[100][100];
struct edge{
	int to,nxt;
	long long val;
}e[5200010];
int head[5200010],tot=1,h[5200010];
struct cmp{
	inline bool operator ()(int x,int y)const{
		return h[x]<h[y];
	}
};
priority_queue<int,vector<int>,cmp>qq;
queue<int>q;
long long over[5200010],vist[5200010],gap[5200010];
void add(int u,int v,long long w){
	e[++tot].to=v;
	e[tot].nxt=head[u];
	e[tot].val=w;
	head[u]=tot;
	
	e[++tot].to=u;
	e[tot].nxt=head[v];
	e[tot].val=0;
	head[v]=tot;
}
bool bfs(){
	for(int i=1;i<=t;i++){
		h[i]=1e9;
	}
	h[t]=0;
	q.push(t);
	while(!q.empty()){
		int x=q.front();
		q.pop();
		for(int i=head[x];i;i=e[i].nxt){
			int v=e[i].to;
			if(e[i^1].val&&h[v]>h[x]+1){
				h[v]=h[x]+1;
				q.push(v); 
			}
		}
	}
	return (h[s]!=0);
}
void push(int x){
	for(int i=head[x];i;i=e[i].nxt){
		int v=e[i].to;
		if(e[i].val&&h[x]==h[v]+1){
			int k=min(over[x],e[i].val);
			e[i].val-=k;
			e[i^1].val+=k;
			over[x]-=k;
			over[v]+=k;
			if(v!=s&&v!=t&&!vist[v]){
				vist[v]=1;
				qq.push(v);
			}
			if(!over[x]){
				return;
			}
		}
	}
}
void relable(int x){
	h[x]=1e9;
	for(int i=head[x];i;i=e[i].nxt){
		int v=e[i].to;
		if(e[i].val&&h[x]>h[v]+1){
			h[x]=h[v]+1;
		}
	}
}
long long hlpp(){
	if(!bfs()){
		return 0;
	}
	h[s]=2*n*m+2;
	for(int i=1;i<=2*n*m+2;i++){
		if(h[i]!=1e9){
			gap[h[i]]++;
		}
	}
	for(int i=head[s];i;i=e[i].nxt){
		int v=e[i].to;
		if(e[i].val&&h[v]!=1e9){
			e[i^1].val=e[i].val;
			over[v]=e[i].val;
			e[i].val=0;
			if(v!=s&&v!=t&&!vist[v]){
				vist[v]=1;
				qq.push(v);
			}
		}
	}
	while(!qq.empty()){
		int x=qq.top();
		qq.pop();
		vist[x]=0;
		push(x);
		if(over[x]){
			gap[h[x]]--;
			if(!gap[h[x]]){
				for(int i=1;i<=2*n*m+2;i++){
					if(i!=t&&i!=s&&h[i]<=2*n*m+2&&h[i]>h[x]){
						h[i]=2*n*m+2+1;
					}
				}
			}
			relable(x);
			gap[h[x]]++;
			vist[x]=1;
			qq.push(x);
		}
	}
	return over[t];
}
int main(){
	cin>>n>>m>>r>>c;
	s=2*n*m+1;
	t=2*n*m+2;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>mp[i][j];
			sum+=(mp[i][j]=='.');
		}
	}
	int cx[]={c, c, r,r};
	int cy[]={r,-r,-c,c};
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(mp[i][j]=='.'){
				add(s,(i-1)*m+j,1);
				add((i-1)*m+j+n*m,t,1);
				for(int k=0;k<4;k++){
					int nowx=i+cx[k],nowy=j+cy[k];
					if(nowx>=1&&nowx<=n&&nowy>=1&&nowy<=m&&mp[nowx][nowy]=='.'){
						add((i-1)*m+j,(nowx-1)*m+nowy+n*m,1); 
					}
				}
			}
		}
	}
	cout<<sum-hlpp();
}
```

完结撒花✿✿ヽ(°▽°)ノ✿。

update：

23.12.18：
修改了关于 $\LaTeX$ 公式与汉字之间缺少空格。
