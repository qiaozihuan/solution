套路网络流题。

首先考虑已经定下了每个任务交给谁做，要求最优的顺序，显然此时两个人独立。

考虑一个人做了 $n$ 个任务，则答案为 $\sum\limits_{i=1}^n(p+\sum\limits_{j=1}^{i-1}s_j)v_i$，拆一下得到 $p(\sum\limits_{i=1}^nv_i)+\sum\limits_{i=2}^n\sum\limits_{j=1}^{i-1}v_is_j$，前面为定值，那么考虑两个任务 $i,j$ 的两种顺序会使得对后面贡献为 $v_is_j$ 或 $s_iv_j$，可以 exchange argument 贪心（直接采用贡献大的顺序。由于这种比较具有传递性和交换性，所以直接排序就是对的），因此每个点对的贡献都为 $\max(v_is_j,s_iv_j)$。

现在问题变成了每个点选员工 A/B 分别有一定贡献，一个点对同时选员工 A/B 分别有一定贡献。

考虑最大贡献和为用所有贡献和减去最小的不能贡献之和。建最小割模型，令连 $S$ 为选 A，连 $T$ 选 B。单点贡献是简单的，点对贡献可以公式化解决：考虑 $i,j$ 分别选 $0/1$ 的代价为 $w_{00/01/10/11}$。且满足 $w_{00}+w_{11}\le w_{01}+w_{10}$，则建边 $(S,i,a),(S,j,b),(i,T,c),(j,T,d),(i,j,e),(j,i,f)$，构造使得 $w_{00}=c+d,w_{11}=a+b,w_{01}=b+c+e,w_{10}=a+d+f$。

这样就做完了，点数 $O(n)$，边数 $O(n^2)$，总复杂度为 $O(flow(n,n^2))$。

::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll inf=1e18; 
struct EDGE{
	int nxt,to;
	ll w;
}edge[21000];
int s1[110],s2[110],v1[110],v2[110],T,head[110],cur[110],tot=1,q[110],d[110];
ll w1[110],w2[110]; 
void addd(int u,int v,ll w){
	edge[++tot].nxt=head[u];
	edge[head[u]=tot].to=v;
	edge[tot].w=w;
}
void add(int u,int v,ll w){
	addd(u,v,w);
	addd(v,u,0);
}
unsigned char bfs(){
	memset(d+1,0,T<<2);
	int h=0,t=0,u,v;
	while(h<=t)for(int i=head[u=q[h++]];i;i=edge[i].nxt)if(edge[i].w&&!d[v=edge[i].to])d[q[++t]=v]=d[u]+1;
	return!!d[T];
}
ll dfs(int now,ll flow){
	if(now==T)return flow;
	ll x,y=0;
	int v;
	for(int&i=cur[now];i;i=edge[i].nxt)if(edge[i].w&&d[v=edge[i].to]==d[now]+1){
		x=dfs(v,min(flow,edge[i].w));
		y+=x;
		edge[i].w-=x;
		edge[i^1].w+=x;
		if(!(flow-=x))return y;
	}
	return y;
}
ll dinic(){
	ll ans=0;
	while(bfs()){
		memcpy(cur,head,T+1<<2);
		ans+=dfs(0,inf);
	}
	return ans;
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	int n,p;
	ll x,y,ans=0;
	cin>>n>>p;
	T=n+1;
	p<<=1; 
	for(int i=d[0]=1;i<=n;++i)cin>>s1[i];
	for(int i=1;i<=n;++i)cin>>s2[i];
	for(int i=1;i<=n;++i)cin>>v1[i];
	for(int i=1;i<=n;++i){
		cin>>v2[i];
		w1[i]=(ll)v1[i]*p;
		w2[i]=(ll)v2[i]*p;
		ans+=w1[i]+w2[i]>>1;
		for(int j=i-1;j;--j){
			x=max((ll)v1[i]*s1[j],(ll)v1[j]*s1[i]);
			y=max((ll)v2[i]*s2[j],(ll)v2[j]*s2[i]);
			ans+=x+y;
			w1[i]+=x;
			w1[j]+=x;
			w2[i]+=y;
			w2[j]+=y;
			add(i,j,x+y);
			add(j,i,x+y);
		}
	}
	for(int i=1;i<=n;++i){
		add(0,i,w1[i]);
		add(i,T,w2[i]);
	}
	printf("%lld",ans-(dinic()>>1));
	return 0;
}
```
::::
