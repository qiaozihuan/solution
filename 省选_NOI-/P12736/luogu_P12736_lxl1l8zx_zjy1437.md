# P12736 \[POI 2016 R2] 圣诞灯链 Christmas chain 题解

[题目传送门](https://www.luogu.com.cn/problem/P12736)

## 题意简述

需要构造一个长度为 $n$ 的颜色序列，满足给定的 $m$ 条限制。对于每一条限制给出 $a_i,b_i,l_i$，要求序列中 $[a_i,a_i+l_i-1]$ 与 $[b_i,b_i+l_i-1]$ 的颜色对应相同。最大化序列中的颜色数量。

$n,m \leq 5 \times 10^5$。

## 题目解法

首先可以想到将序列中的每一位抽象成一个点，对于每一条限制中的点的区间一一对应连边，最后求出连通块的个数即可。连通性可以使用并查集来维护，时间复杂度 $O(nm)$。

然后考虑优化。发现可以一次批量连一段区间（使用类似懒标记的方法），最后再统一下传标记。具体操作就是把要连边的区间拆成若干个长度为 $2^k$ 的区间，这些区间批量连边。

具体地，将 fa 数组改为 $\text fa_{i,j}$ 表示从 $i$ 开始往后 $2^j$ 个点的父亲，每次连边时将 $l_i$ 拆成若干个长度为 $2^k$ 的区间，在并查集中连边。最后按 $j$ 从大到小遍历，将 $\text fa_{i,j}$ 中记录的父亲下传给 $\text fa_{i,j-1}$ 和 $\text fa_{i+2^{j-1},j-1}$。统计答案时，只需要统计 $\text fa_{i,0}$ 对应有多少个祖先即可。时间复杂度 $O(m \log n)$。

AC Code:

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=5e5+5;
int n,m,fa[20][maxn];
bitset<maxn> vis;
int find(int x,int k)
{
	return fa[k][x]==x?x:fa[k][x]=find(fa[k][x],k);
}
void merge(int x,int y,int k)
{
	int fx=find(x,k),fy=find(y,k);
	if(fx==fy)
		return;
	fa[k][fx]=fy;
}
int main()
{
	cin>>n>>m;
	for(int j=0;j<=20;j++)
	{
		for(int i=1;i+(1<<j)-1<=n;i++)
		{
			fa[j][i]=i;
		}
	}
	int a,b,l;
	for(int i=1;i<=m;i++)
	{
		cin>>a>>b>>l;
		for(int j=20;j>=0&&l;j--)//把l拆成若干个长为2^k的区间
		{
			if((1<<j)<=l)
			{
				merge(a,b,j);
				a+=(1<<j),b+=(1<<j);
				l-=(1<<j);
			}
		}
	}
	for(int j=20;j>0;j--)//下传
	{
		for(int i=1;i+(1<<j)-1<=n;i++)
		{
			int f=find(i,j);
			merge(i,f,j-1);
			merge(i+(1<<(j-1)),f+(1<<(j-1)),j-1);
		}
	}
	int ans=0;
	for(int i=1;i<=n;i++)
	{
		int f=find(i,0);
		if(!vis[f])
		{
			vis[f]=1;
			ans++;
		}
	}
	cout<<ans<<endl;
	return 0;
}
```
