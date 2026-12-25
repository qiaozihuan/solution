### Solution
提供一种好写的做法。考虑问题的本质，初始位置视作区间 $[a,b]$，每次可以在 $[a,b)$ 中选择一个点 $x$，然后通过边 $(x,y)\space (y<a)$ 向左边拓展区间变为 $[y,b]$，右边同理。问是否存在方案使得 $a\le c$ 且 $b\ge d$。

容易发现这样拓展的顺序是不重要的，因为区间只会不断变大，所以原来可以用来拓展的边要么之后也可以，要么被区间完全包含。设 $[L_{l,r},R_{l,r}]$ 表示初始区间为 $[l,r]$，不断拓展最终能得到的区间。观察可得结论：
$$
L_{l,r}=\min_{l\le i<r} L_{i,i+1}\\
R_{l,r}=\max_{l\le i<r} R_{i,i+1}
$$
其实就是这些区间的并集。

::::info[证明]
考虑归纳法，显然结论对 $l+1=r$ 的区间成立。对于其他区间 $[l,r]$，假设结论对于 $[l,r-1]$ 成立，设 $\alpha=[L_{l,r-1},R_{l,r-1}]$。考虑 $[l,r]$ 拓展为 $[L_{l,r},R_{l,r}]$ 的过程，找到第一次拓展使得拓展到 $\alpha$ 外，如果是左侧，则边一定形如 $(r-1,x)$；若在右侧，则形如 $(r,x)$。无论哪种情况，显然都是可以通过 $[r-1,r]$ 作为初始区间拓展到的。之后同理，对于每次在 $\alpha$ 外的拓展，一定可以通过 $[r-1,r]$ 作为初始区间拓展到，所以 $[L_{l,r},R_{l,r}]=[L_{r-1,r},R_{r-1,r}]\lor \alpha$ 一定成立。
::::
有了这个结论，我们只需要计算每个 $[L_{i,i+1},R_{i,i+1}]$，查询时做个 RMQ 即可。我们称一次扩大为向左右各拓展一次，显然不会超过 $O(n)$ 次。但由于要对每个起点做计算，所以不能暴力扩大。考虑倍增，从小到大枚举 $i$，并对每个起点计算扩大 $2^i$ 次的结果。枚举起点，设它在 $i-1$ 层中的区间为 $[l,r]$，则它在第 $i$ 层中的区间就为，所有在 $[l,r]$ 中的起点在 $i-1$ 层对应的区间，取并集。这里的正确性证明和刚才类似，第 $i$ 层的区间**至少**扩大了 $2^i$ 次，这里又不要求恰好，所以算完前 $\lceil \log n\rceil$ 层就行了。

实现就是对于每层每个起点更新，计算方法是对上一层做 RMQ，ST 表即可。最终复杂度 $O(n\log^2n+q)$，但因为常数小所以比不少单 $\log$ 跑的快。
### Code
```cpp
#include <iostream>
#include <cstdio>
#include <vector>
#include <cmath>
using namespace std;
inline int read()
{
	char c=getchar();
	int f=1,x=0;
	while(c<'0'||c>'9')
	{
		if(c=='-') f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9')
	{
		x=(x<<1)+(x<<3)+(c^'0');
		c=getchar();
	}
	return x*f;
}
void print(int x)
{
	if(x<0)
	{
		putchar('-');
		x=-x;
	}
	if(x>9) print(x/10);
	putchar(x%10+'0');
}
const int N=2e5+5;
int pw[25],lg[N];
void init()
{
	for(int i=0;i<=20;i++) pw[i]=(1<<i);
	for(int i=2;i<N;i++) lg[i]=lg[i/2]+1;
}
int n,m,q,f[N],g[N],F[18][N],G[18][N];
inline int qryf(int l,int r){int o=lg[r-l+1];return min(F[o][l],F[o][r-pw[o]+1]);}
inline int qryg(int l,int r){int o=lg[r-l+1];return max(G[o][l],G[o][r-pw[o]+1]);}
void build()
{
	for(int i=1;i<=n;i++) F[0][i]=f[i],G[0][i]=g[i];
	for(int i=1;i<=17;i++)
		for(int j=1;j+pw[i]-1<=n;j++) F[i][j]=min(F[i-1][j],F[i-1][j+pw[i-1]]),G[i][j]=max(G[i-1][j],G[i-1][j+pw[i-1]]);
}
int main()
{
	init(),n=read()-1,m=read();
	for(int i=1;i<=n;i++) f[i]=i,g[i]=i+1;
	while(m--)
	{
		int x,y;x=read(),y=read();
		if(x<y) g[x-1]=max(g[x-1],y);
		else f[x]=min(f[x],y);
	}
	for(int i=1;i<=18;i++)
	{
		build();
		for(int j=1;j<=n;j++){int l=f[j],r=g[j];f[j]=qryf(l,r-1),g[j]=qryg(l,r-1);}
	}
	build();
	q=read();
	while(q--)
	{
		int sx,sy,tx,ty;sx=read(),sy=read(),tx=read(),ty=read();
		int l=sx,r=sy;sx=qryf(l,r-1),sy=qryg(l,r-1);
		if(sx<=tx&&sy>=ty) puts("YES");
		else puts("NO");
	}
	return 0;
}
```
