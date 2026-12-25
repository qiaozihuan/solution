构造题先找上界。

对于正整数 $k$，$U=\{0,1,\cdots,2^k-1\}$，如果我们取出 $U$ 的一个非空子集 $S$，并要求 $\forall i,j\in T,i\oplus j \notin S$。

那么我们取出 $S$ 中的某个元素 $x$，令 $T=\{p\oplus x| p\in S\}$。那么 $|S|=|T|$ 且 $S\cap T=\varnothing$。

那么发现 $|S|\le 2^{k-1}$。

注意到构造为 $\{2^{k-1},\cdots,2^k-1\}$ 为可行方案。

当 $U$ 中的最大值从 $2^k-1$ 变为 $2^k-1+d$，那么考虑答案的增长量（$1\le d\le 2^k-1$）。

由于无论 $d$ 是多少，在 $U=\{0,1,\cdots,2^k-1+d\}$ 的子集 $U'=\{0,1,\cdots,2^k-1\}$ 中，其选择 $U'$ 内的元素最多选择 $2^{k-1}$ 个。所以我们只需要保证后面能够选得能够顶到上限即可。

当 $d\le 2^{k-1}$ 时，对于 $U\backslash U'$ 中的所有值都可以取。

当 $d>2^{k-1}$ 时，取 $U\backslash U'$ 的前 $2^{k-1}$ 小即可达到上界。

上述构造是合法的，因为其中任意两个数异或出来要么 $< 2^k$，要么 $\ge 2^k+2^{k-1}$。

记得特判一下 $n=1$ 的情况。

代码：

```cpp
using namespace std;

#define rep(i,s,t) for(long long i=(s);i<=(t);++i)

void solve()
{
	int n;cin>>n;
	if(n==1)
	{
		cout<<"1\n1\n";
		return ;
	}
	int P=__lg(n)-1;
	int st=(1<<P);
	int ed=min(st+(1<<(P+1))-1,n);
	cout<<ed-st+1<<'\n';
	rep(i,st,ed) cout<<i<<' ';
	cout<<'\n';
}
```
