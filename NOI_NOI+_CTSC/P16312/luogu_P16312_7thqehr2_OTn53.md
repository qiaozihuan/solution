看到二分图最大匹配，考虑使用网络流，显然最大流即为最大匹配。

我们相当于要数加一条边使得最大流能增加，相当于连完边后还能存在一个增广路，那么我们找到从原点能到达的左部点个数，汇点能到达的右部点个数，然后乘起来即可。

```cpp
#include<bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
inline int read(){
	char c=getchar();
	int f=1,ans=0;
	while(c<48||c>57) f=(c==45?f=-1:1),c=getchar();
	while(c>=48&&c<=57) ans=(ans<<1)+(ans<<3)+(c^48),c=getchar();
	return ans*f;
}
const int N=2e6+10;
int h[N],nx[N],e[N],f[N],cnt,cur[N],d[N],n,m,s,t;
inline void add(int u,int v,int w){
	e[cnt]=v,f[cnt]=w,nx[cnt]=h[u],h[u]=cnt++;
	e[cnt]=u,f[cnt]=0,nx[cnt]=h[v],h[v]=cnt++;
}
inline bool bfs(){
	for (int i=s;i<=t;i++) d[i]=1e18;d[s]=0;
	queue<int>q;q.push(s);
	cur[s]=h[s];
	while(!q.empty()){
		int u=q.front();q.pop(); 
		for (int i=h[u];~i;i=nx[i]){
			int v=e[i],w=f[i];
			if (d[v]>d[u]+1&&w){
				d[v]=d[u]+1,cur[v]=h[v];
				if (v==t) return 1;
				q.push(v); 
			}
		}
	}
	return 0;
}
int find(int u,int limit){
	if (u==t) return limit;
	int flow=0;
	for (int i=cur[u];~i&&flow<limit;i=nx[i]){
		int v=e[i],w=f[i];
		cur[u]=i;
		if (w&&d[v]==d[u]+1){
			int x=find(v,min(w,limit-flow));
			if (!x) d[v]=1e18;
			f[i]-=x,f[i^1]+=x,flow+=x;
		}
	} 
	return flow;
}
int ans1=0,ans2=0;
int vis1[N],vis2[N];
void dfs1(int u){
	if (vis1[u]) return ;
	vis1[u]=1;
	ans1+=(u>0&&u<=n);
	for (int i=h[u];~i;i=nx[i]){
		int v=e[i],w=f[i];
		if (w) dfs1(v);
	}
}
void dfs2(int u){
	if (vis2[u]) return ;
	vis2[u]=1;
	ans2+=(u>n&&u<=2*n);
	for (int i=h[u];~i;i=nx[i]){
		int v=e[i],w=f[i^1];
		if (w) dfs2(v);
	}
}
inline void solve(){
	n=read(),m=read();
	for (int i=0;i<=2*n+1;i++) h[i]=-1,vis1[i]=vis2[i]=0;cnt=0;
	s=0,t=2*n+1;
	while(m--){
		int u=read(),v=read();
		add(u,v+n,1);
	}
	for (int i=1;i<=n;i++) add(s,i,1),add(i+n,t,1);
	while(bfs()) while(find(s,1e9));
	ans1=0,ans2=0,dfs1(s),dfs2(t);
	printf("%lld\n",ans1*ans2);
}
main(){
	int T=read();while(T--) solve();
	return 0;
}
```
