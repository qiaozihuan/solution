梦到啥写啥。

题意转化为，计数 $(u,v)$ 点对，使得添加 $(u,v)$ 后原图最大匹配数增大。

二分图的话，可以先对原图跑求完最大匹配后的情况，考虑匈牙利和网络流的话，网络流最起码你可以直到有一个残量网络，匈牙利的话会有些难做。

残量网络提示我们，只需保证能在残量网络上从起点 $s$ 走到终点 $t$，就能使答案增大。

这个东西是好处理的。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int inf=1e9;
int n,m;
int T;
int s,t;


struct node{
	int nex,to,val;
}e[800005];
int tot;
int he[200005];
int dis[200005];
int now[200005];

inline void add(int x,int y,int w){
	e[++tot].nex=he[x];
	e[tot].to=y;
	e[tot].val=w;
	he[x]=tot;
	return;
}

inline int bfs(){
	for (int i=1;i<=t;i++){
		dis[i]=inf;
	}
	dis[s]=0;
	queue<int>q;
	q.push(s);
	while (q.size()){
		int x=q.front();
		q.pop();
		now[x]=he[x];
		for (int i=he[x];i;i=e[i].nex){
			int v=e[i].to;
			int w=e[i].val;
			if (w && dis[v]==inf){
				dis[v]=dis[x]+1;
				q.push(v);
			}
		}	
	}
	return dis[t]!=inf;
}
inline int dfs(int x,int sum){
	int res=0;
	if (x==t){
		return sum;
	}
	for (int i=now[x];i && sum;i=e[i].nex){
		int v=e[i].to;
		int w=e[i].val;
		now[x]=i;
		if (dis[v]==dis[x]+1 && w){
			int k=dfs(v,min(sum,w));
			if (!k){
				dis[v]=inf;
			}
			e[i].val-=k;
			e[i^1].val+=k;
			sum-=k;
			res+=k;
		}
	}
	return res;
}


inline int dinic(){
	int res=0;
	while (bfs()){
		int rr=dfs(s,inf);
		while (rr){
			res+=rr;
			rr=dfs(s,inf);
		}
	}
	return res;
}

int ca,cb;
int vis[200005];
inline void clear(){
	ca=0;
	cb=0;
	for (int i=1;i<=t;i++){
		he[i]=0;
	}
	tot=1;
	return;
}

inline void dfsa(int x){
	vis[x]=1;
	if (1<=x && x<=n){
		ca++;
	}
	for (int i=he[x];i;i=e[i].nex){
		int v=e[i].to;
		if (e[i].val && !vis[v]){
			dfsa(v);
		}
	}
	return;
}

inline void dfsb(int x){
	vis[x]=1;
	if (n+1<=x && x<=n+n){
		cb++;
	}
	for (int i=he[x];i;i=e[i].nex){
		int v=e[i].to;
		if (e[i^1].val && !vis[v]){
			dfsb(v);
		}
	}
	return;
}

inline void solve(){
	clear();
	cin>>n>>m;
	s=2*n+1;
	t=2*n+2;
	for (int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		add(x,y+n,1);
		add(y+n,x,0);
	}	
	for (int i=1;i<=n;i++){
		add(s,i,1);
		add(i,s,0);
		add(i+n,t,1);
		add(t,i+n,0);
	}
	int ans=dinic();
	if (ans==n){
		cout<<"0\n";
		return;
	}
	for (int i=1;i<=t;i++){
		vis[i]=0;
	}
	dfsa(s);
	for (int i=1;i<=t;i++){
		vis[i]=0;
	}
	dfsb(t);
	cout<<1ll*ca*cb<<"\n";
	return;
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>T;
	while (T--){
		solve();
	}	
	
	
	return 0;
}
```
