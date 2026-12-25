容易发现，对于环上的相邻差的绝对值最小化问题，我们将 $c$ 从小到大排列一定最小化。此时答案为 $(\sum_{i=1}^m V_{k_{i}})-2(C_{k_m}-C_{k_1})$。

那么我们可以将 $C$ 从小到大排序，考虑我们若钦定了 $C$ 的最小值 $C_l$ 和最大值 $C_r$，那么相当于我们必须选择 $l,r$，同时为了最大化，我们应该选择区间 $[l,r]$ 内的 $V$ 的前 $m$ 大值。

发现这个必须选择 $l,r$ 其实可以不用管。因为若我们没有取到 $l$ 或者 $r$，则一定会在更小的区间 $l\le a\le b\le r$ 统计到答案。

于是，一个区间的代价函数 $w(l,r)$ 就定义为 $(\sum_{i\in S}V_i)-2(C_r-C_l)$，其中 $S$ 为区间 $[l,r]$ 的前 $m$ 大值组成的集合。

难以优化，不妨考虑四边形不等式求最大值。需要证明条件 $w(l,r)+w(l+1,r-1)\le w(l+1,r)+w(l,r-1)$。容易发现 $C$ 的项之和是相同的，然后 $V$ 这一项在不等式右侧自由度更大，所以等式是成立的（想要精细证明就是分讨，此处略去）。

使用决策点单调性分治，即可在 $O(n\log^2 n)$ 时间复杂度内求出最大值。具体的，由于代价函数左右端点移动距离是 $O(n\log n)$ 的，所以我们可以用 set 维护区间前 $m$ 大值。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const LL N=2e5+10,inf=1e18;
LL n,m,ans=-inf,sum;
struct zxz { LL v,c; }a[N];
bool cmp(zxz a,zxz b) { return a.c<b.c; }
multiset<int> mn,mx;
void add(LL x)
{
	mx.insert(x=a[x].v); sum+=x;
	if((LL)mx.size()>m) sum-=*mx.begin(),mn.insert(*mx.begin()),mx.erase(mx.begin());
}
void del(LL x)
{
	x=a[x].v; auto it=mn.find(x);
	if(it!=mn.end()) mn.erase(it);
	else
	{
		it=mx.find(x),sum-=x,mx.erase(it);
		if(!mn.size()) return;
		it=mn.end(); it--;
		mx.insert(*it),sum+=*it,mn.erase(it);
	}
}
LL zl=1,zr=0;
LL w(LL l,LL r)
{
	while(zr<r) add(++zr);
	while(zl>l) add(--zl);
	while(zr>r) del(zr--);
	while(zl<l) del(zl++);
	if((int)mx.size()<m) return -inf;
	return sum-2*(a[r].c-a[l].c);
}
void solve(LL l,LL r,LL k_l,LL k_r)
{
	if(l>r||k_l>k_r) return;
	LL k=k_l,res=-inf,mid=(l+r)>>1;
	for(int i=k_l;i<=min(k_r,mid)&&w(i,mid)!=-inf;i++)
		if(res<w(i,mid)) k=i,res=w(i,mid);
	ans=max(ans,res);
	solve(l,mid-1,k_l,k);
	solve(mid+1,r,k,k_r);
}
int main()
{
//	freopen("P14349_78.in","r",stdin);
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=n;i++) scanf("%lld%lld",&a[i].v,&a[i].c);
	sort(a+1,a+n+1,cmp);
	solve(1,n,1,n); printf("%lld",ans);
	return 0;
}
```
