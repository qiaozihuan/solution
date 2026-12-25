## 题意
将一个长度为 $n$ 的序列划分成 $k$ 段（多次询问），每段的价值是段内最大值乘上最后一个数，求所有段价值之和的最大值。
## 分析

先看区间 $[l,r]$ 的价值这个式子

$$
\max_{l\le i\le r} a_i \times a_r
$$

对价值有贡献的只有最大值和区间的最后一个数，看上去贪，考虑贪心。注意到区间的最后一个数一定小于等于最大值，因此我们也许可以让最大值就是最后一个数。

证明：设区间最大值的位置是 $p$，如果 $p<r$，我们可以在在不减少段数的前提下把区间压缩成 $[l,p]$ 价值一定不劣，而且后面有更多数字供选择，因此区间贡献就是 $a_p^2\ge a_pa_r$。**注意，最后一个区间除外，它不能被压缩，最后一个位置一定是 $a_n$。**

于是问题转化为：选择若干个分界点 $p_1<p_2<\cdots<p_{k-1}$，使得每个分界点 $p_i$ 都是它所在段 $[p_{i-1}+1,p_i]$ 的最大值，贡献 $a_{p_i}^2$，最后一段为 $[p_{k-1}+1,n]$，贡献 $\max_{p_{k-1}<j\le n}a_j \times a_n$，预处理后缀最大值 $suf_j$ 就可以化简为 $suf_{p_{k-1}+1}\times a_n$。总价值就是：

$$
\sum_{i=1}^{k-1}a_{p_i}^2+suf_{p_{k-1}+1}\times a_n
$$

现在需要选择 $k-1$ 个分界点 $p_i$，使得上式最大。

最优解中的分界点一定是按 $a_i$ 排序后的前 $k-1$ 个大或去掉前 $k$ 大中下标最大者。调整法可以方便地证明这个结论。

## 实现
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const int N = 5e5 + 10;
LL a[N],suf[N],p[N],res[N];
bool cmp(int x,int y)
{
	return a[x] > a[y];
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	int t;
	cin>>t;
	while(t --)
	{
		int n,q;
		cin>>n>>q;
		for(int i = 1; i <= n; i ++) cin>>a[i],p[i] = i,res[i] = 0;
		suf[n + 1] = 0;
		for(int i = n; i >= 1; i --) suf[i] = max(suf[i + 1], a[i]);
		sort(p + 1, p + n + 1, cmp);
		LL s = 0,k = 0;
		for(int i = 1; i <= n; i ++)
		{
			s += a[p[i]] * a[p[i]];
			if(p[i] > k) k = p[i];
			res[i] = max(res[i],s - a[k] * a[k] + a[k] * a[n]);//不选下标最大的为关键点，因为它是最后一段里最大的 
			if(i < n) res[i + 1] = max(res[i + 1],s + suf[k + 1] * a[n]);//i 个全部作为分界点
		}
		while(q --)
		{
			int x;
			cin>>x;
			cout<<res[x]<<' ';
		}
		cout<<'\n';
	}
	return 0;
}
```
