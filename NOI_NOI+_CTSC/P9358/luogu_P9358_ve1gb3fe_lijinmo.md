模拟赛遇到的，来写篇题解。

## 解析

我们考虑对 $m$ 分块。

可以把整个 $m$ 分成 $\lceil \sqrt m \rceil$ 块。$l_i,r_i$ 分别表示第 $i$ 块的左右端点。令 $zj_{i,j}$ 表示在第 $i$ 个块内从第 $j$ 个国家的第 $l_i$ 个节点出发，走到某个国家的第 $r_i+1$ 个节点时所在的国家。

如果有桥，我们就使用 `map` 存储。令 $v_{i,j}$ 表示第 $i$ 个国家在第 $j$ 个节点修建的桥指向的国家的编号。如果没有桥，就不加入 $v$。

对于修改，我们可以发现，由于每座桥上往同一个方向行走的英雄**有且仅有**一种出发的列。每次建造桥实际上就是把原本会走到 $(a,b)$ 和原本会走到 $(a+1,b)$ 的两个英雄互换了接下来的路线，也就是互换了终点。所以对于每个修改，我们分别从 $(a,b)$ 和 $(a+1,b)$ 回溯到他们在当前块 $i$ 内的起点 $(s,l_i)$ 和 $(t,l_i)$，然后把 $zj_{i,s}$ 和 $zj_{i,t}$ 交换即可。

对于询问，我们只需让这个英雄遍历所有的块即可。假设英雄在进入第 $i$ 个块时在第 $j$ 个国家，那么他出第 $i$ 个块时就在第 $zj_{i,j}$ 个国家，然后再以新的国家作为起点，去下一个块即可。

:::success[参考代码]
```cpp
#include<iostream>
#include<cmath>
#include<map>
using namespace std;
const int N=1e5+5,M=1e3+5;
int n,m,q;
int zj[M][N];
int kc;
int l[M],r[M],tot;
int sy[N];
map<int,int> v[N];
void build()
{
	kc=sqrt(m);
	for(int L=1;L<=m;L+=kc)
	{
		++tot;
		l[tot]=L;
		r[tot]=min(L+kc-1,m);
		for(int j=l[tot];j<=r[tot];j++)
		{
			sy[j]=tot;
		}
		for(int j=1;j<=n;j++)
		{
			zj[tot][j]=j;
		}
	}
}
void xg(int a,int b)
{
	int dk=sy[b];
	v[a][b]=a+1;
	v[a+1][b]=a;
	int s=a,t=a+1;
	for(int i=b;i>=l[dk];i--)
	{
		if(v[s].count(i))
		{
			s=v[s][i];
		}
		if(v[t].count(i))
		{
			t=v[t][i];
		}
	}
	swap(zj[dk][s],zj[dk][t]);
}
int query(int st)
{
	for(int i=1;i<=tot;i++)
	{
		st=zj[i][st];
	}
	return st;
}
int main()
{
	cin>>n>>m>>q;
	build();
	while(q--)
	{
		int op,a,b;
		cin>>op>>a;
		if(op==1)
		{
			cin>>b;
			xg(a,b);
		}
		else
		{
			cout<<query(a)<<"\n";
		}
	}
	
	return 0;
}
```
:::
