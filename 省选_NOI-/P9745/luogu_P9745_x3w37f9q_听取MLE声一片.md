显然是树上 dp。

以下令根节点为 $1$ 号节点。

首先考虑暴力做法。设状态 $f_{i,j}$ 表示以 $i$ 为根的子树内 $i$ 所在的连通块异或值为 $j$ 时的答案（不包括 $i$ 所在连通块），$g_i$ 表示以 $i$ 为根的子树内的答案（包括 $i$ 所在连通块）。

对于一个点 $u$，遍历其每一个儿子 $v$。对于每一个 $v$，边可以删也可以不删，不删的情况用类似背包的方式转移：

$$f_{u,s}=f_{u,s}\times g_v+\sum_x f_{u,s\oplus x}\times f_{v,x}$$

之后就是求出 $g_u$ 了，即强令 $u$ 和其父亲的边断掉，可以得出以下转移：

$$g_u=\sum_x f_{u,x}\times x$$

这样时间复杂度为 $O(nV)$，不能通过本题。

考虑拆位。观察发现第一个转移中每位之间互不干扰，而第二个转移的每一位可以分别贡献，所以可以进行拆位。

设状态 $f_{u,i,0/1}$ 表示以 $u$ 为根的子树内 $u$ 所在的连通块异或值的第 $i$ 位的异或值为 $0/1$ 时的答案，把以上对 $f$ 的转移对每一位展开，即为：

$$f_{u,i,0}=f_{u,i,0}\times g_v+f_{u,i,0}\times f_{v,i,0}+f_{u,i,1}\times f_{v,i,1}$$

$$f_{u,i,1}=f_{u,i,1}\times g_v+f_{u,i,0}\times f_{v,i,1}+f_{u,i,1}\times f_{v,i,0}$$

注意这两个转移是并行的，要先算出来再赋值。

关于 $g$ 的转移就可以写成：

$$g_u=\sum_i f_{u,i,1}\times 2^i$$

最终答案即为 $g_1$，时空复杂度均为 $O(n\log V)$。

```
#include<iostream>
#include<cstdio>
#include<cmath>
#include<string>
#include<cstring>
#include<algorithm>
#include<queue>
#include<stack>
#include<vector>
#include<map>
#include<set>
#include<bitset>
#include<ctime>
#include<random>
#define int long long
using namespace std;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
const int N=5e5+10;
const int M=60;
const int mod=998244353;
int n,a[N],f[N][M][2],g[N];
vector<int>e[N];
void dfs(int u){
	for(int i=0;i<M;i++){
		if((a[u]>>i)&1)f[u][i][1]=1;
		else f[u][i][0]=1;
	}
	for(int v:e[u]){
		dfs(v);
		for(int i=0;i<M;i++){
			int x=(f[u][i][0]*g[v]%mod+f[u][i][0]*f[v][i][0]%mod+f[u][i][1]*f[v][i][1]%mod)%mod,y=(f[u][i][1]*g[v]%mod+f[u][i][0]*f[v][i][1]%mod+f[u][i][1]*f[v][i][0]%mod)%mod;
			f[u][i][0]=x;
			f[u][i][1]=y;
		}
	}
	for(int i=0;i<M;i++)
		g[u]=(g[u]+(1ll<<i)%mod*f[u][i][1]%mod)%mod;
}
signed main()
{
//	freopen("xor.in","r",stdin);
//	freopen("xor.out","w",stdout);
	n=read();
	for(int i=1;i<=n;i++)
		a[i]=read();
	for(int i=2;i<=n;i++){
		int x=read();
		e[x].push_back(i);
	}
	dfs(1);
	cout<<g[1];
	return 0;
}
```
