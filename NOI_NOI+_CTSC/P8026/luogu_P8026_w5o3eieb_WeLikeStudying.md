这个做法真的好妙，发篇题解记录下。
### [题意](https://www.luogu.com.cn/problem/P8026)
给定 $d$ 张 $n$ 个点的图和 $m$ 次加边操作（每次只在某个图上加边），求每次操作后在 $d$ 张图上都连通的点对个数，$d\le 200,n\le 5\times 10^3,m\le 10^6$ 。

### 分析
如果只有一张图，使用并查集，每个节点都有自己的祖先，如果最后第 $i$ 个节点有 $a_i$ 个节点做它的祖先，那么答案就是：
$$\sum_{i=1}^na_i^2$$
如果更改一个节点的祖先，我们可以 $O(1)$ 更新这个数值。

那么连边会改变一些节点的祖先情况，但是，只要我们连两个集合的时候，始终只更新小的那个集合，而不变动大的集合，这就是启发式合并，时间复杂度为 $O(m\log n)$。

那么考虑在 $d$ 张图上一起的情况，还是一样的操作，问题变成了维护一个长度为 $d$ 的数列的相等情况，但是，直接这样做时间复杂度至少是 $\Omega(dm\log n)$（因为更新是 $O(d)$），过不了。

但是虽然数列长度为 $d$，但是更新只是更新一张图，采用哈希算法维护数列的相等关系，关于哈希函数，我这里采用随机赋权重异或的方法，毕竟只是维护数列相等，这样错误率低（因为可以开 long long），更新也是 $O(1)$，时间复杂度 $O((dn+m)\log n)$。

### 代码

```cpp
#include<bits/stdc++.h>
#define up(a,b,c) for(int a=b;a<=c;++a)
const int D=201,N=5001;
using ll=unsigned long long;
using namespace std;
int d,n,m,k,f[D][N],sz[D][N],ans;
mt19937_64 rnd;
ll h[N],w[D][N];
unordered_map<ll,int>gg;
vector<int>to[D][N];
void add(ll u,int w)
{
	ans+=(2ll*gg[u]+w)*w,gg[u]+=w;
}
void cfa(int u,int v)
{
	add(h[v],-1),h[v]^=w[k][f[k][v]]^w[k][u],
	f[k][v]=u,to[k][u].push_back(v),add(h[v],1);
}
void tog(int u,int v)
{
	u=f[k][u],v=f[k][v];
	if(u==v)return;
	if(sz[k][u]<sz[k][v])swap(u,v);
	sz[k][u]+=sz[k][v];
	for(int z:to[k][v])cfa(u,z);
	to[k][v].clear();
}
int main()
{
	scanf("%d%d%d",&d,&n,&m);
	up(i,1,d)up(j,1,n)
		h[j]^=w[i][j]=rnd(),f[i][j]=j,sz[i][j]=1,to[i][j].push_back(j);
	up(i,1,n)add(h[i],1);
	while(m--)
	{
		int u,v;scanf("%d%d%d",&u,&v,&k),tog(u,v),printf("%d\n",ans);
	}
	return 0;
}
```
### 易错点
唯一易错的就是这题卡常。

先开 O2 优化。

当你大数据还是都不过的时候，你大概率在程序中使用了 `cin` 或 `cout`，你可以采取如下方法。
- 用 `fread`，`fwrite`快读快输：最快速的通过方法，[代码](https://www.luogu.com.cn/paste/5tlvjtbf)。
- 用 `getchar`，`putchar`快读快输：第二快速的通过方法，[代码](https://www.luogu.com.cn/paste/5xrapazd)。
- 坚持用 `cin` 和 `cout`：别用 `endl` 和 `fflush`，在主函数开头加上 `ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);`，第三快速，[代码](https://www.luogu.com.cn/paste/5n3qikoj)。
- 用`scanf` 和 `printf`：也能过，[代码](https://www.luogu.com.cn/paste/95twnf3f)。
