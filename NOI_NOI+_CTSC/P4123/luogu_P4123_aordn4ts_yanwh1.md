在做本题之前建议先去做 [P4214 [CERC2015] Juice Junctions](https://www.luogu.com.cn/problem/P4214)。

在会做这道题之前，需要学会前置芝士：最小割树！

# 最小割树
您是否经常因为要求多次最小割而烦恼？您是否因为多次求最小割而导致超时？它来啦，它来啦！最小割树，让您不再惧怕网络流，从此走上 OI 巅峰！

这个算法十分神奇（~~因为我现在也没弄清它的原理~~），因为它可以将求图中两点最小割改为求树上两点最小割，复杂度骤减，那这么牛的算法应该怎么写呢？
## 建树
最小割树建树的过程其实就是分治。首先任意选取两个点 $a$ 和 $b$，然后跑这两个点的最小割。跑完之后可以发现图中的点要么与 $a$ 相连，要么与 $b$ 相连，于是我们把这些点分成两个集合，分治下去重复以上操作（注意，每次跑最小割都是在原图上跑）。
## 查询
查询操作相对比较简单。因为我们已经将图转换为一棵树，所以我们只需要在树上做最小割。于是我们只需搜索一遍树便能找到两点的最小割。
# 思路解析
就算学会最小割树后暴力求最小割也是会超时的，于是我们可以思考：是否可以以此搜索查多个点呢？答案是可行的。每次我们以图上任意一点开始搜索，查找图上其它点与它的最小割，于是查询操作就变成 $O(n \times m)$。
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
}const int N=855,M=8505,inf=INT_MAX;
int head[M],to[M<<1],nxt[M<<1],w[M<<1],cnt=1,n,m,s,t,ans;map<int,int>mp; 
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
}inline void query(int u,int f,int mx,int mn){
	for(rint i=0;i<qwe[u].size();i++){
		int v=qwe[u][i].v,w=qwe[u][i].w;
		if(f==v)continue;
		if(v<mx){
			if(!mp[min(mn,w)]){
				mp[min(mn,w)]=1;
				ans++;
			}
		}query(v,u,mx,min(mn,w));
	}
}
signed main(){
	n=read(),m=read();
	for(rint i=1;i<=n;i++)rs[i]=i;
	for(rint i=1;i<=m;i++){
		int u=read(),v=read(),e=read();
		add(u,v,e),add(v,u,e);
	}build(1,n);
	for(rint i=2;i<=n;i++)
		query(i,0,i,inf);
	write(ans);
	return 0;
}
```
