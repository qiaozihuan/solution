刚开始看成是图了，导致虚空瞎想。注意到题面中的这句话：`并且最多只和一个位于它东边的城市直接通过公路相连。`也就是说这是一个森林。

首先特判掉有两颗树的情况，这种情况显然是输出 `-1`。

将原题转化一下，在树上找若干条不相交的链使得，称被这些链覆盖的边为“链边”，Z 国的交通系统的“不便利值”即为“所有点走到根节点走的‘非链边'的最小值”的最大值。

首先发现这个就是某种意义上的树剖，想到经典结论向上跳时经过的轻边不超过 $O(\log n)$，于是答案上界不超过 $O(\log n)$，这个结论在第 $2$ 问中很有用。

这是一个经典的树上 dp 板子。设 $f_{i,j}$ 表示以 $i$ 为根的子树中，且 $i$ 的儿子向其连了 $j(j=0/1/2)$ 条铁路的最小不便利值。又有以下转移（其中 $v \in son(i)$）：

$$\begin{array}{l} 
  \left\{\begin{matrix} 
  f_{i,0} = \max(f_{i,0},f_{v,2})\\ 
  f_{i,1} = \min(\max(f_{i,1},f_{v,2}+1),\max(f_{i,0},f_{v,1})) \\ 
  f_{i,2}=\min(\max(f_{i,2},f_{v,2}+1),\max(f_{i,1},f_{v,1}))
\end{matrix}\right.    
\end{array} $$

分别解释一下。第一个式子意思是，$i$ 点跟儿子完全没有关系，所以不便利值就是儿子的最小不便利值的最大值。

第二个式子意思中，第一个 $\max$ 就是说不跟 $v$ 连边，第二个则是跟 $v$ 连边。

第三个式子也是同理，可以自行理解。注意转移顺序，因为 $j$ 小的会影响大的，所以要倒着（$j=2/1/0$）转移。

最后转移后注意要取一个前缀 $\min$，也就是说 $f_{i,1}=\min(f_{i,0},f_{i,1}),f_{i,2}=\min(f_{i,0},f_{i,1},f_{i,2})$。

然后其中初始值为 $f_{i,0}=1,f_{i,1/2}=\infty$。

然后第一问就解决了，很自然的，对于第二问的计数，我们设 $g_{i,j,k}$ 表示以 $i$ 为根的子树中，目前不便利值最小为 $j$，且 $i$ 的儿子向其连了 $k(j=0/1/2)$ 条铁路的方案数。


根据第一问的转移方程，易得 $g$ 数组的转移方程如下，$v$ 定义同上：

$$\begin{array}{l} 
  \left\{\begin{matrix} 
  g_{i,j,0} = g_{i,j,0}\times g_{i,j,2}\\ 
  g_{i,j,1} = g_{i,j,1}\times g_{v,j-1,2}+g_{i,j,0}\times g_{v,j,1} \\ 
  g_{i,j,2}=g_{i,j,2}\times g_{v,j-1,2}+g_{i,j,1}\times g_{v,j,1}
\end{matrix}\right.    
\end{array} $$

这个和上面差不多，建议自行理解一下。其中 $g_{i,j,0}$ 初始为 $1$，其他为 $0$。

代码中，有些地方需要特判 $j$ 是否为 $0$，为了简化可以都挪 $1$ 位。

```cpp
#include<bits/stdc++.h>
#define _for(i,x,y) for(int i=x;i<=y;++i)
#define _forp(i,x,y,z) for(int i=x;i<=y;i+=z)
#define _rep(i,x,y) for(int i=x;i<y;++i)
using namespace std;
#define int long long
int n,m,p;
int f[100005][3],g[100005][17][3];
vector<int> Adj[100005];
const int INF=0x3f3f3f3f;
void dfs(int x,int fa){
	f[x][0]=0;
	f[x][1]=f[x][2]=INF;
	for(auto i:Adj[x]){
		if(i==fa) continue;
		dfs(i,x);
		f[x][2]=min(max(f[x][1],f[i][1]),max(f[x][2],f[i][2]+1));
		f[x][1]=min(max(f[x][0],f[i][1]),max(f[x][1],f[i][2]+1));
		f[x][0]=max(f[x][0],1+f[i][2]);
	}
	f[x][1]=min(f[x][1],f[x][0]);
	f[x][2]=min(f[x][1],f[x][2]);
}
void dfs1(int x,int fa){
	_for(j,1,1+f[1][2]) g[x][j][0]=1;
	for(auto i:Adj[x]){
		if(i==fa) continue;
		dfs1(i,x);
		_for(j,1,1+f[1][2]){
			g[x][j][2]=(g[x][j][2]*g[i][j-1][2]%p+g[x][j][1]*g[i][j][1])%p;
			g[x][j][1]=(g[x][j][1]*g[i][j-1][2]%p+g[x][j][0]*g[i][j][1])%p;
			g[x][j][0]=(g[x][j][0]*g[i][j-1][2])%p;
		}
	}
	_for(j,1,1+f[1][2]){
		g[x][j][1]+=g[x][j][0];
		g[x][j][2]+=g[x][j][1];
		g[x][j][2]%=p;g[x][j][1]%=p;
	}
}
signed main(){
//	freopen("*.in","r",stdin);
//	freopen("*.out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n>>m>>p;
    if(m!=n-1){
    	cout<<"-1\n-1",exit(0);
    }
    _for(i,1,m){
    	int u,v;
    	cin>>u>>v;
    	Adj[u].push_back(v);
    	Adj[v].push_back(u);
    }
    dfs(1,0);
    dfs1(1,0);
	cout<<f[1][2]<<'\n'<<g[1][f[1][2]+1][2];
	return 0;
}
```
