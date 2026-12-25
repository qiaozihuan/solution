$O(nm \log nm)$ 神秘做法。

假设我们要从 $nm$ 个团子中找出一组。尝试分别找到 $n$ 种颜色第一次出现的位置。

对 $ \left [1,nm \right ]$ 二分找到最小的 $x_1$ 使得 $ \left [1,x_1 \right ] $ 中的团子可以制成至少一个串。

对 $ \left [1,x_1 - 1 \right ]$ 二分找到最小的 $x_2$ 使得 $ \left [1,x_2 \right ] \cup \left [x_1,x_1 \right ]$ 中的团子可以制成至少一个串。

以此类推，二分 $n$ 次后可以找到所有 $n$ 种颜色第一次出现的位置。证明考虑 $ \left [1,x_1 - 1 \right ]$ 一定包含了除 $x_1$ 的颜色以外的 $n - 1$ 种颜色，相当于规模更小的子问题。

把这 $n$ 个位置分为一组并删去，重复 $m$ 次即可找到所有的组。

但是这个做法大概需要 $10^5$ 左右的询问次数。

把 $nm$ 个团子随机重排，适当剪枝后，**把二分时的 $mid$ 改成靠近 $r$ 的五等分点**，就过了。适当调参（离 $r$ 更近）可以做到约 $3.7 \times 10^4$ 次。

一个可能的原因是 $ \displaystyle \frac{x_1}{n} $ 很小，因此后续二分时的答案都离右端点很近，使得复杂度接近 $O(nm \log m)$。

------------

代码很短。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define vi vector<int>
#define eb emplace_back
#define rep(i,l,r) for(int i=(l); i<=(r); ++i)
#define rep_(i,l,r) for(int i=(l); i>=(r); --i)
void Solve(int N,int M);
int Query(const vi &x);
void Answer(const vi &a);
mt19937_64 eng(1233);

constexpr int N=405,M=52;
int id[N*M],vis[N*M];
void calc(vi &v,int r)
	{ rep(i,1,r) v.eb(id[i]); }
void Solve(int n,int m)
{
	rep(i,1,n*m)
		id[i]=i;
	shuffle(id+1,id+1+n*m,eng);
	rep_(i,m,2)
	{
		int lim=(n-1)*i+1; vi w;
		rep_(j,n,1)
		{
			int l=j,r=lim-1,mid,ans=j;
			while(l<=r)
			{
				mid=(l+r*4)/5; vi v=w; calc(v,mid);
				(!Query(v))? (ans=mid+1,l=mid+1):r=mid-1;
			}
			w.eb(id[ans]),vis[id[ans]]=1,lim=ans-1;
		}
		Answer(w); int cnt=0;
		rep(j,1,n*i)
			if(!vis[id[j]])
				id[++cnt]=id[j];
	}
	vi v; calc(v,n);
	Answer(v);
}

#undef vi
#undef eb
#undef rep
#undef rep_
```
