之前在打网络流题目时并不会最小割树，学完后来打篇正解。
# 形式化题目
给一张无向图，要求你计算出图中任意两点 $a,b (a<b)$ 的最大流之和。
# 思路
## 思路一：我会网络流！
网络流大家应该都会吧，如果暴力地用网络流一个个去查的话，将会喜提 30pts。
## 思路二：我会最小割树！
相信大家都会打最小割树吧（不会的出门左转去打一下 [P4897 【模板】最小割树（Gomory-Hu Tree）](https://www.luogu.com.cn/problem/P4897)）。

这里简单讲解一下，最小割树就是将一张图改为树，图上每两个点的最小割就是树上两个点的最小割。

于是我们将在图上做网络流变成了在树上做网络流，复杂度骤减。于是我们还是喜提 30pts。
## 思路三：我会最小割树加优化！
我们每次只搜两个点的网络流就要搜索整棵树，实在是太浪费了，于是我们转换为每一次查询会查出所有小于该点的点最小割之和，于是最终复杂度为 $O(n \times m)$。
# 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rint register int
inline int read(){
    int f=0,t=0;
    char c=getchar();
    while(!isdigit(c)) t|=(c=='-'),c=getchar();
    while(isdigit(c)) f=(f<<3)+(f<<1)+c-48,c=getchar();
    return t?-f:f;
}inline void write(long long x) {
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar('0'+x%10);
}const int N=3005,M=4505,inf=INT_MAX;
int head[M],to[M<<1],nxt[M<<1],w[M<<1],cnt=1,n,m,s,t;
inline void add(int u,int v,int vl){nxt[++cnt]=head[u],to[cnt]=v,w[cnt]=vl,head[u]=cnt;}
int dis[N],now[N],rs[N],rs1[N],rs2[N];
queue<pair<int,int>>qe;
struct edge{int v,w;};
vector<edge>qwe[N];
inline int bfs(){
	for(rint i=1;i<=n;i++)dis[i]=inf;
	queue<int>q;q.push(s),dis[s]=0,now[s]=head[s];
	while(!q.empty()){
		int u=q.front();q.pop();
		for(rint i=head[u];i;i=nxt[i]){
			int v=to[i],vl=w[i];
			if(vl&&dis[v]==inf){
				q.push(v);
				dis[v]=dis[u]+1;
				now[v]=head[v];
				if(v==t)return 1;
			}
		}
	}return 0;
}inline int dfs(int u=s,int mn=inf){
	if(u==t||!mn)return mn;
	int k,res=0;
	for(rint i=now[u];i;i=nxt[i]){
		now[u]=i;int v=to[i],vl=w[i];
		if(vl&&dis[v]==dis[u]+1){
			k=dfs(v,min(vl,mn));
			if(!k)dis[v]=inf;
			w[i]-=k,w[i^1]+=k;
			qe.push(make_pair(i,k));
			res+=k,mn-=k;
			if(!mn)break;
		}
	}return res;
}inline int dinic(int u,int v){
	s=u,t=v;int ans=0;
	while(bfs())ans+=dfs();
	while(!qe.empty()){
		pair<int,int> res=qe.front();qe.pop();
		w[res.first]+=res.second;
		w[res.first^1]-=res.second;
	}return ans;
}inline void build(int l,int r){
	int m1=0,m2=0;
	if(l==r)return;
	int ans=dinic(rs[l],rs[l+1]);
	qwe[rs[l]].push_back({rs[l+1],ans});
	qwe[rs[l+1]].push_back({rs[l],ans});
	for(rint i=l;i<=r;i++){
		if(dis[rs[i]]!=inf)rs1[++m1]=rs[i];
		else rs2[++m2]=rs[i];
	}for(rint i=1;i<=m1;i++)rs[i+l-1]=rs1[i];
	for(rint i=1;i<=m2;i++)rs[i+l+m1-1]=rs2[i];
	build(l,l+m1-1),build(l+m1,r);
}inline int query(int u,int f,int mx,int mn){
	int sum=0;
	for(rint i=0;i<qwe[u].size();i++){
		int v=qwe[u][i].v,w=qwe[u][i].w;
		if(f==v)continue;
		if(v<mx)sum+=min(mn,w);
		sum+=query(v,u,mx,min(mn,w));
	}return sum;
}
signed main(){
	n=read(),m=read();
	for(rint i=1;i<=n;i++)rs[i]=i;
	for(rint i=1;i<=m;i++){
		int u=read(),v=read();
		add(u,v,1),add(v,u,1);
	}build(1,n);int ans=0;
	for(rint i=2;i<=n;i++)
		ans+=query(i,0,i,inf);
	write(ans);
	return 0;
}
```
