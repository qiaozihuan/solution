## [P11383 [POI 2024/2025 R1] Sprawiedliwy podział](https://www.luogu.com.cn/problem/P11383)
容易发现，题解区存在大量水母学生。
### 思路
显然直接想并不好想，不妨从特殊数据着手。

注：Bajtyna 称作“甲”，Bitek 称作“乙”。
#### 子任务 1、2、4
暴力分。
#### 子任务 5
如果两人对每一件物品估价相同，我们需要什么策略使分组一定合法。

从直觉上有一个想法，就是将他们排序，然后逐一分配，不妨从这里入手，具体策略具体分析，而又因为是顺序考虑，所以说要求**每一步都要保证满足条件**。

##### 约定：
- 假设我们从大到小分配，并当前分配到第 $i$ 个数。
- $f(A)$ 表示当下甲的分组，$f(B)$ 同理。
- $k(A)$ 表示当下甲的分组中最小的数，$k(B)$ 同理。

先将条件表示出来：
$$f(B)-k(B) \le f(A)$$
$$f(A)-k(A) \le f(B)$$
当 $i=1$ 时，显然条件满足，那么此时第 $1$ 个数我们选择给任意一个。  
当 $i=n$ 时，我们假定 $f(A)<f(B)$ 且合法，那么对于现在手上的数我们显然放在 $f(A)$ 中更为恰当，此时有条件：
$$f(B)-k(B) \le f(A)+a_i$$
$$f(A) \le f(B)$$
显然都成立。

那么对于这个子任务，我们先从大到小排序，然后对于每一个当前的数我们都把它加到和最小的集合中，便可得到合法方案。

:::info[为什么我们选择从大到小排序？]
条件中要求删去的是最小的数，而如果采取别的排序方式则会让这个最小数的位置不可控，从直觉上来说就不好做。

而如果采取从大到小排序就能保证当下的数一定会成为加入集合的最小值。
:::

#### 正解
在子任务 5 中我们可以发现，对于两个分组即使交换位置同样满足条件，那么不妨把这个思路直接搬到正解解决掉一边的估价，此时已经分了两组，再把另一个人的每组估价和计算出来，最后直接把更大的给到那个人就行了。

:::info[Code]
```
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+10;
long long n,sa,sb,ta,tb;
struct wbx{
	long long a,b;
	long long bj,id;
}c[N];
int main(){
	cin>>n;
	for(int i=1;i<=n;i++)
		cin>>c[i].a;
	for(int i=1;i<=n;i++)
		cin>>c[i].b;
	for(int i=1;i<=n;i++)
		c[i].id=i;
	sort(c+1,c+1+n,[](wbx x,wbx y){return x.a>y.a;});
	for(int i=1;i<=n;i++){
		if(ta<tb) c[i].bj=1,sa+=c[i].b,ta+=c[i].a;
		else c[i].bj=0,sb+=c[i].b,tb+=c[i].a;
	}
	sort(c+1,c+1+n,[](wbx x,wbx y){return x.id<y.id;});
	int t=0;
	if(sa<sb) t=1;
	for(int i=1;i<=n;i++)
		cout<<(c[i].bj+t)%2<<" ";
	return 0;
}
```
:::
