做完这道题后，我发誓从今往后一定认真看题面。
# 题面转换
给你一张图，要求回答 $q$ 个询问：图中有多少个点对的最小割小于等于 $x$。

# 思路解析
如果你学过最小割树的话，这道题应该十分简单。

看到数据范围，可以发现，建完最小割树后可以直接查整张图的所有点对的最小割，判断一下就做完了。

温馨提示：在两组测试数据之间需要输出一行空行。~~我就是因为这个浪费了几个小时~~。
# 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rint register int
#define int long long
inline int read(){
    int f=0,t=0;
    char c=getchar();
    while(!isdigit(c)) t|=(c=='-'),c=getchar();
    while(isdigit(c)) f=(f<<3)+(f<<1)+c-48,c=getchar();
    return t?-f:f;
}inline void write(int x) {
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar('0'+x%10);
}const int N=155,M=3005,inf=LONG_LONG_MAX;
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
}int ans; 
inline void query(int u,int f,int mx,int mn,int qr){
	for(rint i=0;i<qwe[u].size();i++){
		int v=qwe[u][i].v,w=qwe[u][i].w;
		if(f==v)continue;
		if(v<mx&&min(mn,w)<=qr)ans++;
		query(v,u,mx,min(mn,w),qr);
	}
}
signed main(){
	int T=read();
	while(T--){
		n=read(),m=read();
		for(rint i=1;i<=n;i++)rs[i]=i;
		for(rint i=1;i<=m;i++){
			int u=read(),v=read(),e=read();
			add(u,v,e),add(v,u,e);
		}build(1,n);
		int q=read();
		while(q--){
			ans=0;int qr=read();
			for(rint i=2;i<=n;i++)
				query(i,0,i,inf,qr);
			write(ans),puts("");
		}for(rint i=1;i<=n;i++)head[i]=0;
		cnt=1;for(rint i=1;i<=n;i++)qwe[i].clear();
		puts("");
	}
	return 0;
}
```
