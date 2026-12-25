链接：[P5952](https://www.luogu.com.cn/problem/P5952)。题意不再赘述。

先把这个网格抽象成一个图，$(i,j)$ 位置的格子对应的图中点的编号是 $m(i-1)+j$，这样对于每个格子都有唯一的点。

对于每一层，墙会把这一层分成几个连通块，我们从下往上一层一层处理，设 $f_i$ 为当前高度下，点 $i$ 所属连通块内的方案数。

我们遍历到一层，当这一层的水会把下面的几个连通块合起来的时候，我们可以用并查集来维护，考虑合并他们两个的答案。

设当前要合并 $u$ 的连通块和 $v$ 的连通块。$w$ 是他们两个之间墙的高度。$h_i$ 是点 $i$ 所属连通块的最高高度（可以理解为这个连通块连通的墙最高的一个的高度）。我们把 $u$ 合并到 $v$，则有：

$$ f_v=(f_u+w-h_u)(f_v+w-h_v) $$

怎么理解呢？因为 $h_i$ 存储的是这个连通块刚好连通的最高高度，也就是说在这个高度下，只要再增加高度，这个连通块里的所有格子就必须一块增加高度。$u$ 能增加的高度是 $w-h_u$，$v$ 同理，最后用乘法原理乘起来就行了。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=5e5+10,mod=1e9+7;
typedef long long ll;
typedef pair<int,int> pii;
int n,m,h;
struct edge{
	int u,v,w;
	edge(){}
	edge(int _u,int _v,int _w){u=_u,v=_v,w=_w;}
}e[N*2];
int tot;
bool operator<(edge x,edge y){return x.w<y.w;}
int fa[N],hi[N];
ll f[N];
void init(){for(int i=1;i<N;i++)fa[i]=i,f[i]=1;}
int find(int x){return fa[x]==x?x:fa[x]=find(fa[x]);}
int c(int x,int y){return (x-1)*m+y;}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>h;
	for(int i=1;i<=n;i++){
		for(int j=1;j<m;j++){
			int t;cin>>t;
			e[++tot]=edge(c(i,j),c(i,j+1),t);
		}
	}
	for(int i=1;i<n;i++){
		for(int j=1;j<=m;j++){
			int t;cin>>t;
			e[++tot]=edge(c(i,j),c(i+1,j),t);
		}
	}
	sort(e+1,e+1+tot);
	init();// 此处初始化了 fa 和 f 
	for(int i=1;i<=tot;i++){
		int fu=find(e[i].u),fv=find(e[i].v);
		if(fu==fv)continue;
		fa[fu]=fv;
		f[fv]=(f[fu]+e[i].w-hi[fu])*(f[fv]+e[i].w-hi[fv])%mod;
		hi[fv]=e[i].w;
	}
	int x=find(1);
	cout<<(f[x]+h-hi[x])%mod;
	return 0;
}
```
