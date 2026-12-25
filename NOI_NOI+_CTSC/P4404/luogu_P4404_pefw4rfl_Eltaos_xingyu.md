[快](https://www.luogu.com.cn/problem/P4404)[来](https://www.luogu.com.cn/problem/P2088)[有](https://www.luogu.com.cn/problem/SP688)[六](https://www.luogu.com.cn/problem/P3419)[倍](https://www.luogu.com.cn/problem/CF802A)[经](https://www.luogu.com.cn/problem/CF802B)验！！！！

## 题目描述

一个背包能装 $k$ 个物品，现在有 $n$ 件物品，$m$ 次需求。对于每次需求，如果需求的物品不在背包里（称为 `缺失` ），若背包已满，则需用背包里的一件东西来换，否则直接装进背包。求 `缺失` 的最小次数。

## 思路

首先，如果遇到需要交换的时候，一定是下一次需求距离现在最晚的在背包里的物品优先交换出去。

证明是简单的。考虑如果该物品在下一次需求时最晚，也就代表着下一次需求时该物品在背包里的概率最小，代表着移出该物品是当前最优的。

考虑使用优先队列来维护下一次需求最晚的的物品。

接下来就是一些细节了：

- 离散化：主存块编号最大 $10^9$，一看就不能维护这种种类是否在队列里面，如果不会用 `unordered_map` 的话，就要离散化一下。

- 链式建需求链表。

- 需要用 `pair` 结构，因为在交换的时候，要知道交换的是哪个，来维护这个物品是否在队列里。优先队列默认对 `pair` 的第一个元素排序。

如果有什么其他需要特别注意的细节，请提出！

AC 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
int a[100001],b[100001],_next[100001],last[100001],vis[100001];
priority_queue<pair<int,int> > q;
//first->next[i]，即下一个a[i]出现在哪里
//second->a[i]，cache种类 
int nowcnt,ans,n,m; 
int main()
{
	ios::sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>b[i],a[i]=b[i];
	sort(b+1,b+n+1);//离散化开始
	int tot=unique(b+1,b+n+1)-b-1;
	for(int i=1;i<=n;i++){
		a[i]=lower_bound(b+1,b+tot+1,a[i])-b;
		_next[last[a[i]]]=i;
		last[a[i]]=i;
		_next[i]=1e9;
	}
	for(int i=1;i<=n;i++){
		while(!q.empty()&&!vis[q.top().second])q.pop();
		if(!vis[a[i]]){
			ans++;
			vis[a[i]]=1;
			if(!q.empty()&&nowcnt>=m){
				vis[q.top().second]=0;
//				cout<<q.top().second<<endl;
				q.pop();
			}
			if(nowcnt<m){
				nowcnt++;
			}
		}
//		cout<<ans<<" "<<i<<"\n";
		q.push(make_pair(_next[i],a[i]));
	}
	cout<<ans;
	return 0;
}
```
