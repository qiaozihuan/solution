## Solotion

数据范围不支持 DP，而普通的贪心并不能解决问题，考虑**反悔贪心**。

朴素的贪心是每次选择所有可选择点中收益最高的点，然后将它的邻居设为不可选择。记要求选择的点的个数为 $k$。显然 $k$ 增大时，这种算法会出问题——选择某个点的两个邻居的收益和可能要大于选择单个点的收益。

既然是贪心，用一个大根堆动态来存目前的最优操作。为了后续修正之前的选择、获取全局最优，要将**反悔的操作**存下来。选择要操作的节点 $u$ 后，删除它的左右节点，将它自己的权值改为 $v_{l_u}+v_{r_u}-v_u$，含义就是放弃之前选中的 $u$ 、转而选中其左右邻居的净收益。删除节点、查询左/右第一个未删除的节点，可以用一个双向链表来实现。

从反悔贪心模板题 [P1484 种树](https://www.luogu.com.cn/problem/P1484) 来的同学注意一个关键的小细节：应将 $v_0$ 和 $v_{n+1}$ 初始化为 $-in\!f$。

如果将 $v_0$ 和 $v_{n+1}$ 默认为 $0$，可能会使边界节点被“选中”而记入选择的节点数量。而本题要求**必须**选择 $k$ 个节点，导致实际选择的节点数量更小，答案偏大。设置为 $-in\!f$ 就可强制避免这种情况。

### Code
```cpp line-numbers
#include<bits/stdc++.h>
#define ll long long
#define pll pair<ll,ll>
using namespace std;

const int N=300010;

ll n,m,a[N];
ll l[N],r[N],v[N],del[N];
priority_queue<pll > q;

signed main(){
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++){
		l[i]=i-1;
		r[i]=i+1;
		v[i]=a[i];
		q.push({v[i],i});
	}
	v[0]=v[n+1]=-1e14;
	// 防止选中边界外节点 
	ll ans=0;
	for(int cnt=0;cnt<(n+1)/2;cnt++){
		ll u;
		do{
			u=q.top().second;
			q.pop();
		}while(del[u]);
		// 取出收益最大的节点 
		
		ans+=v[u];
		cout<<ans<<"\n";
		v[u]=v[l[u]]+v[r[u]]-v[u];
		// 将权值改为反悔当前操作的收益 
		
		del[l[u]]=1,del[r[u]]=1;
		r[l[l[u]]]=u;
		l[r[r[u]]]=u;
		l[u]=l[l[u]];
		r[u]=r[r[u]];
		// 删除左/右邻居节点
		
		q.push({v[u],u});
		// 新节点入队 
	}
	return 0;
}
```
