感觉大家说的很有道理。

有一个 $O(n^2)$ 的简单 DP $f_i=\min_{0\leq j<i}\{f_j+\max\times \min\}$，然后考虑优化。

首先贪心地考虑这样一件事情，如果序列中的数都是同号的，那么我们不进行划分是不是最优的。证明的话简单就假设区间最小值和最大值是 $a_p$ 和 $a_q$，当我们进行划分的时候，会有一个大于等于 $a_p$ 的数去和 $a_q$ 匹配，这样答案一定是不优的。那么就大概证明完了吧。

现在我们的序列一定存在某两个数异号了。那么我们划分的时候，一定会贪心地让每一个划分出来的序列都拥有一个正数，一个负数。具体证明的话就考虑将一个带异号对的子段拆出来一个同号段，根据上一段的说明，另一个异号段的答案一定不会变小，然而同号段的贡献又是正的，所以答案不会变优这样子。这个东西并不是很有用。

感觉我都在说废话。

所以当一个子段处于最优状态的时候，一定会尽可能缩小自身长度去给它两边的子段，即可以缩小到它的两个极值的位置上去。首先这个操作是不会让答案变劣的，具体证明的话前两段已经说明了。

因此划分的终态一定是若干个子段，每个子段的左右端点是这个子段的最值。

讲了这么久，我们将问题转变成了选择若干个子段，每子段的贡献使其左右端点的乘积。于是转移方程变为了 $f_i=\min\{f_{i-1},f_j+a_{j+1}\times a_i\}$，即按选不选择 $i$ 分两种情况。

这个东西是可以简单李超线段树优化的，做到 $O(n\log n)$。

::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll M=1e6,N=1e6+5,INF=1e18;
ll pos,a[N],f[N],t[8*N];
struct line
{
	ll k,b,id;
	line(ll a=0,ll b=INF,ll c=0):k(a),b(b),id(c){}
	inline ll F(ll x){return k*x+b;}
}ln[N];
inline bool check(ll id1,ll id2,ll x)
{
	ll f1=ln[id1].F(x),f2=ln[id2].F(x);
	return f1==f2?id1<id2:f1<f2;
}
void insert(ll x,ll l,ll r,ll id)
{
	ll mid=(l+r)>>1;
	if(check(id,t[x],mid))swap(t[x],id);
	if(l==r)return;
	if(check(id,t[x],l))insert(x*2,l,mid,id);
	else if(check(id,t[x],r))insert(x*2+1,mid+1,r,id);
}
ll query(ll x,ll l,ll r,ll d)
{
	if(l==r)return t[x];
	ll ans=t[x],mid=(l+r)>>1;
	if(d<=mid){ll ls=query(x*2,l,mid,d);if(check(ls,ans,d))ans=ls;}
	else {ll rs=query(x*2+1,mid+1,r,d);if(check(rs,ans,d))ans=rs;}
	return ans;
}
int main()
{
	ll n;
	scanf("%lld",&n);
	for(ll i=1;i<=n;i++)scanf("%lld",&a[i]);
	ln[++pos]={a[1],f[0],1},insert(1,-M,M,1);
	ll mx=*max_element(a+1,a+1+n),mn=*min_element(a+1,a+1+n);
	if(mx<0||mn>0)return printf("%lld\n",mn*mx),0;
	for(ll i=1;i<=n;i++)
	{
		f[i]=min(f[i-1],ln[query(1,-M,M,a[i])].F(a[i]));
		ln[++pos]={a[i+1],f[i],pos},insert(1,-M,M,pos);
	}
	printf("%lld\n",f[n]);
	return 0;
}
```

::::
