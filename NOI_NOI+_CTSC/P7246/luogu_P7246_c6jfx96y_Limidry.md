想到遍历整棵树，处理那些链在当前点拐弯了，哪些点没有。

考虑树形 Dp。每条链都可以看作是两条从子孙到祖先的向上的链在 LCA 处拼接而成的。

在每一个子树内维护两个信息：
1. 有多少条链可以向上走。
2. 已经完成了多少条链。

对于每一个节点 $u$，经过它的链数量应当恰好为 $a_u$ 条。

因此当从子树内向上走的链数量应该不超过 $a_u$ 条时，不应该拼接子树内的链，这样是不优的。

假如从子树内向上走的链超过 $a_u$ 条，那么需要拼接一些链，拼接一次就可以减少一个链的代价。

拼接次数有一些限制：
1. 显然的，拼接次数不超过 $a_u$。
2. 拼接后链数量恰好为 $a_u$ 时不需要再拼接了，再补新的链是不优的。因此拼接次数不超过 $\sum_{v}Up_v-a_u$。（$Up_y$ 表示 $v$ 向上的链数量)
3. 拼接一定是两个不同子树上的链进行拼接。当有一个儿子向上的路径非常多，超过了其他儿子的向上链数量之和，此时拼接数量应该不超过其他儿子向上链的数量之和。式子是类似的。

发现我们的答案是从下向上确定的，向上转移的同时统计当前节点答案即可。

::::info[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int a[3000010],u[3000010],v[3000010];
int cnt,n;
struct edge{
	int to,nextt;
}e[6000010];
int fir[3000010];
void add(int u,int v){
	e[++cnt].to=v,e[cnt].nextt=fir[u],fir[u]=cnt;
}
namespace Generate{
	int n,seed;
	static const int mod=1e9;
	int Rand(int x){
		seed=(1ll*seed*0x66CCF+19260817ll)%x+1;
		seed=(1ll*seed*0x77CCF+20060428ll)%x+1;
		seed=(1ll*seed*0x88CCF+12345678ll)%x+1;
		seed=(1ll*seed*0x33CCCCFF+10086001ll)%x+1;
		return seed;
	}
	void RS(int* a, int* u, int* v){ //你需要传入三个参数，分别表示点权，一条边的两个端点 
		int cnt=0;
		for(int i=1;i<=n;i++)a[i]=Rand(mod); 
		for(int i=2;i<=n;i++){
			int fa=Rand(i-1);
			cnt++;
			u[cnt]=fa,v[cnt]=i;
		}
	}
};
int ans;
int dp[3000010];
void dfs(int u,int father){
	int sum=0,ma=0;
	for(int i=fir[u];i;i=e[i].nextt){
		int v=e[i].to;
		if(v==father)continue;
		dfs(v,u);
		sum+=dp[v],ma=max(ma,dp[v]);
	}
	int c=min(sum-ma,sum/2);
	if(a[u]<=c)
		ans-=a[u],dp[u]=0;
	else if(a[u]<sum){
		int t=min(sum-a[u],c);
		ans-=t,dp[u]=a[u]-t;
	}
	else{
		ans+=a[u]-sum;
		dp[u]=a[u];
	}
}
signed main(){
	int op;
	scanf("%lld",&op);
	if(op==1){
		scanf("%lld",&n);
		for(int i=1;i<=n;i++)
			scanf("%lld",&a[i]);
		for(int i=1;i<n;i++){
			scanf("%lld%lld",&u[i],&v[i]);
			add(u[i],v[i]);
			add(v[i],u[i]);
		}
	}else{
		scanf("%lld%lld",&Generate::seed,&n);//输入种子和n 
		Generate::n=n;//记得赋值 
		Generate::RS(a,u,v); //开始工作 
		for(int i=1;i<n;i++){
			add(u[i],v[i]);
			add(v[i],u[i]);
		}
	}
	dfs(1,0);
	printf("%lld",ans);
	return 0;
}
```
::::
