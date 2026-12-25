题外话：联合省选结束后一直在摆，但是快期中考了，所以康复训练，OI 复兴（雾

## Solution

先考虑 Subtask 3。注意到 $1 \le tim_k \le 100$，考虑树形 DP，并将询问的时间限制写进状态里。

不难发现转移是个分组背包的形式。询问可以 $\mathcal{O}(1)$ 回答。该部分时间复杂度 $\mathcal{O}(10000 N)$。

再考虑 Subtask 1&2。看到 $M \le 20$ 容易想到状压。枚举所有可能的特殊点（即对答案有贡献的点）组合，转移时把其中一个点加进其余点组成的状态（已知）中。

加点时，我们需要找到新点与每个已有点的 LCA 中，深度最大的那个。新点到这个 LCA 的距离的两倍就是加入这个点的最小时间。

我们可以预处理出 dfn 序，将所有特殊点按 dfn 序排序。每枚举到一个状态 $s$ 时（$s$ 为 $M$ 位 $01$ 串），取 $\text{lowbit}(s)$ 作为要加入的新点。由于祖先节点的 dfn 一定在子节点之前，容易发现和新点的 LCA 深度最大的已有点一定是 $\text{lowbit}(s-\text{lowbit}(s))$，即 $s$ 右数第二位。

该部分时间复杂度 $\mathcal{O}(2^M\log N)$。

## Code


```cpp
#include<bits/stdc++.h>
#define N 100005
#define M 5005
#define lb(xx) ((xx)&-(xx))
using namespace std;
int n,m,t;
int val[N];
int sp[105];
int tim[N];
int idx[N],dfn[N];
inline bool cmp(int u,int v) {return dfn[u]<dfn[v];}
struct Edge{
	int u,v,w,nxt;
}e[N<<1];
int head[N],tot=2;
inline void add(int u,int v,int w){
	e[tot].u=u; e[tot].v=v; e[tot].w=w;
	e[tot].nxt=head[u]; head[u]=tot++;
}
int fa[N][25],dis[N][25];
int dep[N],dfn_=0;
void dfs(int u,int f,int de,int w){
	fa[u][0]=f; dis[u][0]=w; dep[u]=de;
	dfn[u]=++dfn_; idx[dfn_]=u;
	for(int i=head[u];i;i=e[i].nxt)
		if(!dfn[e[i].v]) dfs(e[i].v,u,de+1,e[i].w);
}
inline int GetLca(int u,int v){
	if(dep[u]<dep[v]) swap(u,v);
	for(int i=20;i>=0;i--)
		if(dep[fa[u][i]]>=dep[v]) u=fa[u][i];
	for(int i=20;i>=0;i--){
		if(fa[u][i]!=fa[v][i]){
			u=fa[u][i];
			v=fa[v][i];
		}
	}
	if(u!=v) u=fa[u][0];
	return u;
}
inline int GetDis(int u,int v){
	int res=0;
	for(int i=20;i>=0;i--){
		if(dep[fa[u][i]]>=dep[v]){
			res+=dis[u][i];
			u=fa[u][i];
		}
	}
	return res;
}
struct Ans1{
	int ans;
	int t;
}ans[N<<4];
inline bool cmp2(Ans1 x,Ans1 y) {return x.t<y.t;}
int dp[M][105];
void Solve(int u,int f){
	bool lf=1;
	for(int i=head[u],v,w;i;i=e[i].nxt){
		v=e[i].v; w=e[i].w;
		if(v==f) continue;
		lf=0; Solve(v,u);
		for(int j=100;j>=0;j--)
			for(int k=0;k<=100;k++)
				if(j-k-w*2>=0) dp[u][j]=max(dp[u][j],dp[u][j-k-w*2]+dp[v][k]);
	}
	for(int i=0;i<=100;i++) dp[u][i]+=val[u];
}
int maxt=0;
int main(){
	scanf("%d%d%d",&n,&m,&t);
	for(int i=1,u,v,w;i<n;i++){
		scanf("%d%d%d",&u,&v,&w);
		add(u,v,w); add(v,u,w);
	}
	for(int i=1,u,v;i<=m;i++){
		scanf("%d%d",&u,&v);
		val[u]=v; sp[i]=u;
	}
	for(int i=1;i<=t;i++)
		scanf("%d",&tim[i]),maxt=max(maxt,tim[i]);
	if(t<=50000&&n<=5000&&maxt<=100){
		Solve(1,0);
		for(int i=1;i<=t;i++)
			printf("%d\n",dp[1][tim[i]]);
	}
	else{
		dfs(1,1,1,0);
		for(int j=1;j<=20;j++)
			for(int i=1;i<=n;i++){
				fa[i][j]=fa[fa[i][j-1]][j-1];
				dis[i][j]=dis[i][j-1]+dis[fa[i][j-1]][j-1];
			}
		sort(sp+1,sp+m+1,cmp);
		ans[0].ans=0; ans[0].t=0;
		for(int s=1,s_,a_,a,b_,b,lca;s<(1<<m);s++){
			s_=s; s_-=(a_=lb(s_)); a=0;
			while(a_) {a_>>=1; a++;} a=sp[a];
			if(!s_){
				ans[s].ans=val[a];
				ans[s].t=2*GetDis(a,1);
				continue;
			}
			b_=lb(s_);
			b=0;
			while(b_) {b_>>=1; b++;} b=sp[b];
			lca=GetLca(a,b); ans[s].t=ans[s_].t+2*GetDis(a,lca);
			ans[s].ans=ans[s_].ans+val[a];
		}
		sort(ans,ans+(1<<m),cmp2);
		for(int i=1;i<(1<<m);i++)
			ans[i].ans=max(ans[i].ans,ans[i-1].ans);
		for(int i=1,l_,r_,m_;i<=t;i++){
			l_=0; r_=(1<<m)-1;
			while(l_<r_){
				m_=(l_+r_+1)>>1;
				if(ans[m_].t<=tim[i]) l_=m_;
				else r_=m_-1;
			}
			printf("%d\n",ans[l_].ans);
		}
	}
	return 0;
}
```
