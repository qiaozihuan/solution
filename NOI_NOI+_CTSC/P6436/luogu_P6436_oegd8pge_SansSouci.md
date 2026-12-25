## 前言：

这是本蒟蒻的第一篇紫题解大家点下赞吧，谢谢。这道题目的题意真的太难懂了，还有一些地方没说清楚，其他题解都老了点，让我来写一篇更清晰的题解吧。

## 正题：

### 简化题意：

有两个人从节点 $1$ 出发，分别是小 a 和小 b，小 a 比小 b 先出发 $t$ 秒，小 a 最大移动的距离为 $k$，小 b 至多可以建一条路，条件是这两个点原本到达的路程不超过 $d$ 且经过的节点数不小于 $q$（不算起点和终点），现在小 a 要**最小化** $k$，同时保证他至少到 $l$ 个节点的时间比小 b 到这些节点的时间短且去的过程中他到任意一个节点的时间都要小于小 b。

:::warning[注意]{open}
本题是一棵树，这非常重要。
:::

### 分析：

对于 $1 \sim 15$ 的测试点我们可以直接跑暴力。观察到 $n \le 2.5 \times 10^3$，考虑 $O(n^2 \log n)$ 的做法。

:::info[大体思路]{open}
1. 预处理小 a 从 $1$ 出发到任意点的最短距离，用于判断小 a 是否会被小 b 追上。
2. 预处理小 b 从任意点出发到任意点的最小距离，用于判断是否可以建边。
3. 枚举建的每一条边，求建一条边后，从 $1$ 到任意点的最小距离。
4. 二分 $k$ 求最小的 $k$。
:::

### 思路：

对于小 a 到任意结点的最短时间，我们可以直接 dfs 遍历一遍整棵树求得。这样小 a 就已经求完了。

:::info[当前部分代码]{open}
```cpp
void dfs2(int st,int u,int val,int fa){//val表示距离，st是起点
	dd2[st][u]=val;
	for(auto v:e[u]){
		int vv=v.v,ww=v.p;
		if(vv==fa) continue;
		maxx1[st][vv]=max(maxx1[st][u],ww);//记录下最大的边
		dfs2(st,vv,val+ww,u);
	}
}
```
:::

最后就只剩下了小 b，观察到小 b 可以建边考虑枚举建的边，但是建边有附加条件，考虑 dfs 从每个点开始遍历一次，求每个点之间的最短路，和途经的岛屿数量。

:::info[当前部分代码]{open}
```cpp
void dfs1(int st,int u,int val,int fa,int cnt){
	dd1[st][u]=val;//小b从st出发到u的距离
	sum1[st][u]=cnt-2;//表示u到v中的节点数量
	for(auto v:e[u]){
		int vv=v.v,ww=v.e;
		if(vv==fa) continue;
		dfs1(st,vv,val+ww,u,cnt+1);
	}
}
```
:::

然后我们就可以枚举每一条可以建的边，然后进行更新小 b 到达其他点的最小距离，$best_i$ 表示小 b 从 $1$ 出发到节点 $i$ 的最小距离。最后还要用 $best_i$ 去更新一下周围的点。

:::info[当前部分代码]{open}
```cpp
	for(int i=1;i<=n;i++) best[i]=dd1[1][i];//先把不建边的预处理。 
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(i==j||dd1[i][j]==inf||dd1[i][j]>d||sum1[i][j]<q) continue;//不符合建边条件就跳过
			int nval=dd1[i][j]/2;
			best[j]=min(best[j],dd1[1][i]+nval);//更新
			best[i]=min(best[i],dd1[1][j]+nval);
		}
	}
  //更新周围点
  	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(best[j]==inf) continue;
			best[i]=min(best[i],best[j]+dd1[j][i]);
		}
	}
```
:::

最后就是二分 $k$ 了，由于他中途也不能被捉到，所以采用广度优先搜索，一个不行剩下的直接不用遍历。

:::info[当前部分代码]{open}
```cpp
int check(int k){
	int cnt=0;
	queue<pair<int,int>> st;
	if(maxx1[1]<=k&&dd2[1]<=t+best[1])st.push({1,0}),cnt=1;
	while(!st.empty()){
		pair<int,int> p=st.front(); 
		st.pop();
		int u=p.first,fa=p.second;
		for(auto &ed:e[u]){
			int v=ed.v;
			if(v==fa) continue;//不要重复搜
			if(maxx1[v]<=k&&dd2[v]<=t+best[v]){//k够大且没被抓到了就增加
				cnt++;
				st.push({v,u});
			}
		}
	}
	return cnt;
}
int ll=1,r=(int)1e8,ans1=-1;
	while(ll<=r){
		int mid=(ll+r)/2;
		if(check(mid)>=l) r=mid-1,ans1=mid;
		else ll=mid+1;
	} 
	ans2=check(ans1);
	if(ans1==-1)cout<<"no solution";
	else cout<<ans1<<"\n"<<ans2;
```
:::

:::success[65 分完整代码]{open}
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=3e3+505;
int n,t,d,l,q,inf=LLONG_MAX,vis1[N],ans2,dd1[N][N],dd2[N],sum1[N][N],best[N],maxx1[N],pp;
int read(){
	int x=0,f=1;
	char c=getchar();
	while(c>'9'||c<'0'){if(c=='-')f=-1;c=getchar();}
	while(c<='9'&&c>='0') x=x*10+(c-'0'),c=getchar();
	return x*f;
}
struct edge{
	int v,p,e;
};
vector<edge> e[N]; 
int check(int k){
	int cnt=0;
	queue<pair<int,int>> st;
	if(maxx1[1]<=k&&dd2[1]<=t+best[1])st.push({1,0}),cnt=1;
	while(!st.empty()){
		pair<int,int> p=st.front(); 
		st.pop();
		int u=p.first,fa=p.second;
		for(auto &ed:e[u]){
			int v=ed.v;
			if(v==fa) continue;
			if(maxx1[v]<=k&&dd2[v]<=t+best[v]){
				cnt++;
				st.push({v,u});
			}
		}
	}
	return cnt;
}
void dfs1(int st,int u,int val,int fa,int cnt){
	dd1[st][u]=val;
	sum1[st][u]=cnt-2;
	for(auto v:e[u]){
		int vv=v.v,ww=v.e;
		if(vv==fa) continue;
		dfs1(st,vv,val+ww,u,cnt+1);
	}
}
void dfs2(int u,int val,int fa){
	dd2[u]=val;
	for(auto v:e[u]){
		int vv=v.v,ww=v.p;
		if(vv==fa) continue;
		maxx1[vv]=max(maxx1[u],ww);
		dfs2(vv,val+ww,u);
	}
}
signed main(){
	n=read(),t=read(),d=read(),l=read(),q=read();
	//n岛屿数量，t：b出发的时间
	//d建立的范围， l赢的数量
	//q建立的数量 
	for(int i=1;i<n;i++){
		int u,v,p,ee;
		u=read(),v=read(),p=read(),ee=read();
		e[u].push_back({v,p,ee});
		e[v].push_back({u,p,ee});
	}
//	dij1();
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			dd1[i][j]=inf;
		}
	}
	for(int i=1;i<=n;i++) dfs1(i,i,0,0,1);
	dfs2(1,0,1);
	for(int i=1;i<=n;i++) best[i]=dd1[1][i]; 
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(i==j||dd1[i][j]==inf||dd1[i][j]>d||sum1[i][j]<q) continue;
			int nval=dd1[i][j]/2;
			best[j]=min(best[j],dd1[1][i]+nval);
			best[i]=min(best[i],dd1[1][j]+nval);
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(best[j]==inf) continue;
			best[i]=min(best[i],best[j]+dd1[j][i]);
		}
	}
	int ll=1,r=(int)1e8,ans1=-1;
	while(ll<=r){
		int mid=(ll+r)/2;
		if(check(mid)>=l) r=mid-1,ans1=mid;
		else ll=mid+1;
	} 
	ans2=check(ans1);
	if(ans1==-1)cout<<"no solution";
	else cout<<ans1<<"\n"<<ans2;
	return 0;
} 
```
:::

---

### 优化：

我们该如何优化呢？发现前面求小 b 的路程的空间复杂度是 $O(n^2)$，对于后面的测试点是过不去的，观察到是一棵树，那么两点之间的路径就只有一条，可以直接求最近公共祖先，用一维数组代替二维数组。\
那么现在的距离为：$\operatorname{dis}(u,v)=dd2_u+dd2_v-dd2_{\operatorname{lca}(u,v)}$

:::info[当前部分代码]{open}
```cpp
void dfs(int u,int fa,int de,int dp,int mx){//de小b的路程，dp小a的路程，mx记录最大边
	dep[u]=dep[fa]+1;
	f[u][0]=fa;
	for(int i=1;i<14;i++) f[u][i]=f[f[u][i-1]][i-1];
	dd1[u]=de,dd2[u]=dp,maxx1[u]=mx;
	for(auto &ed:e[u]){
		if(ed.v==fa) continue;
		dfs(ed.v,u,de+ed.e,dp+ed.p,max(mx,ed.p));
	}
}
//lca的板子
int lca(int u,int v){
	if(dep[u]<dep[v]) swap(u,v);
	int diff=dep[u]-dep[v];
	for(int i=0;i<14;i++) if((diff>>i)&1) u=f[u][i];
	if(u==v) return u;
	for(int i=13;i>=0;i--){
		if(f[u][i]!=f[v][i])u=f[u][i],v=f[v][i];
	}
	return f[u][0];
}
```
:::

而 $best_i$ 则可以用分层图进行优化，$ed_i$ 表示从 $1$ 到 $i$ 小 b 走的最短距离。

:::info[当前部分代码]{open}
```cpp
//基础分层图
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			int lc=lca(i,j);
			int dis=dd1[i]+dd1[j]-2*dd1[lc],num=dep[i]+dep[j]-2*dep[lc]-1;
			if(dis>d||num<q) continue;
			int nval=dis/2;
			g[i].push_back({j+n,nval});
			g[j].push_back({i+n,nval});
		}
		ed[i]=ed[i+n]=inf;
	}
	queue<int> qq;
	ed[1]=0,qq.push(1),vis[1]=1;
	while(!qq.empty()){
		int u=qq.front();
		qq.pop(),vis[u]=0;
		for(auto &v:g[u]){
			if(ed[v.v]>ed[u]+v.w){
				ed[v.v]=ed[u]+v.w;
				if(!vis[v.v])vis[v.v]=1,qq.push(v.v);
			}
		}
	}
	for(int i=1;i<=n;i++) best[i]=min(ed[i],ed[i+n]);
```
:::

:::success[85 分代码]{open}
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=7505;
const int inf=LLONG_MAX/2;
int n,t,d,l,q,ans2,dep[N],f[N][14],dd1[N],dd2[N],maxx1[N],best[N],vis[2*N],ed[2*N];
struct edge{int v,p,e;};
struct fe{
	int v,w;
};
vector<edge> e[N];
vector<fe> g[N<<1];
int read(){
	int x=0,f=1;char c=getchar();
	while(c>'9'||c<'0'){if(c=='-')f=-1;c=getchar();}
	while(c<='9'&&c>='0') x=x*10+(c-'0'),c=getchar();
	return x*f;
}
void dfs(int u,int fa,int de,int dp,int mx){
	dep[u]=dep[fa]+1;
	f[u][0]=fa;
	for(int i=1;i<14;i++) f[u][i]=f[f[u][i-1]][i-1];
	dd1[u]=de,dd2[u]=dp,maxx1[u]=mx;
	for(auto &ed:e[u]){
		if(ed.v==fa) continue;
		dfs(ed.v,u,de+ed.e,dp+ed.p,max(mx,ed.p));
	}
}
int lca(int u,int v){
	if(dep[u]<dep[v]) swap(u,v);
	int diff=dep[u]-dep[v];
	for(int i=0;i<14;i++) if((diff>>i)&1) u=f[u][i];
	if(u==v) return u;
	for(int i=13;i>=0;i--){
		if(f[u][i]!=f[v][i])u=f[u][i],v=f[v][i];
	}
	return f[u][0];
}
int check(int k){
    queue<pair<int,int>> st;
	int cnt=0;
	if(maxx1[1]<=k&&dd2[1]<=t+best[1])st.push({1,0}),cnt=1;
	while(!st.empty()){
		pair<int,int> p=st.front(); 
		st.pop();
		int u=p.first,fa=p.second;
		for(auto &ed:e[u]){
			int v=ed.v;
			if(v==fa) continue;
			if(maxx1[v]<=k&&dd2[v]<=t+best[v]){
				cnt++;
				st.push({v,u});
			}
		}
	}
	return cnt;
}
signed main(){
	n=read();t=read();d=read();l=read();q=read();
	for(int i=1;i<n;i++){
		int u=read(),v=read(),p=read(),ee=read();
		e[u].push_back({v,p,ee});
		e[v].push_back({u,p,ee});
		g[u].push_back({v,ee});
		g[v].push_back({u,ee});
		g[u+n].push_back({v+n,ee});
		g[v+n].push_back({u+n,ee});
	}
	dfs(1,0,0,0,0);
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			int lc=lca(i,j);
			int dis=dd1[i]+dd1[j]-2*dd1[lc],num=dep[i]+dep[j]-2*dep[lc]-1;
			if(dis>d||num<q) continue;
			int nval=dis/2;
			g[i].push_back({j+n,nval});
			g[j].push_back({i+n,nval});
		}
		ed[i]=ed[i+n]=inf;
	}
	queue<int> qq;
	ed[1]=0,qq.push(1),vis[1]=1;
	while(!qq.empty()){
		int u=qq.front();
		qq.pop(),vis[u]=0;
		for(auto &v:g[u]){
			if(ed[v.v]>ed[u]+v.w){
				ed[v.v]=ed[u]+v.w;
				if(!vis[v.v])vis[v.v]=1,qq.push(v.v);
			}
		}
	}
	for(int i=1;i<=n;i++) best[i]=min(ed[i],ed[i+n]);
	int ll=0,r=(int)1e8,ans1=-1;
	while(ll<=r){
		int mid=(ll+r)/2;
		if(check(mid)>=l) r=mid-1,ans1=mid;
		else ll=mid+1;
	}
	ans2=check(ans1);
	if(ans1==-1) cout<<"no solution";
	else cout<<ans1<<"\n"<<ans2;
	return 0;
}
```
:::

### 常数优化：

**前置知识：局部的定义也要时间！！！**\
所以只需要把 `check` 函数中局部的队列 `st` 放到外面，变成全局就满分了。虽然 `check` 只用了 $17$ 次但就是卡你。

:::warning[警示后人]{open}
求最近公共祖先每次循环只能到 $13$！。
:::

:::success[AC 代码]{open}
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=7505;
const int inf=LLONG_MAX/2;
int n,t,d,l,q,ans2,dep[N],f[N][14],dd1[N],dd2[N],maxx1[N],best[N],vis[2*N],ed[2*N];
struct edge{int v,p,e;};
struct fe{
	int v,w;
};
vector<edge> e[N];
vector<fe> g[N<<1];
int read(){
	int x=0,f=1;char c=getchar();
	while(c>'9'||c<'0'){if(c=='-')f=-1;c=getchar();}
	while(c<='9'&&c>='0') x=x*10+(c-'0'),c=getchar();
	return x*f;
}
void dfs(int u,int fa,int de,int dp,int mx){
	dep[u]=dep[fa]+1;
	f[u][0]=fa;
	for(int i=1;i<14;i++) f[u][i]=f[f[u][i-1]][i-1];
	dd1[u]=de,dd2[u]=dp,maxx1[u]=mx;
	for(auto &ed:e[u]){
		if(ed.v==fa) continue;
		dfs(ed.v,u,de+ed.e,dp+ed.p,max(mx,ed.p));
	}
}
int lca(int u,int v){
	if(dep[u]<dep[v]) swap(u,v);
	int diff=dep[u]-dep[v];
	for(int i=0;i<14;i++) if((diff>>i)&1) u=f[u][i];
	if(u==v) return u;
	for(int i=13;i>=0;i--){
		if(f[u][i]!=f[v][i])u=f[u][i],v=f[v][i];
	}
	return f[u][0];
}
queue<pair<int,int>> st;
int check(int k){
	int cnt=0;
	if(maxx1[1]<=k&&dd2[1]<=t+best[1])st.push({1,0}),cnt=1;
	while(!st.empty()){
		pair<int,int> p=st.front(); 
		st.pop();
		int u=p.first,fa=p.second;
		for(auto &ed:e[u]){
			int v=ed.v;
			if(v==fa) continue;
			if(maxx1[v]<=k&&dd2[v]<=t+best[v]){
				cnt++;
				st.push({v,u});
			}
		}
	}
	return cnt;
}
signed main(){
	n=read();t=read();d=read();l=read();q=read();
	for(int i=1;i<n;i++){
		int u=read(),v=read(),p=read(),ee=read();
		e[u].push_back({v,p,ee});
		e[v].push_back({u,p,ee});
		g[u].push_back({v,ee});
		g[v].push_back({u,ee});
		g[u+n].push_back({v+n,ee});
		g[v+n].push_back({u+n,ee});
	}
	dfs(1,0,0,0,0);
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			int lc=lca(i,j);
			int dis=dd1[i]+dd1[j]-2*dd1[lc],num=dep[i]+dep[j]-2*dep[lc]-1;
			if(dis>d||num<q) continue;
			int nval=dis/2;
			g[i].push_back({j+n,nval});
			g[j].push_back({i+n,nval});
		}
		ed[i]=ed[i+n]=inf;
	}
	queue<int> qq;
	ed[1]=0,qq.push(1),vis[1]=1;
	while(!qq.empty()){
		int u=qq.front();
		qq.pop(),vis[u]=0;
		for(auto &v:g[u]){
			if(ed[v.v]>ed[u]+v.w){
				ed[v.v]=ed[u]+v.w;
				if(!vis[v.v])vis[v.v]=1,qq.push(v.v);
			}
		}
	}
	for(int i=1;i<=n;i++) best[i]=min(ed[i],ed[i+n]);
	int ll=0,r=(int)1e8,ans1=-1;
	while(ll<=r){
		int mid=(ll+r)/2;
		if(check(mid)>=l) r=mid-1,ans1=mid;
		else ll=mid+1;
	}
	ans2=check(ans1);
	if(ans1==-1) cout<<"no solution";
	else cout<<ans1<<"\n"<<ans2;
	return 0;
}
```
:::
