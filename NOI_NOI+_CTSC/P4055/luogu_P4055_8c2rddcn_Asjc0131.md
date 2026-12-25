# P4055 [JSOI2009] 游戏 题解

[题目传送门](https://www.luogu.com.cn/problem/P4055)

## 题目大意

给定一个存在障碍的方格棋盘，先手先将一个棋子放在某个位置，之后后手和先手轮流走（相邻格子），不能重复走，直到某人走不了时他就输了，求先手放在哪些位置可以使他必胜？

## 解法

首先，像这种**走方格**的问题，一般来说可以黑白染色。这是因为染色后我们会发现：**每走一步都会改变所在格的颜色**。从图论的角度来看，我们把棋盘格转换成了**二分图**，黑白格是两侧的节点，相邻关系则是图上的连边。

然后要注意，原题中的先手，在走路的环节其实是后手，下面的描述都将从后手胜的角度来探讨。

原题中说到的二人博弈问题，一个简单的思路是：给相邻的黑白格尽量两两匹配，然后找一个**没有匹配点的**点做起始点，这样无论先手走到哪里，后手都可以**走到它的匹配点**，这样到最后一定是先手赢。

例如下面这张二分图：

![](https://cdn.luogu.com.cn/upload/image_hosting/vubkajtf.png)

容易找到一个最大匹配：

![](https://cdn.luogu.com.cn/upload/image_hosting/81anxvb3.png)

此时，以未被匹配的 $3$ 号点为起点，无论怎么走，都只能走到有色点（否则就不是最大匹配了）。例如，先手走到 $7$ 号蓝色点，后手就去蓝色的对应点 $2$ 号，先手走到 $6$ 号绿色点，后手就去绿色的对应点 $4$ 号，此时，先手无路可走。

所以，$3$ 就是答案之一。

为什么是之一呢？因为上图还有一种匹配方式：
![](https://cdn.luogu.com.cn/upload/image_hosting/9rvzope8.png)

所以，$1$ 号点也是必胜点。

所以，必胜点的充要条件是：在一个二分图上，该点不一定在最大匹配上。

但是，无论是是匈牙利还是 Dinic 求二分图最大匹配，都不能枚举全部匹配，算出所有答案（超时）。

此时，有一个性质：（下记一个匹配上的某点 $u$ 的对应点为 $match[u]$）

+ 若 $u$ 不在最大匹配上（答案点），则对于任何 $u$ 的有连边点 $v$，$match[v]$ 也可以不在最大匹配上。

这也很好理解——让 $v$ 换一个点匹配就行了。

于是乎，我们可以通过 dfs 或 bfs 的方式，在一个最大匹配的基础上，求出所有答案点。

时间复杂度方面，虽然原图有 $10000$ 个点，但是 Dinic 在二分图这种有分层的图上表现非常出色，足以通过这道题。

## 代码

```cpp
#include<bits/stdc++.h>
#define N0 110
#define N 10010
#define E 100010
#define inf (1ll<<45)
using namespace std;
typedef long long ll;
ll n,m,s,t,nE,nV,hd[N];
char ch[N0][N0];
ll id(ll x,ll y){
	return y+(x-1)*m;
}
struct edge{
	ll to,w,nxt,frm;
}e[E];
void add(ll u,ll v,ll w){
	e[++nE]=(edge){v,w,hd[u],u};
	hd[u]=nE;
}
ll dx[5]={0,0,-1,1,0};
ll dy[5]={0,-1,0,0,1};
ll lev[N],cur[N],to[N];
bool ok[N],fl;
bool bfs(){
	fill(lev,lev+nV+1,0);
	queue<ll> q;
	q.push(s);lev[s]=1;
	while(!q.empty()){
		ll u=q.front();q.pop();
		for(int i=hd[u];i;i=e[i].nxt){
			ll v=e[i].to;
			if(lev[v]||!e[i].w)
				continue;
			q.push(v);
			lev[v]=lev[u]+1;
		}
	}return lev[t];
}
ll dfs(ll u,ll flow){
	if(u==t) return flow;
	ll sum=0;
	for(int i=cur[u];i;i=e[i].nxt){
		cur[u]=i;
		ll v=e[i].to;
		if(lev[v]!=lev[u]+1||!e[i].w)
			continue;
		ll dt=dfs(v,min(e[i].w,flow));
		sum+=dt;flow-=dt;
		e[i].w-=dt;e[i^1].w+=dt; 
	}return sum;
}
void Dinic(){
	ll maxflow=0;
	while(bfs()){
		for(int u=1;u<=nV;++u)
			cur[u]=hd[u];
		maxflow+=dfs(s,inf);
	}
}
// ok[] 代表某个点是不是答案点。
void find(ll u){  //通过 dfs 寻找所有答案点。
	for(int i=hd[u];i;i=e[i].nxt){
		ll v=e[i].to;
		if(v>=s) continue;
		if(ok[to[v]]) continue;
		ok[to[v]]=true;find(to[v]);
	}
}
queue<ll> q;
int main(){nE=1;
	ios::sync_with_stdio(false);
	cin.tie(NULL);cout.tie(NULL);
	cin>>n>>m;
	for(int i=1;i<=n;++i)
		for(int j=1;j<=m;++j)
			cin>>ch[i][j];
	s=n*m+1,t=n*m+2,nV=t;
    //建图。
	for(int i=1;i<=n;++i)
		for(int j=1;j<=m;++j){
			if(ch[i][j]=='#')
				continue;
			if((i+j)%2==1){
				add(id(i,j),t,1);
				add(t,id(i,j),0);
				continue;
			}
			add(id(i,j),s,0);
			add(s,id(i,j),1);
			for(int k=1;k<=4;++k){
				ll nx=i+dx[k],ny=j+dy[k];
				if(nx<1||ny<1||nx>n||ny>m)
					continue;
				if(ch[nx][ny]=='#')
					continue;
				add(id(i,j),id(nx,ny),1);
				add(id(nx,ny),id(i,j),0);
			}
		}
    Dinic();
	for(int i=hd[s];i;i=e[i].nxt){
		ll v=e[i].to,w=e[i].w;
		if(w) ok[v]=fl=true,q.push(v);
	}// 判断哪些点不在匹配上。
	for(int i=hd[t];i;i=e[i].nxt){
		ll v=e[i].to,w=e[i].w;
		if(!w) ok[v]=fl=true,q.push(v);
	}
	for(int i=2;i<=nE;i+=2){
		ll u=e[i].frm,v=e[i].to;
		if(u>=s||v>=s) continue;
		if(!e[i].w) to[u]=v,to[v]=u;
	}// 计算 match[] (代码里是 to[])
	while(!q.empty()){
		ll u=q.front();
		q.pop();find(u);
	}//比较抽象的写法，也可以先求 to[],这样就不用存了再 find.
	if(!fl) cout<<"LOSE";
	else{
		cout<<"WIN\n";//输出答案。
		for(int i=1;i<=n;++i)
			for(int j=1;j<=m;++j)
				if(ok[id(i,j)])
					cout<<i<<" "<<j<<"\n"; 
	}
	return 0;
}
```
