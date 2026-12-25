## 思路
因为它要给整个结果 $\times \frac{\pi}{2m}$，所以答案其实就是每一部分的 $r^2$ 加起来。

在圆上面操作显然不好操作，所以我们给它搞成一个平面。

至于怎么表示这个扇形，考虑差分。

大体思路的话我们先来看一下样例来引入：

![](https://pic1.imgdb.cn/item/67c810cfd0e0a243d40ca01f.png)

如图，所有被标记大于等于 2 的地方的 $r$ 的平方就是最终答案。但我们不从外往里数，我们从里往外数。你想：从外往里数 $k-1$ 层往后就是答案，那么从里往外就是数 $x-k$ 层就是答案。（$x$ 为总层数）

那我们就直接从里往外查询排名 $x-k$ 的是谁，然后把答案累加上去不就行了？

注意，这里是建立在差分的基础上的，如果这个扇形已经结束了你需要在数据结构删除它。

因为涉及到排名，这里考虑红黑树。

## 代码（by zhangshirui(1040353)）

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#define ll long long
using namespace std;
using namespace __gnu_pbds;
ll ans,n,m,k,s,t,r,xx=0;
vector<pair<ll,ll> > does[2000005];
tree<ll,null_type,less<ll>,rb_tree_tag,tree_order_statistics_node_update> tr;
ll fang(ll x){return x*x;}
int main(){
	ios::sync_with_stdio(0);
	cin>>n>>m>>k;
	while(n--){
		cin>>r>>s>>t;
		does[s+m].emplace_back(r,1);
		does[t+m].emplace_back(r,-1);
		if(s>t){
			does[0].emplace_back(r,1);
		}

	}
	for(int i=0;i<m*2;i++){
		for(auto p:does[i]){
			if(p.second==1)tr.insert((p.first<<22)+(xx++));
			else tr.erase(tr.lower_bound(p.first<<22));
		}
		if(tr.size()>=k)ans+=fang(*tr.find_by_order(tr.size()-k)>>22);
	}
	cout<<ans;
	return 0;
}
```

这就是这道题，思路十分简单但也算不上好想，代码难度也有的，蓝紫。
