## 思路

发现如此巨大的时限，考虑分块。

首先，这个环可以拆成序列，将 $l>r$ 的部分拆成两个区间$[l,n],[1,r]$ 即可。

观察一次“限时促销”带来的影响。容易发现，一个价格为 $P$ 的寿司进入区间 $[l,r]$ 后，最终换出来的价格要么还是 $P$，要么是该区间的最大值，也就是 $\max(P,\max_{i=l}^r X_i)$。

于是将序列分块。对于整块，发现需要加一个数、删最大值、求当前区间内最大值。维护一个大根堆即可。

然后发现当一个块作为整块出现以后由于没有动态更新 $X$，再作为散块计算时会出现问题。首先我们可以对每个块打标记，记录新被换进去的数有哪些。然后可以略微手玩一下，这里以 $X=(7,9,2,10),tag=(1,3,4)$ 为例，首先容易发现的是 $tag$ 内交换的执行顺序对最终结果无影响，可以钦定 $tag$ 内从小到大依次执行：

- 第一次：$X=(1,7,2,9)$；
- 第二次：$X=(1,3,2,7)$；
- 第三次：$X=(1,3,2,4)$。

我们发现，最终交换完的结果，相当于依次遍历 $X$ 中元素，每次在 $tag$ 中加入 $X_i$，并将 $X_i$ 赋为当前 $tag$ 内最小值，并在 $tag$ 中删除这个最小值的过程。也就是加一个数、删最小值、求当前区间内最小值。发现这刚好是小根堆可以维护的东西。

这样我们就得到了新的 $X$。然后散块就可以直接暴力了。

时间复杂度 $O(q\sqrt n \log n)$。

## 代码

:::success[[JOISC 2016] 回转寿司 / Sushi]
```cpp
#include <bits/stdc++.h>
// #include <bits/extc++.h>
// #define int long long
#define INLINE inline __attribute__((always_inline))
#define __BEGIN_MULTITEST__ \
		signed T; \
		cin>>T; \
		while(T--) \
		{
#define __END_MULTITEST__ }
using ll=long long;
using ull=unsigned long long;
using i128=__int128;
using pii=std::pair<int,int>;
using namespace std;
// using namespace __gnu_cxx;
// using namespace __gnu_pbds;
const int N=4e5+5,B=600;
int n,m;
int L[N/B+5],R[N/B+5],a[N],id[N];
priority_queue<int> q[N/B+5];
priority_queue<int,vector<int>,greater<int>> tag[N/B+5];
void _Update(int x,int l,int r,int &k)
{
	for(int i=L[x];i<=R[x];i++)
	{
		tag[x].emplace(a[i]);
		a[i]=tag[x].top();
		tag[x].pop();
	}
	for(int i=L[x];i<=R[x];i++) q[x].pop();
	priority_queue<int,vector<int>,greater<int>> emp;
	tag[x].swap(emp);
	for(int i=l;i<=r;i++) if(a[i]>=k) swap(a[i],k);
	q[x]=priority_queue<int>(a+L[x],a+R[x]+1);
}
int _Query(int l,int r,int x)
{
	if(id[l]==id[r]) _Update(id[l],l,r,x);
	else
	{
		_Update(id[l],l,R[id[l]],x);
		for(int i=id[l]+1;i<id[r];i++)
			if(q[i].top()>=x)
			{
				int v=q[i].top();
				q[i].pop();
				q[i].emplace(x);
				tag[i].emplace(x);
				x=v;
			}
		_Update(id[r],L[id[r]],r,x);
	}
	return x;
}
signed main()
{
	cin.tie(nullptr)->sync_with_stdio(false);
	// __BEGIN_MULTITEST__
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) id[i]=(i+B-1)/B,q[id[i]].emplace(a[i]);
	for(int i=1;i<=id[n];i++) L[i]=(i-1)*B+1,R[i]=min(i*B,n);
	while(m--)
	{
		int l,r,x;
		cin>>l>>r>>x;
		if(l<=r) cout<<_Query(l,r,x)<<'\n';
		else cout<<_Query(1,r,_Query(l,n,x))<<'\n';
	}
	// __END_MULTITEST__
	return 0;
}
```
:::
