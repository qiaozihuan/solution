大致题意：给定一张左右均有 $n$ 个节点的二分图，求问可以添加多少种边使最大匹配数增加。

本题显而易见与二分图有关，但朴素的匈牙利算法的时间复杂度为 $O(n^3)$，所以考虑使用 dinic 解决本题。

有一种好想的做法就是枚举边，判断其是否能使最大匹配数增加。

容易想到，在跑完一次最大匹配后，应当在残量网络上进行判断，如果源点 $s$ 还能到点 $u$，且 $v$ 能够到达汇点 $t$，则 $u$ 与 $v$ 之间可以连边。具体实现用深搜找左右图的对应点即可，答案即为左右图这样的点的积。

具体代码如下：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int inf=2e9;
int n,m,s,t,T,ans[2],d[600010],tot=1,now[600010],h[600010],ans1,vis[600010]; 
struct node{
	int to,nxt,val;
}e[600010];
void add(int u,int v,int w) {
	e[++tot].to=v,e[tot].val=w,e[tot].nxt=h[u],h[u]=tot;
	e[++tot].to=u,e[tot].val=0,e[tot].nxt=h[v],h[v]=tot;
}
int bfs(){
	for(int i=s;i<=t;i++) d[i]=inf;
	queue<int>q;
	q.push(s);
	d[s]=0,now[s]=h[s];
	while(q.size()){
		int x=q.front();q.pop();
		for(int i=h[x];i;i=e[i].nxt){
			int v=e[i].to;
			if(e[i].val>0&&d[v]==inf){
				q.push(v),now[v]=h[v],d[v]=d[x]+1;
				if(v==t) return 1;
			}
		}
	}
	return 0;
}
int dfs(int x,int sum){
	if(x==t||!sum) return sum;
	int k,res=0;
	for(int i=now[x];i&&sum;i=e[i].nxt){
		now[x]=i;
		int v=e[i].to;
		if(e[i].val>0&&(d[v]==d[x]+1)){
			k=dfs(v,min(sum,e[i].val));
			if(k==0) d[v]=inf;
			e[i].val-=k,e[i^1].val+=k;
			res+=k,sum-=k;
		}
	}
	return res;
}//dinic模板 
void find(int u,int co){
	//co为1时，表示左图，反之为右图。 
    ans[co]+=co?(u<=n):(u>n);
    vis[u]=1;
    for(int i=h[u];i;i=e[i].nxt){
        int v=e[i].to;
        if(vis[v]||e[i].val!=co) continue;
        find(v,co);
    }
}//找点 
void init(){
	ans1=0,tot=1;
	for(int i=s;i<=t;i++) h[i]=now[i]=vis[i]=0;
	ans[0]=ans[1]=0;
}//清空 
signed main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>T;
	while(T--){
		init();
		cin>>n>>m,s=0,t=2*n+1;
		for(int i=1,u,v;i<=m;i++) cin>>u>>v,add(u,v+n,1);
		for(int i=1;i<=n;i++) add(s,i,1),add(i+n,t,1);//建立二分图 
		while(bfs()) ans1+=dfs(s,inf);//求最大匹配（最大流） 
		find(s,1),find(t,0);//找左右图的点 
		cout<<(ans[0]-1)*(ans[1]-1)<<'\n';//去掉源点、汇点 
	}
	return 0;
}
```
