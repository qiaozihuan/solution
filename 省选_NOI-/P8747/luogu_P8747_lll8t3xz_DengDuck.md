来看看又好写又好想又好调的 Bitset + 值域分块 做法。只有 800 B!

不难想到这题应该有个分界点 $M$，使得 $[1,M-1]$ 降序，$[M,n]$ 升序，那么我们只需要知道两边各有哪些数字还有分界点的位置就能确定当前的形态。

那么对于操作，如果没碰到分界点我们都不用管。

如果碰到了，我们可以考虑把一边的靠近分界点的一段给到另外一边。

如果我们计算出要给 $k$ 个数字，那么显然就是将最小的 $k$ 个数字给过去（因为两边都是越靠近分界点越小）。

考虑用 Bitset 维护值域分块，如果一整个块都要给过去就用位运算整个拷过去，如果只需要给一部分就一位一位查询。

然后我们直接查询即可，时间复杂度应该是 $\mathcal O(\dfrac{n^2}w+n\sqrt n)$ 的，时间也不劣，调了一下块长可以做到 140 ms。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int M=200;
const int N=505;
bitset<M>A[N],B[N];
int n,m,Mid;
inline void To(bitset<M>*B,bitset<M>*A,int t)
{
	for(int j=0;j<N&&t;j++)
	{
		int k=A[j].count();
		if(k<=t)B[j]|=A[j],t-=k,A[j].reset();
		else
		{
			for(int x=0;x<M&&t;x++)
				if(A[j][x])B[j][x]=1,A[j][x]=0,t--;
		}
	}	
}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)B[i/M][i%M]=1;
	Mid=1;
	while(m--)
	{
		int o,x;
		scanf("%d%d",&o,&x);
		if(o==1)
		{
			if(x>=Mid)continue;
			int t=Mid-x;
			To(B,A,t),Mid=x;
		}
		else
		{
			if(x<Mid)continue;
			int t=x-Mid+1;
			To(A,B,t),Mid=x+1;
		}
	}
	for(int i=N-1;i>=0;i--)
		for(int j=M-1;j>=0;j--)if(A[i][j])printf("%d ",i*M+j);
	for(int i=0;i<N;i++)
		for(int j=0;j<M;j++)if(B[i][j])printf("%d ",i*M+j);
}
```
