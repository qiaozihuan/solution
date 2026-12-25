这是我们模拟赛的 T1，于是我这场模拟赛坠完了。

正解的做法还是挺巧妙的。

# 1. 暴力

对于 $n \le 20$ 这 19 pts，我们直接用二进制枚举 Bajtyna 得到的物品，然后 $O(n)$ 遍历判断是否合法即可，时间复杂度为 $O(2^n n)$。

# 2. 特殊性质 $a_i=b_i$

设 Bajtyna 得到的数的集合为 $A$，Bitek 得到的数的集合为 $B$。

既然 $a_i=b_i$，我们不妨把 $b_i$ 也直接看作 $a_i$。因此我们需要找到一种构造方式满足 $\sum_{i\in A} a_i -\min_{i\in A} a_i \le \sum_{i\in B} a_i$ 且 $\sum_{i\in B} a_i -\min_{i\in B} a_i \le \sum_{i\in A} a_i$。

我们考虑对 $a_i$ 从大到小进行排序，设 $P$ 为当前 $\sum_{i\in A} a_i$ 的值，$Q$ 为当前 $\sum_{i\in B} a_i$ 的值。我们可以使用以下策略：从前往后依次枚举 $a_i$，若 $P\le Q$ 则将当前的 $a_i$ 分给 $A$，否则给 $B$。

为什么这种策略能满足我们前面得到的条件呢？我们尝试证明。

对于 $\min_{i\in A} a_i$，它一定满足 $\sum_{i\in A} a_i -\min_{i\in A} a_i \le Q$，否则因为 $P > Q$，$\min_{i\in A} a_i$ 这个值会分给 $B$。因为所有物品的 $a_i$ 都是正整数，所以 $Q \le \sum_{i\in B} a_i$，因此 $\sum_{i\in A} a_i -\min_{i\in A} a_i \le Q \le \sum_{i\in B} a_i$。对于 $\min_{i\in B} a_i$ 我们可以以同样的方式证明。于是我们就可以证明我们的构造方法满足我们前面得到的条件。

这种构造方法的时间复杂度为 $O(n\log n+n)$。

# 3. 由 $a_i = b_i$ 的构造推广出所有情况的构造

前面我们得到了 $a_i-b_i$ 这种特殊情况的构造，那我们怎么得到所有情况的构造呢？

我们考虑先对 $a_i$ 通过前面的构造方法得到 $A$ 和 $B$ 集合的元素。此时，根据前面得到的性质，如果我们交换 $A$ 集合和 $B$ 集合内的元素，$\sum_{i\in B} a_i -\min_{i\in B} a_i \le \sum_{i\in A} a_i$ 仍然成立，因此我们只需要计算出 $\sum_{i\in A} b_i$ 和 $\sum_{i\in B} b_i$ 的值，若 $\sum_{i \in A} b_i > \sum_{i\in B} b_i$ 则交换 $A$ 和 $B$ 集合内元素即可。

这种方法时间复杂度为 $O(n\log n+n)$，可以通过。

# 4. Code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=5e5;
struct st
{
	int a,b,id;
}a[N+5];
int n,ans[N+5];ll sum,sum2;
bool cop(st a,st b)
{
	return a.a>b.a;
}
void solve()
{
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>a[i].a;a[i].id=i;
	}
	for(int i=1;i<=n;i++)
	{
		cin>>a[i].b;
	}
	sort(a+1,a+n+1,cop);
	for(int i=1;i<=n;i++)
	{
		if(sum<=sum2) sum+=a[i].a;
		else sum2+=a[i].a,ans[a[i].id]=1;
	}
	sum=0,sum2=0;
	for(int i=1;i<=n;i++)
	{
		if(ans[a[i].id]) sum2+=a[i].b;
		else sum+=a[i].b;
	}
	for(int i=1;i<=n;i++)
	{
		cout<<(ans[i]^(sum2<sum))<<" ";
	}
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	int _=1;//cin>>_;
	while(_--) solve();
	return 0;
}
```
