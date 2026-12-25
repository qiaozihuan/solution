# $\text{Description}$

[link](https://www.luogu.com.cn/problem/P9745)

简要题意：

给定一棵树，每个点有点权，每条边选择删除或不删除。

定义一种方案的价值为每个连通块的异或和的乘积。

易知有 $2^{n-1}$ 种方案，求这 $2^{n-1}$ 种方案的价值之和对 $998244353$ 取模的结果。

# $\text{Solution}$

考虑拆位。

设 $f_{i,j,0/1}$ 表示以 $i$ 为根的子树的所有方案价值在二进制下第 $j$ 位是 $0/1$ 的数量。

设 $g_i$ 表示以 $i$ 为根的子树的答案。

那么我们考虑删除与不删除的两种操作：

- 删除：

>设 $v \in son_u$ 显然 $f_{u,i,0/1}$ 可以直接乘上 $g_v$，因为题目定义的价值是一个 $\prod$ 的形式。

- 不删除：

>设 $v \in son_u$，若不删除，连通块内是异或和的形式，那么就要考虑这一位相同或者不相同：
>
>$f_{u,i,0} \leftarrow f_{u,i,0} \times f_{v,i,0} + f_{u,i,1} \times f_{v,i,1}$（此位相同）
>
>$f_{u,i,1} \leftarrow f_{u,i,0} \times f_{v,i,1} + f_{u,i,1} \times f_{v,i,0}$（此位不同）

转移的时候要注意的 $f_{u,i,0/1}$ 都要用未进行此次转移前的值。

由 $g$ 的定义我们知道 $g_u = \sum_{i=0}^{V}f_{u,i,1} \times 2^i$，其中 $V=\log maxval$，可以设为 $60$。

具体实现可参考代码。

# $\text{Code}$

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 500005
#define M 61
#define Mod 998244353
using namespace std;
int read(){
	int x=0,f=1,ch=getchar();
	for(;!isdigit(ch);ch=getchar()) f=(ch=='-')?-1:1;
	for(;isdigit(ch);ch=getchar()) x=(x<<3)+(x<<1)+(ch^48);
	return x*f;
}
int n,a[N],head[N],tot,f[N][M][2],g[N],pw[M]={1};
vector<int>G[N];
void dfs(int x,int fa){
	for(int i=60;i>=0;--i) f[x][i][a[x]>>i&1]=1;
	for(int y:G[x]){
		if(y==fa) continue;
		dfs(y,x);
		for(int i=60;i>=0;--i){
			int f0=f[x][i][0],f1=f[x][i][1];
			f[x][i][0]=((f0*g[y])%Mod+(f0*f[y][i][0])%Mod+(f1*f[y][i][1])%Mod)%Mod;
			f[x][i][1]=((f1*g[y])%Mod+(f1*f[y][i][0])%Mod+(f0*f[y][i][1])%Mod)%Mod;
		}
	}
	for(int i=60;i>=0;--i) g[x]=(g[x]+(f[x][i][1]*pw[i])%Mod)%Mod;
}
signed main(){
	n=read();
	for(int i=1;i<=n;++i) a[i]=read();
	for(int i=2;i<=n;++i){
		int x=read();
		G[x].push_back(i);
		G[i].push_back(x);
	}
	for(int i=1;i<=60;++i) pw[i]=(pw[i-1]<<1ll)%Mod;
	dfs(1,0);
	printf("%lld",g[1]);
	return 0;
}
```
