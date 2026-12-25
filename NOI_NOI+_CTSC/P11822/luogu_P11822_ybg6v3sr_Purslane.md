# Solution

这也太难了吧。

先考虑怎么 $O(n^2)$ 做。显然你要把最后一个人单独分一组，然后取最短的后缀使得它比最后一个人高，以此类推。

发现你实际上在计算这样一个事情：给定 $r$ 和 $lim$，然后不断往前找。

所以考虑加一个记忆化：对于 $r$，如果 $lim$ 这个数之间已经算过了就直接返回值。

取阈值 $B$。显然 $lim$ 之和上一个端点与 $r$ 的距离有关。所以只有 $O(nB)$ 个长度 $\le B$ 的 $lim$，以及 $O(\dfrac{n^2}{B})$ 个长度 $\ge B$ 的 $lim$（因为它们互不相交）。所以可以做到 $O(n \sqrt n)$ 种状态。

直接做就是 $O(n \sqrt n \log n)$ 的了，可能可以拿到 $80$ 分。一种优化方式为，不用记忆化长度 $\ge \sqrt n$ 的限制；另一种优化方式为，打表发现给定 $r$ 查询的 $lim$ **几乎是单调递增的**。所以你只需要存一下上一次访问此处的 $lim$ 和答案即可。

贴一个后者的代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10;
int n,v[MAXN];
ll pre[MAXN],lst[MAXN];
pair<int,ll> mp[MAXN];
pair<int,ll> calc(int s,ll lim) {
	if(pre[s]<=lim) return {0,0};
	if(lst[s]==lim) return mp[s];
	int id=lower_bound(pre+1,pre+s+1,pre[s]-lim)-pre-1;
	auto pr=calc(id,pre[s]-pre[id]);
	return lst[s]=lim,mp[s]={pr.first+1,pr.second+1ll*(pr.first+1)*(id+1)};
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n; memset(lst,-1,sizeof(lst));
	ffor(i,1,n) cin>>v[i],pre[i]=pre[i-1]+v[i];
	ffor(i,1,n) {
		auto pr=calc(i,0);
		cout<<pr.second+1ll*(pr.first+1)*(i+1)<<' ';	
	}
	return 0;
}
```
