这题需要触及到网络流算法的本质。

题目给定了二分图，还要求计算使匹配数量增加的方案数。那不如先求一遍匹配。用 Dinic 求完匹配后，观察现在这张图的特性。

![](https://cdn.luogu.com.cn/upload/image_hosting/yj7rb4sv.png)

一个很显然的结论：**只要把边加进去，还能再增广一次就行**。这体现在加入这条容量为 $1$ 的边后，存在一条增广路径。

也就是像下图这样，退掉一部分流量，获得 $+1$ 的附加流量。

![](https://cdn.luogu.com.cn/upload/image_hosting/yoc5q7uf.png)

那如何判断加入的这条边是否会产生 $+1$ 贡献？这里可以使用最大流最小割理论。根据定理内容，二分图的最大匹配等于网络流的最小割。割的代价 $+1$，当且仅当连的新边的两个端点一个属于 $S$，另外一个属于 $T$。并且，为了仍然满足二分图性质，还需要让两个端点一个属于左部点，另外一个属于右部点。

故，直接寻找 $S$ 集左部点集合 $S'$ 和 $T$ 集右部点 $T'$，随后计算 $\text{card}(S') \times \text{card}(T')$ 即可。

这一步只需要分别从源汇开始沿着合法边权 dfs 即可，其时间复杂度是 $\mathcal{O}(n+m)$。

此题可解。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct FlowChart{
	#define N 1000002
	#define M 10000002
	int n,m=1,s,t;
    long long cnta,cntb;
	int head[N],ne[M],ver[M],w[M],arc[N],dep[N];
	bool visa[N],visb[N];
	inline void shower(int x){
		m=1; cnta=cntb=0;
		for(int i=1; i<=x*2; i++) head[i]=visa[i]=visb[i]=0;
	}
	inline void setn(int val){ n=val; return; } // 设置点数 
	inline void sets(int val){ s=val; return; } // 设置源点 
	inline void sett(int val){ t=val; return; } // 设置汇点 
	inline void addE(int x,int y,int z){ // 加有向边 
		ver[++m]=y, w[m]=z;
		ne[m]=head[x], head[x]=m;
	}
	inline void rev_add(int x,int y,int z){ // 加有向边与推流边 
		addE(x,y,z);
		addE(y,x,0);
	}
	inline bool sweep(){ // bfs 一遍计算深度 
		for(int i=1; i<=n; i++) dep[i]=0;
		queue<int> qu;
		qu.push(s);
		dep[s]=1;
		while(!qu.empty()){
			int x=qu.front();
			qu.pop();
			for(int i=head[x]; i; i=ne[i]){
				int y=ver[i];
				if(dep[y] or !w[i]) continue;
				dep[y]=dep[x]+1;
				qu.push(y);
			}
		}
		return (dep[t]>0);
	}
	inline int dfs(int x,int mf){ // dfs 一遍增广答案 
		if(x==t) return mf;
		int memo=mf;
		for(int i=arc[x]; i; i=ne[i]){
			arc[x]=i;
			int y=ver[i];
			if(!w[i] or dep[y]!=dep[x]+1) continue;
			int son_mf=dfs(y,min(mf,w[i]));
			mf-=son_mf;
			w[i]-=son_mf;
			w[i^1]+=son_mf;
			if(mf==0) break;
		}
		if(memo==mf) dep[x]=-1;
		return memo-mf;
	}
	inline long long dinic(){ // 返回最大流 
		long long res=0;
		while(sweep()){
			for(int i=1; i<=n; i++) arc[i]=head[i];
			res+=dfs(s,1e9);
		}
		return res;
	}
	inline void geta(int x){
		visa[x]=1;
		if(1<=x and x<=n/2-1) cnta++;
		for(int i=head[x]; i; i=ne[i]){
			if(w[i]){
				int y=ver[i];
				if(visa[y]) continue;
				geta(y);
			}
		}
	}
	inline void getb(int x){
		visb[x]=1;
		if(n/2-1<x and x<=n-2) cntb++;
		for(int i=head[x]; i; i=ne[i]){
			if(w[i^1]){
				int y=ver[i];
				if(visb[y]) continue;
				getb(y);
			}
		}
	} 
}Flc;
int T,n,m,u,v;
inline void solve(){
	cin>>n>>m;
	Flc.setn(n*2+2);
	Flc.sets(n*2+1);
	Flc.sett(n*2+2);
	for(int i=1; i<=m; i++){
		cin>>u>>v;
		Flc.rev_add(u,v+n,1);
	}
    for(int i=1; i<=n; i++){
        Flc.rev_add(Flc.s,i,1);
        Flc.rev_add(i+n,Flc.t,1);
    }
	if(Flc.dinic()==n) cout<<"0\n";
	else{
		Flc.geta(Flc.s);
		Flc.getb(Flc.t);
		cout<<(Flc.cnta)*(Flc.cntb)<<"\n";
	}
    Flc.shower(n+1);
} 
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>T;
	while(T--) solve(); 
	return 0;
}
```
