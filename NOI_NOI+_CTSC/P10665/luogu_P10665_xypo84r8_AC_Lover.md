### [P10665 [AMPPZ2013] Bytehattan](https://www.luogu.com.cn/problem/P10665)

首先引入对偶图的概念，可以看做将原图拍在一个平面上，由原图中的边划分成的若干平面间建立一个新图，连边规则是原图的一条边两侧的平面要连一条边：

![Dual-graph.png](https://s2.loli.net/2025/09/28/65schBTP7yoAYpW.png)

如图，由几个色块和黄色边构成的就是原图的对偶图。

![P10665.png](https://s2.loli.net/2025/09/28/UzYgicQWfPGk6VM.png)

如上是平面图建立的对偶图。

对偶图有比较多的性质，比如 最大流 $=$ 最小割 $=$ 对偶图最短路。此处的性质是，对于对偶图上的任意一个环，记其在原图中对应的边集为 $S$，则 $S$ 是原图的一个割，也即将 $S$ 中的所有边删去后原图会不连通。

对于此题有什么用？我们发现原来在平面图上的删边操作，可以看做对偶图上**合并两个连通块**，如何判断是否被割开？由性质，如果此时出现环说明被割开，因此如果合并前两个连通块已经连通，那么就形成环。

所以我们通过对偶图将原来的删边变成加边，即可用并查集简单维护。具体的，我们将每个格点对应的面定为其右下角的一块，每次操作时合并即可。

:::info[代码]
```cpp
#include <bits/stdc++.h>

using namespace std;

const int N=1510,T=5000010;
int n,Q;
int bid(int x,int y) { return x*(n+1)+y; }
int p[T];
int find(int x) { return p[x]==x ? x : (p[x]=find(p[x])); }
bool merge(int x,int y)
{
	int px=find(x),py=find(y);
	if (px==py) return false;
	p[px]=py; return true;
}

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	
	cin >> n >> Q;

	for (int i=0;i<=n;i++)
	{
		for (int j=0;j<=n;j++)
		{
			if ((!i || i==n) || (!j || j==n)) p[bid(i,j)]=bid(0,0);
			else p[bid(i,j)]=bid(i,j);
		}
	}
	
	int lst=1;
	while (Q--)
	{
		int a,b; char op;
		int ta,tb; char top;
		cin >> a >> b >> op >> ta >> tb >> top;
		if (!lst) { a=ta,b=tb,op=top; }
		
		if (op=='E')
		{
			// (a,b-1) -> (a,b)
			//cout << "merge " << a << " " << b-1 << " " << a << " " << b << "\n";
			lst=merge(bid(a,b-1),bid(a,b));
		}
		else
		{
			// (a-1,b) -> (a,b)
			//cout << "merge " << a-1 << " " << b << " " << a << " " << b << "\n";
			lst=merge(bid(a-1,b),bid(a,b));
		}
		cout << (lst ? "TAK" : "NIE") << "\n";
	}
	return 0;
}

```
:::
