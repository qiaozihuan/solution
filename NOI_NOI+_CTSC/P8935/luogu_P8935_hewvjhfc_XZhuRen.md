题目的做法就和名字一样，良心！

称**点 $1$ 到点 $X$ 的路径为茎**，考虑先求出 $g_{i,j}$ 代表以 $i$ 为根，选取子树中非茎点的方案数。

要求 $X$ 在第 $k$ 次被转移，所以我们从上向下设 $f_{i,j}$ 为到节点 $i$，有 $j$ 个**非茎节点**在 $i$ 前面删除的方案数。

由于茎上节点的删除顺序是一定的，为了统计答案，依然采用钦定的方法：直接钦定 $i$ 前面有多少个，转移自然是直接统计父亲状态的后缀和，注意不转移的话直接继承。

茎上 DP 大约是这样的：

![](https://img.picui.cn/free/2025/02/25/67bdbaab8f6d0.png)

然后统计自己答案的时候再对非茎节点之间做个背包即可。

复杂度即树上背包，$\mathcal{O}(n^2)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll1;
const ll1 mod=1e9+7;
const int N=1005;
struct edge{
	int u,v,nxt;
}E[N*2];
int head[N],tote=0;
void ae(int u,int v){
	E[++tote]=(edge){u,v,head[u]};
	head[u]=tote;
}
ll1 C[N][N];
int n,X,K;
int sz[N];
ll1 g[N][N];
bool onx[N];
bool inx[N];
ll1 f[N][N];
int stk[N],top=0;
bool dfs1(int u,int Fa,bool Op){
	if(u==X)Op=onx[u]=1;
	inx[u]=Op;g[u][0]=1;
	for(int e=head[u],v;e;e=E[e].nxt){
		v=E[e].v;if(v==Fa)continue;
		onx[u]|=dfs1(v,u,Op);
		if(!onx[v]){//非茎，考虑对g进行累计
			for(int i=sz[u];i>=0;i--){
				for(int j=sz[v];j>0;j--){
					(g[u][i+j]+=
					g[u][i]*g[v][j]%mod*C[i+j][j]%mod)%=mod;
				}
			}
			sz[u]+=sz[v];
		}
	}
	sz[u]++;
	for(int i=sz[u];i>=0;i--){
		if(i&&!onx[u])(g[u][i]+=g[u][i-1])%=mod;
	}
	if(u==X)//清空>k-1的部分
		for(int i=K;i<=sz[u];i++)g[u][i]=0;
	if(onx[u]){
		stk[++top]=u;
	}
	return onx[u];
}
//f[u][j]:钦定了在 u 之前的 j 次非茎操作
//考虑这个怎么搞
int sufsm[N];
void work(){
	dfs1(1,0,0);
	for(int i=0;i<=n;i++)f[1][i]=g[1][i];
	top--;
	int fa=1;
	while(top){
		int u=stk[top--];
		for(int i=n;i>=0;i--)
			sufsm[i]=(sufsm[i+1]+f[fa][i])%mod;
		for(int i=0;i<=n;i++)
			f[u][i]=(sufsm[i]+((u==X)?0:f[fa][i]))%mod;
		for(int j=n-1;j>=0;j--)
		for(int i=sz[u];i;i--)
			(f[u][i+j]+=f[u][j]*g[u][i]%mod*C[i+j][i]%mod)%=mod;
		fa=u;
	}
	ll1 ans=f[X][K-1];
	printf("%lld\n",ans);
}
void init(){
	C[0][0]=1;
	for(int i=1;i<=1000;i++){
		C[i][0]=1;
		for(int j=1;j<=1000;j++)
			C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
	}
	scanf("%d%d%d",&n,&K,&X);
	int u,v;
	for(int i=1;i<n;i++)
		scanf("%d%d",&u,&v),ae(u,v),ae(v,u);
}
int main(){
	// freopen("1.in","r",stdin);
	init();
	work();
	return 0;
}
```
