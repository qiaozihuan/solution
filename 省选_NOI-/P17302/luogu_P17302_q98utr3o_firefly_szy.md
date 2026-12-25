是不是不应有蓝/yiw。

## 思路

只有满足 $c >b$ 的优惠券才可能被使用，这是显然的。

考虑一张券能发挥最大效果，当且仅当物品价格大于等于这张券能减掉的价格。贪心地，优先使用减价能力强的券，所以对有用的优惠券按 $c$ 从大到小排序。

因为要让券发挥最大效果，那么物品也是优先选价格高的，所以把纪念品价格扔进大根堆。

遍历每张优惠券时，取出堆内最大价格 $x$：

- 若券的价格 $b \ge x$，则购买这张券不会带来正收益，直接跳过；

- 否则用这张券去抵扣 $x$：
  - 支付该纪念品抵扣后的价格 $ \max(x-c, 0)$；
  - **一张券的价格是可以被其他券抵扣的**。购买这张券本身需要 $b$ 的价格，因此把 $b$ 作为一个新的待购买物品放入堆中。

最后堆中剩余的所有物品价格之和就是答案。

时间复杂度 $O((n+m) \log n)$。

## 代码

::::success[192ms]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define pii pair<int,int>
#define fir first
#define sec second
int n,m;
int a[500005],b[500005],c[500005];
inline void solve(){
	cin>>n>>m;
	rep(i,1,n) cin>>a[i];
	rep(i,1,m) cin>>b[i];
	rep(i,1,m) cin>>c[i];
	priority_queue<int> pq;
	rep(i,1,n) pq.push(a[i]);
	vector<pii> g;
	rep(i,1,m){
		if(c[i]>b[i]) g.push_back({c[i],b[i]});
	}
	sort(g.begin(),g.end(),[](pii x,pii y){
		if(x.fir!=y.fir) return x.fir>y.fir;
		return x.sec<y.sec;
	});
	int ans=0;
	for(auto e:g){
		if(pq.empty()) break;
		int cv=e.fir,bv=e.sec;
		int x=pq.top();
		if(bv>=x) continue;
		pq.pop();
		ans+=max(0ll,x-cv);
		pq.push(bv);
	}
	while(!pq.empty()){
		ans+=pq.top();
		pq.pop();
	}
	cout<<ans<<'\n';
}
signed main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int _T=1; 
	cin>>_T;
	while(_T--) solve();
	return 0;
}
/*
沸雪银壶煮相思
满目相思压低枝
宣纸染墨 滴落肺腑几句诗
关山难越时人皆知
*/
```
::::

## 题外话

保证全文的每一个字符都是手打的。
