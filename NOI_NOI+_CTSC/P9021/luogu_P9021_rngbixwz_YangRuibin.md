## 初步探索

既然要满足一个子树，得把内部全点亮，那为何不先挑一个儿子的子树点满，再补足其它子结点与根呢？这样点完，最多能够使一条从叶子到根的链上的点得到满足。

既然最终要全部熄灭，那为何不先挑一个儿子，把它子树外的点全熄灭，再去管它呢？这样熄完，又能使另一条从根到叶子的链上的点得到满足。

也就是说，一个 $2 \times siz_x$ 次的操作序列，能够满足的点如下图标红的结构。

![一次满足的路径.png](https://cdn.luogu.com.cn/upload/image_hosting/321yfcdk.webp)

一个直接的想法是：每次找一个这种结构出来，剩下的点被分成了若干子树，再去递归处理。

然而，我发现根本无法一次性找出来，我试过各种贪心，基于直径、长链这种东西，都假了。

~~看来这个做法本质败类，而“败类永远是败类”~~，所以只能考虑 DP。

## DP 思路

先整理一下目前为止的有用信息。

1. 减少操作次数的根本原因在于以 $u$ 为根的特定结构中的点能够共用 $2 \times siz_u$ 的操作效果，结构之外的只能靠它们子树内部的子结构。
2. 一个结构被构建到了什么程度，关键在于当前结点往下有几个叶子节点在这个结构中。确定了叶子节点与根，当前结构内的点集就确定了。

定义 $f_{x,i} (i \in {0,1,2})$ 表示以 $x$ 为根的子树内，有 $i$ 个叶子节点属于它祖先延伸下来的结构，而不属于子树内部的结构，仅满足内部结构中的点的最小总代价（非内部结构点的代价包含在未来某个祖先 $u$ 的 $2 \times siz_u$ 次操作中）。

首先可以做一个容量为 $2$ 的小背包，求出当前结构从 $x$ 处分至多 $j$ 个杈，儿子的代价之和，记为 $g_j$。

那么 $f$ 的转移很简单。

$$
f_{x,0} = g_2 + 2 \times siz_x
$$

$$
f_{x,1} = g_1
$$

$$
f_{x,2} = g_2
$$

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int N=2e5+5;
const ll inf=1e18;
int n,siz[N];
ll f[N][3];
vector<int>edge[N];
void add(int x,int y)
{
	edge[x].push_back(y);
}
void dfs(int x)
{
	siz[x]=1;
	if(edge[x].empty())
	{
		f[x][0]=1;return;
	}
	ll g[3]={0};
	for(int to:edge[x])
	{
		dfs(to);
		siz[x]+=siz[to];
		for(int i=2;i>=0;i--)
		{
			g[i]+=f[to][0];
			if(i>=1)g[i]=min(g[i],g[i-1]+f[to][1]);
			if(i>=2)g[i]=min(g[i],g[i-2]+f[to][2]);
		}
	}
	f[x][0]=g[2]+siz[x];
	f[x][1]=g[1];
	f[x][2]=g[2];
}
int main()
{
	scanf("%d",&n);
	for(int i=2,x;i<=n;i++)
		scanf("%d",&x),add(x,i);
	dfs(1);
	printf("%lld",f[1][0]*2);
	return 0;
}
```
