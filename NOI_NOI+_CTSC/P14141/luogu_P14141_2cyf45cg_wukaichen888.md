简单题，类似 trick 可见于 [link](https://www.luogu.com.cn/problem/AT_joisc2020_q)，区别于本题不需要数据结构优化建图。

首先考虑，某时间点某门炮的有效轰击范围为一条斜线，斜线相互独立，共 $O(k(n+m))$ 条。

等价选一些斜线阻碍掉敌人。

![](https://cdn.luogu.com.cn/upload/image_hosting/fv6llpj8.png)

（红线表示选取斜线，敌人从左上角走到右下角）

观察到你从左下角到右上角依次选斜线拦截，每条斜线左下角点在上一条斜线右上角点的左下角即可拦截住敌人。

这是一个最短路的形式。钦定向左、向下代价为 $0$，可以从斜线左下端跳到右上端，花费题面中的代价。求左、下边界到右、上边界的最短路即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=1005,inf=1e18;
int n,m,q,S,T;
ll dis[N*N];int vis[N*N],fr1[N*N],fr2[N*N],fr3[N*N];
int ans[N][N*2];
priority_queue<pair<int,int> >que;
inline int yyz(int x,int y){return x*(m+2)+y;}
struct edge{int to;ll w;int id,tim;};vector<edge>v[N*N];
inline void link(int x,int y,ll w,int id,int tim){v[x].push_back(edge{y,w,id,tim});}
signed main(){
	scanf("%d%d%d",&n,&m,&q);
	for(int i=1,l1,r1,l2,r2,x1,y1,x2,y2,w;i<=q;i++){
		scanf("%d%d%d%d",&l1,&l2,&r1,&r2);
		w=(r1-l1+1)*(r2-l2+1);
		for(int j=l1+l2;j<=r1+r2;j++){
			x1=max(l1,j-r2); y1=j-x1;
			y2=max(l2,j-r1); x2=j-y2;
			if((x1==1)&&(y1==1)&&(x2==1)&&(y2==1)) continue;
			if((x1==n)&&(y1==m)&&(x2==n)&&(y2==m)) continue; 
			link(yyz(x2,y2),yyz(x1-1,y1+1),w,i,j-2);
		}
	}
	S=(n+2)*(m+2)+1; T=(n+2)*(m+2)+2; for(ll i=1;i<=T;i++) dis[i]=inf;
	for(ll i=0;i<=n;i++)
		for(ll j=1;j<=m+1;j++)
			if((i==0)||(j==m+1)) link(yyz(i,j),T,0,0,0);
	for(ll i=1;i<=n;i++)
		for(ll j=1;j<=m;j++)
			if((i==n)||(j==1)) link(S,yyz(i,j),0,0,0);
	for(ll i=1;i<=n;i++)
		for(ll j=1;j<=m;j++)
			link(yyz(i,j),yyz(i,j-1),0,0,0),
			link(yyz(i,j),yyz(i+1,j),0,0,0);

	memset(dis,0x3f3f3f3f3f3f3f3f,sizeof dis);
	que.push(make_pair(0,S));dis[S]=0;
	while(!que.empty()){
		int u=que.top().second; que.pop();
		if(vis[u]) continue; vis[u]=1;
		for(edge e:v[u])
			if(dis[e.to]>dis[u]+e.w){
				dis[e.to]=dis[u]+e.w;
				fr1[e.to]=u;
				fr2[e.to]=e.id;
				fr3[e.to]=e.tim;
				que.push(make_pair(-dis[e.to],e.to));
			}
	}
	if(dis[T]>=inf) return puts("Impossible!"),0;
	for(int i=T;i!=S;i=fr1[i]) ans[fr2[i]][fr3[i]]=1;
	printf("%lld\n",dis[T]);
	for(int i=1;i<=q;i++){
		for(int j=1;j<=n+m-2;j++)
			printf("%d ",ans[i][j]);
		puts("");
	}
	return 0;
}

```
