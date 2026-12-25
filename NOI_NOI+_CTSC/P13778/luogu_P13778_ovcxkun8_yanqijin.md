比较好玩的题。分析了一会就会了。~~以前的我怎么这么菜，这都没场~~

不妨将其用数学分析一下。

假设现在选出了 $m$ 个答对了的数，设按顺序排列后答对的第 $i$ 个的值为 $a_i$。这显然并不会影响最优答案。

考虑假设第 $i$ 个答对的值在原顺序是第 $id_i$ 个，那么 $a_i=k-id_i+1+2(i-1)=k-id_i+2i-1$。

所以 $id_i=k-a_i+2i-1$。显然 $id_i$ 应当是递增的，所以 $id_i\le id_{i+1}$。并且 $id_1\ge1,id_m\le n$。

代换一下得到如下式子：

$$\begin{cases}a_1\le k \\a_m\ge k-n+2m-1 \\ a_{i+1}\le a_i+1 & \forall 1\le i<m\end{cases}$$

不难发现是充要的。

再分析一下，发现 $k-n+2m-1\le a_m\le a_{m-1}+1$，所以 $a_{m-1}\ge k-n+2m-2>k-n+2(m-1)-1$。

所以一个符合条件的序列 $a$ 在去掉最后一个数仍合法！说明答案有单调性。

那么考虑二分答案，然后贪心的去 $\text{check}$ 这个式子。

发现令 $a_i$ 上升是较困难的，让其下降却很容易，那就要尽量保持一个较大值。

不妨构造 $1,3$ 条件，然后 $\text{check}$ 第 $2$ 个条件是否满足，那就让 $a_m$ 尽量大。

随后将 $c$ 升序排序，将连续的满足 $c_i+1\le c_{i+1}$ 的 $i$ 划为一段。显然一个数只能由一些段内的数或大于它的数跳到。

找到一个 $p$ 满足为最大的 $\le k$ 的值的位置。如果从这个位置直接加 $m$ 次 $1$ 无法大于该段最大值，那 $a_m$ 就为 $c_p+m$。

否则若 $m$ 小于等于该段大小说明可以恰好跳到最大值，所以 $a_m$ 为该段最大值。

然后你只能被迫将段内所有数填入，然后找到第一个段在此段之前的段，跳到这个段，如果段的大小大于剩余应填的数量，$a_m$ 就为该段最大值。

否则将段内所有数填入，继续跳到第一个段在此段之前的段，重复下去。如果跳完所有段了还没有符合要求，那就不合法。

于是你就可以直接做到 $O(n\log n)$ 了。

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;
long long t,n,k,c[1000005],id[1000005];
bool check(long long o)
{
	long long p=0;
	for(int i=1;i<=n;i++) if(c[i]<=k) p=i;
	if(p==0) return 0;
	
	long long lst=0;
	for(int i=1;i<=n;i++) if(id[i]==id[p]) lst=i;
	
	long long u=c[lst]-c[p]+1;
	if(o<=u) return c[p]+o-1>=k-n+2*o-1;
	if(o<=lst-id[p]+1) return c[lst]>=k-n+2*o-1;
	long long num=o-(lst-id[p]+1);
	p=id[p]-1;
	while(p)
	{
		if(num<=p-id[p]+1) return c[p]>=k-n+2*o-1;
		num-=p-id[p]+1;
		p=id[p]-1;
	}
	return 0;
}
int main()
{
	read(t);
	while(t--)
	{
		read(n);read(k);
		for(int i=1;i<=n;i++) read(c[i]);
		sort(c+1,c+1+n);
		for(int i=1;i<=n;i++) id[i]=i;
		for(int i=1;i<n;i++) if(c[i+1]<=1+c[i]) id[i+1]=id[i];
		long long l=1,r=n,mid,res=0;
		while(l<=r)
		{
			mid=l+r>>1;
			if(check(mid))
			{
				res=mid;
				l=mid+1;
			}
			else r=mid-1;
		}
		write(res);
	}
	return 0;
}
```
