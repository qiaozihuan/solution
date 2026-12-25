### $Description$

给定 $n$ 个灯和 $m$ 个约束，每个约束要求区间 $[x,x+l-1]$ 与 $[y,y+l-1]$ 内的灯对应位置颜色相同，求最后有几个连通块。

### $Solution$

首先可以想到**并查集**，暴力合并两个位置是 $O(nm\cdot \alpha(n))$ 的。当约束条件不是太多时（如 Subtask 2）这个方法可行，但是对于大数据则需更快的方法。

因为每次是一段区间的合并，故不用将每个位置单独拆出来。运用**倍增**的思想，用 $fa_{i,k}$ 表示从 $i$ 开始，长度为 $2^k$ 的区间的“祖先”，即 $i$ 所对应的那个位置。

1. 对于约束将其二进制拆分成 $O(\log n)$ 个小区间进行记录合并的信息。
2. 将 $fa_{i,k}$ 下传，直至 $k=0$ 为止。

具体地，考虑每一层（即 $k$ 的值）中，每个位置所对应的 $fa$ 是 “互不干扰” 的。就像用 ST表 求 RMQ 时 $[x,x+2^k-1]$ 与 $[y,y+2^k-1]$ 即便有重叠的区间也没有关系，本题中合并了 $[x+2^k-1]$ 与 $[y+2^k-1]$。

因为 $[x,x+l-1] \leftarrow [y,y+l-1]$ 与 $[x,x+p-1] \leftarrow [y,y+p-1]$ 并 $[x+p,x+l-1] \leftarrow [y+p,y+l-1]$ 等效，所以可以执行拆分的操作，且可以从上往下下传信息。

时间复杂度 $O(n \log n \cdot \alpha(n))$。

### $Code$
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
int n,m,fa[N][20];
int find(int x,int k)
{
	if(fa[x][k]==x) return x;
	return fa[x][k]=find(fa[x][k],k);
}
void merge(int x,int y,int k)
{
	fa[find(x,k)][k]=find(y,k);
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	
	cin>>n>>m;
	for(int k=19;k>=0;k--)
		for(int i=1;i<=n;i++)
			fa[i][k]=i;
	for(int i=1,x,y,l;i<=m;i++)
	{
		cin>>x>>y>>l;
		for(int k=19;k>=0;k--)
		{
			if((1<<k)<=l)
			{
				merge(x,y,k);
				x+=(1<<k),y+=(1<<k);
				l-=(1<<k);
			}
		}
	}
	for(int k=19;k>0;k--)
	{
		for(int i=1;i+(1<<k)-1<=n;i++)
		{
			merge(i,find(i,k),k-1);
			merge(i+(1<<k-1),find(i,k)+(1<<k-1),k-1);
		}
	}
	int ans=0;
	for(int i=1;i<=n;i++) ans+=find(i,0)==i;
	cout<<ans;
	return 0;
}
```

$P.S.$ [双倍经验](https://www.luogu.com.cn/problem/P3295)
