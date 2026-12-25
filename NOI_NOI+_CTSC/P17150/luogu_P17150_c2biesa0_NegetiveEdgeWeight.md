网络流建模。

---

先转化题意。题意即在所有满足 $d_1=0$、$0\le d_i \le n-1$ 且对于原图中的所有边 $(u,v)$ 有 $|d_u - d_v|\le 1$ 的序列 $d_1,d_2,\dots,d_n$ 中最小化 $\sum_{i=1}^n (A_i - d_i)^2$。

注意到数据范围非常小，思考非常暴力的做法。

考虑网络流。建点 $(i,k)$ 表示是否满足 $d_i\ge k~(1 \le k \le n-1)$。

考虑如何建边。为了方便起见，这里认为源点为所有 $(i,0)$ 的点，汇点为所有 $(i,n)$ 的点。

首先连边 $(i,k)\to (i,k+1)~\big(0\le k < n\big)$，其容量为 $(A_i-k)^2$，同时反方向的边的容量为 $\infty$。

但是由于 $d_1$ 恒为 $0$，后续所有边都是不合法的，$(1,k)\to(1,k+1)~\big(1\le k < n\big)$ 这些边的容量应该为 $\infty$。

对于 $|d_u - d_v|\le 1$ 这个限制，可以拆绝对值，拆为 $d_u-d_v\le 1$ 和 $d_v-d_u\le 1$。这意味着 $d_u\ge k\implies d_v \ge k-1$ 且 $d_v \ge k \implies d_u \ge k-1$。连 $(u,k)\to(v,k-1)$ 和 $(v,k)\to(u,k-1)$ 两条容量为 $\infty$ 的边。

答案就是图的最小割。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(a,b,c) for(int a=(int)b;a<=(int)(c);a++)
#define Fro(a,b,c) for(int a=(int)b;a>=(int)(c);a--)
#define Foe(u) for(int i=hd[u];i!=-1;i=e[i].nxt)
#define Fov(e,g) for(auto e:g)
#define ms(a) memset(a,0,sizeof (a))
#define mss(a,b) memset(a,b,sizeof (a))
#define Pii pair<int,int>
#define inf 0x3f3f3f3f
#define fi first
#define se second
using namespace std;
constexpr int N=2005,M=5e5+5,MOD=998244353;
int n,m,s,t,ans;
int dep[N],cur[N],a[N];
int hd[N],tot=-1;
Pii g[N];
struct Edge{
	int nxt,to,w;
}e[M];
void add(int u,int v,int w){
	e[++tot]={hd[u],v,w};
	hd[u]=tot;
	e[++tot]={hd[v],u,0};
	hd[v]=tot;
}
bool bfs(){
	queue<int> q;
	ms(dep);dep[s]=1;
	q.push(s);
	while(!q.empty()){
		int u=q.front();q.pop();
		Foe(u){
			if(e[i].w){
				int v=e[i].to;
				if(!dep[v]){
					dep[v]=dep[u]+1;
					q.push(v);
				}
			}
		}
	}
	return dep[t]!=0;
}
int dfs(int u,int f){
	if(u==t) return f;
	int l=f;
	for(int &i=cur[u];i!=-1;i=e[i].nxt){
		int v=e[i].to;
		if(dep[v]==dep[u]+1&&e[i].w){
			int ff=dfs(v,min(l,e[i].w));
			l-=ff;
			e[i].w-=ff;
			e[i^1].w+=ff;
			if(l==0) break;
		}
	}
	return f-l;
}
void dinic(){
	while(bfs())
		memcpy(cur,hd,sizeof hd),ans+=dfs(s,inf);
}
#define hsh(u,k) (((u)-1)*K+(k))
int main(){
	while(cin>>n>>m){
		tot=-1;
		ans=0;
		mss(hd,-1);
		For(i,1,m)
			cin>>g[i].fi>>g[i].se;
		For(i,1,n)
			cin>>a[i];
		if(n==1){
			cout<<a[1]*a[1]<<'\n';
			continue;
		}
		#define K (n-1)
		s=0,t=n*K+1;
		For(i,1,n){
			add(s,hsh(i,1),a[i]*a[i]);
			For(h,1,K-1){
				add(hsh(i,h),hsh(i,h+1),(i==1?inf:(a[i]-h)*(a[i]-h)));
			}
			add(hsh(i,K),t,(i==1?inf:(a[i]-K)*(a[i]-K)));
			For(k,2,K) add(hsh(i,k),hsh(i,k-1),inf);
		}
		For(i,1,m){
			auto [u,v]=g[i];
			For(k,2,K){
				add(hsh(u,k),hsh(v,k-1),inf);
				add(hsh(v,k),hsh(u,k-1),inf);
			}
		}
		dinic();
		cout<<ans<<'\n';
	}
    return 0;
}
```
:::
