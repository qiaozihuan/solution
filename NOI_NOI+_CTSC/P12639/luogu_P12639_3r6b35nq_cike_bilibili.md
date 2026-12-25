经典的排列插空类 DP。

这是个树上的排列计数题，显然是 DP，套路化的我们可以钦定子树内的值域就是 $[1,sz_x]$，你也可以理解为排名，然后大概思路就应该是 DP 的时候插空。

由于 DP 在二叉合并的时候，需要考虑根节点上的大小关系限制，所以状态上需要记录根节点的排名，即 $f_{i,j}$ 表示 $i$ 子树内根节点的排名为 $j$ 的方案数，接下来考虑转移。

转移需要分大于和小于来分类讨论，枚举 $u$ 的儿子 $v$，如果 $a_u < a_v$，则：

$$ f_{u,j} = \sum_{k \le \min(sz_u,j),j-k+1 \le sz_v} f_{u,k} \times (\sum_{p \ge j-k+1} f_{v,p}) \times \binom{j-1}{k-1} \times  \binom{sz_u +sz_v -j}{sz_u - k}$$

解释一下什么意思，首先 $j$ 就表示合并完了 $u$ 的排名，显然我们可以枚举 $u$ 在合并之前的排名 $k$，这样要想在 $a_v$ 之前凑够 $j$ 个元素，$a_v$ 合并前的排名必须大于等于 $(j-k+1)$，加一的原因是 $a_v$ 在 $a_u$ 的后面，不算在前面的个数。然后前面插空，后面插空就是两个组合数。

$a_u > a_v$ 同理。

优化，首先 $(\sum_{p \ge j-k+1} f_{v,p})$ 一看就是前后缀和优化一下，然后观察一下式子发现和树上背包的枚举方式一模一样，然后就 $O(n^2)$ 了。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define ui unsigned int
using namespace std;
namespace Yukina{
	inline int read(){
		int ans=0,w=1;
		char ch=getchar();
		while(ch<48||ch>57){
			if(ch=='-')w=-1;
			ch=getchar();
		}
		while(ch>=48&&ch<=57){
			ans=(ans<<1)+(ans<<3)+ch-48;
			ch=getchar();
		}
		return w*ans;
	}
	const int mod=1000000007;
	int n;
	struct edge{
		int to;
		int next;
		bool opt;
	}ed[100005];
	int cnt;
	int h[3005];
	void add(int x,int y,bool w){
		ed[++cnt]={y,h[x],w};
		h[x]=cnt;
	}
	int f[3005][3005],pre[3005][3005],suf[3005][3005],C[3005][3005];
	int sz[3005];
	void init(){
		for(int i=0;i<=3000;i++){
			C[i][0]=1;
			for(int j=1;j<=i;j++)C[i][j]=(C[i-1][j-1]+C[i-1][j])%mod;
		}
	}
	void dfs(int x,int fa){
		f[x][1]=pre[x][1]=suf[x][1]=1,sz[x]=1;
		for(int i=h[x];i;i=ed[i].next){
			int v=ed[i].to;
			if(v==fa)continue;
			dfs(v,x);
			int lst=sz[x];
			sz[x]+=sz[v];
			if(!ed[i].opt){
				for(int j=sz[x];j>=1;j--){
					ll sum=0;
					for(int k=min(j,lst);k&&j-k+1<=sz[v];k--){
						sum=(sum+1ll*f[x][k]*suf[v][j-k+1]%mod*C[j-1][k-1]%mod*C[sz[x]-j][lst-k]%mod)%mod;
					}
					f[x][j]=sum;
				}
			}else{
				for(int j=sz[x];j>=1;j--){
					ll sum=0;
					for(int k=min(j,lst);k&&j-k<=sz[v];k--){
						sum=(sum+1ll*f[x][k]*pre[v][j-k]%mod*C[j-1][k-1]%mod*C[sz[x]-j][lst-k]%mod)%mod;
					}
					f[x][j]=sum;
				}
			}
			for(int j=1;j<=sz[x];j++)pre[x][j]=(pre[x][j-1]+f[x][j])%mod;
			for(int j=sz[x];j;j--)suf[x][j]=(suf[x][j+1]+f[x][j])%mod;
		}
	}
	int main(){
		n=read();
		for(int i=2;i<=n;i++){
			int x=read();
			char ch[5];
			scanf("%s",ch+1);
			if(ch[1]=='<')add(i,x,0),add(x,i,0);
			else add(i,x,1),add(x,i,1); 
		}
		init();
		dfs(1,0);
		ll ans=0;
		for(int i=1;i<=n;i++)ans=(ans+f[1][i])%mod;
		cout<<ans<<"\n";
		return 0;
	}
}
int main(){
	return Yukina::main();
}
/*
5
1 <
1 >
2 <
2 > 
*/
/*
5
1 <
1 <
1 <
1 >
*/

```
