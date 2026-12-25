题目难点在于异或的处理，由于异或并不满足乘法分配律，因此不能够采用求和再相乘的方法 DP，得重新定义一个新状态。

新状态定义为 $dp_{i,j,0/1}$ 表示对于点 $i$ 所在的连通块，它的异或值的第 $j$ 位为 $0$ 或 $1$，这个状态下除了点 $i$ 所在的连通块以外的所有连通块的乘积。而 $f_i$ 则表示对于 $i$ 节点所在情况的所有连通块异或值的乘积和，即答案。

考虑状态如何转移？（我看很多题解没有提及这个，我想我可以在此基础上解释一下(虽然挺简单易懂的)）。

对于父节点 $u$ 和它的子节点 $v$，$u$ 表示的连通块是对于 $u$ 节点本身和在 $v$ 之前的子树的处理情况。而 $v$ 表示的连通块则是对于 $v$ 节点本身这棵子树的连通块处理情况。考虑两个节点之间的关系。

如果连边则表示要将 $u$ 和 $v$ 所在的连通块连起来。因此有:

$dp_{u,j,0} \gets dp_{u,j,0} \times dp_{v,j,0} +dp_{u,j,1} \times dp_{v,j,1} $

表示对于两个连通块的第 $j$ 位，要使连边之后的新连通块的第 $j$ 位为 $0$，我们要将两个相同的位异或在一起。且他们连成一个连通块后，其余所有与该连通块不连通的连通块都要相乘。即 $u$ 所在的部分乘上 $v$ 所在的部分。

同理可得对于新连通块第 $j$ 位为 $1$ 的情况，需要 $u$ 和 $v$ 所在的两个连通块的第 $j$ 位不同，有：

$dp_{u,j,1} \gets dp_{u,j,1} \times dp_{v,j,0} +dp_{u,j,0} \times dp_{v,j,1} $

连边的情况讨论完了，接着讨论不连边的情况。

如果不连边，就将两个连通块的值相乘计算，又由于是以 $u$ 为父节点，因此不包含 $u$ 所在的连通块，但 $v$ 子树内所有的连通块都不在 $u$ 所在的连通块之中，因此用 $f_v$ 表示所有连通块的价值进行计算。

$dp_{u,j,0} \gets dp_{u,j,0} \times f_v$

$dp_{u,j,1} \gets dp_{u,j,1} \times f_v$

实际计算的时候，要将以上两种情况综合同时计算，最后，显然有 $f_u \gets \sum_{j}2^j \times dp_{u,j,1}$。

```c
#include<iostream>
#include<cstdio>
#include<cmath>
#define Mod 998244353
#define maxn 500005
#define ll long long
using namespace std;
ll n,a[maxn];
int head[maxn],nex[maxn],to[maxn],tot;
int dp[maxn][65][2];
ll f[maxn],p[65];
void dfs(int x){
	for(int i=0;i<=64;i++) dp[x][i][(a[x]>>i)&1]=1;
	for(int i=head[x];i;i=nex[i]){
		int v=to[i];
		dfs(v);
		for(int j=0;j<=64;j++){
			ll a1=dp[x][j][0],a2=dp[x][j][1];
			dp[x][j][0]=(a1*f[v]%Mod+a1*dp[v][j][0]%Mod+a2*dp[v][j][1]%Mod)%Mod;
			dp[x][j][1]=(a2*f[v]%Mod+a2*dp[v][j][0]%Mod+a1*dp[v][j][1]%Mod)%Mod;
		}
	}
	for(int j=0;j<=64;j++) f[x]+=(p[j]*dp[x][j][1]%Mod),f[x]%=Mod;
	return;
}
int main(){
	scanf("%lld",&n);
	for(int i=1;i<=n;i++) scanf("%lld",&a[i]);
	p[0]=1;
	for(int i=1;i<=63;i++) p[i]=p[i-1]*2,p[i]%=Mod;
	for(int i=2;i<=n;i++){
		int fa;
		scanf("%d",&fa);
		nex[++tot]=head[fa],head[fa]=tot,to[tot]=i;
	}
	dfs(1);
	cout<<f[1]<<endl;
	return 0;
} 
```
