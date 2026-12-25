首先，应当发现，这道题分成了两个部分。第一部分求最小生成树，第二部分在最小生成树的基础上，添加 $m-n+1$ 条边，且总权值尽可能小。

## 求最小生成树

参考 Prim 的思路，假如已经求出了若干个点的最小生成树。根据贪心，如果当前点的权值是负数，那么这个点应当连向权值最大的点；如果当前点的权值非负，那么这个点应当连向权值最小的点。

我们对所有的点按照权值排序后，那么除了结点 $1$ 和结点 $n$，其他所有的点都应当连向 $1$ 或 $n$。

```cpp
for(int i=1; i<=n; i++){
	(a[i].val >= 0) ? add_e(1, i) : add_e(i, n);
}
```

## 添加剩余的边

注意到，对于一个负数，与下标越大的数相乘，结果越小。

![](https://cdn.luogu.com.cn/upload/image_hosting/2c2h3vu0.png)

同样的，对于一个正数，与下标越大的数相乘，结果越大。

因此，我们用一个 $cur$ 数组，$cur_i$ 表示点 $i$ 考虑到了哪一个点。在把 $i$ 和 $cur_i$ 加入答案中之前，我们不用考虑 $i$ 和别的点相连。

所以我们可以将所有正在被考虑的边放进一个堆中。堆中边的总数不会超过 $n$。

每当我们从堆中取出一条边时，我们就将 $cur_i$ 往下挪一个，然后将新的边加入堆中。

默认 $n$ 和 $m$ 同级，则时间复杂度 $O(n\log{n})$。

## 实现上的细节

为了去重，以及避免自环，我想到了用 `std::map` 来标记两点之间是否连边。但是被卡常成 80pts 了。换成 `gp_hash_table` 就能轻松通过。

AC 代码：
```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define LL long long
#define Maxn 1000006
using namespace std;
int n,m;
struct node{
	int idx,val;
}a[Maxn];
LL ans;
int cur[Maxn];
priority_queue<pair<LL,int> > q;
__gnu_pbds::gp_hash_table<int,bool> mp[Maxn];
bool add_e(int x, int y){
	if(mp[x][y]){ return 0; }
	mp[x][y] = mp[y][x] = 1;
	ans += 1ll * a[x].val * a[y].val;
	return 1;
}
bool cmp(node x, node y){ return x.val < y.val; }
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1; i<=n; i++){ scanf("%d",&a[i].val); a[i].idx = i; }
	sort(a+1, a+n+1, cmp);
	
	for(int i=1; i<=n; i++){
		mp[i][i] = 1; // 标记自己与自己连过边，防止自环。
		cur[i] = (a[i].val >= 0) ? 1 : n;
	}
	for(int i=1; i<=n; i++){
		(a[i].val >= 0) ? add_e(1, i) : add_e(i, n);
	}
	
	for(int i=1; i<=n; i++){
		if(a[i].val >= 0){
			while(cur[i] <= n && mp[i][cur[i]]){
				cur[i]++;
			}
			if(cur[i] <= n){
				q.emplace(-1ll * a[cur[i]].val * a[i].val, i);
			}
		} else {
			while(cur[i] >= 1 && mp[i][cur[i]]){
				cur[i]--;
			}
			if(cur[i] >= 1){
				q.emplace(-1ll * a[cur[i]].val * a[i].val, i);
			}
		}
	}
	
	m -= n-1;
	int x;
	while(m){
		x = q.top().second;
//		cerr<<"("<<q.top().first<<")\n";
		q.pop();
		m -= add_e(x, cur[x]);
		if(a[x].val >= 0){
			while(cur[x] <= n && mp[x][cur[x]]){
				cur[x]++;
			}
			if(cur[x] <= n){
				q.emplace(-1ll * a[cur[x]].val * a[x].val, x);
			}
		} else {
			while(cur[x] >= 1 && mp[x][cur[x]]){
				cur[x]--;
			}
			if(cur[x] >= 1){
				q.emplace(-1ll * a[cur[x]].val * a[x].val, x);
			}
		}
	}
	
	printf("%lld\n", ans);
	for(int i=1; i<=n; i++){
		for(pair<int,int> j : mp[i])if(j.first>i && j.second){
			printf("%d %d\n", a[i].idx, a[j.first].idx);
		}
	}
	return 0;
}

```
