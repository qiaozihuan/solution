模拟赛题，但是挂了 $80$ 分，气死我了。

考虑对于一个数 $a_i$ 的可能移动范围 $[l,r]$，需要满足 $\forall j \in [l,r],|a_i-a_j| \leq k$。我们一定是一直把 $a_i$ 往左移，而非右移，因为左移显然不劣。我们考虑应当让 $a_i$ 移动到哪里：这个点 $p$ 一定 $\in [l,i)$，并且 $a_p > a_i$，毕竟你要求字典序最小嘛！

于是我们考虑如何找到我们的左端点 $l$ 和 $p$ 呢？考虑使用线段树维护区间最大最小值，并且使用二分配合线段树查找。

我们每次对于一个新的 $i$ 找到它的 $p$ 以后，可以在 $p$ 那一位的答案中加入 $i$，这里存储答案的东西应该是 `multiset` 而非 `set`，这就是我挂分的原因。

分析复杂度发现是 $O(n \log^2 n)$。一秒内随便跑。

```cpp
#include<bits/stdc++.h>
#define lson(root) (root << 1)
#define rson(root) ((root << 1) | 1)
using namespace std;
struct node
{
	int mn , mx;
}tree[400010];
int n , k , h[100010];
multiset<int> ans[100010];
void pushup(int root)
{
	tree[root].mn = min(tree[lson(root)].mn , tree[rson(root)].mn);
	tree[root].mx = max(tree[lson(root)].mx , tree[rson(root)].mx);
}
void update(int root , int l , int r , int x , int mn , int mx)
{
	if(l == r)
	{
		tree[root].mn = mn , tree[root].mx = mx;
		return;
	}
	int mid = (l + r) >> 1;
	if(x <= mid) update(lson(root) , l , mid , x , mn , mx);
	else update(rson(root) , mid + 1 , r , x , mn , mx);
	pushup(root);
}
int query_mn(int root , int l , int r , int L , int R)
{
	if(L <= l && R >= r) return tree[root].mn;
	int mid = (l + r) >> 1 , ans = INT_MAX;
	if(L <= mid) ans = min(ans , query_mn(lson(root) , l , mid , L , R));
	if(R > mid) ans = min(ans , query_mn(rson(root) , mid + 1 , r , L , R));
	return ans; 
}
int query_mx(int root , int l , int r , int L , int R)
{
	if(L <= l && R >= r) return tree[root].mx;
	int mid = (l + r) >> 1 , ans = INT_MIN;
	if(L <= mid) ans = max(ans , query_mx(lson(root) , l , mid , L , R));
	if(R > mid) ans = max(ans , query_mx(rson(root) , mid + 1 , r , L , R));
	return ans;
}
//void build(int root )
int main()
{
// 	freopen("hay.in" , "r" , stdin);
// 	freopen("hay.out" , "w" , stdout);
	scanf("%d%d" , &n , &k);
	int x;
	scanf("%d" , &x);
	update(1 , 1 , n , 1 , x , x);
	int pos = 1;
	ans[pos].insert(x);
	for(int i = 1 ; i < n ; i ++)
	{
		int x;
		scanf("%d" , &x);
		int lft = pos + 1 , l = 1 , r = pos;
		while(l <= r)
		{
			int mid = (l + r) >> 1;
			int mx = query_mx(1 , 1 , n , mid , pos) , mn = query_mn(1 , 1 , n , mid , pos);
			if(mn + k < x || mx - k > x) l = mid + 1;
			else lft = min(lft , mid) , r = mid - 1;
		}
		if(lft == pos + 1) // 这玩意没动 说明需要新的 pos 
		{
			pos ++;
			ans[pos].insert(x);
			update(1 , 1 , n , pos , x , x);
			continue; 
		}
		l = lft , r = pos;
		int lf = pos + 1;
		while(l <= r)
		{
			int mid = (l + r) >> 1;
			int mx = query_mx(1 , 1 , n , lft , mid);
			if(mx <= x) l = mid + 1;
			else lf = min(lf , mid) , r = mid - 1;
		}
		if(lf == pos + 1) // 完全同理 
		{
			pos ++;
			ans[pos].insert(x);
			update(1 , 1 , n , pos , x , x);
			continue;
		}
		ans[lf].insert(x);
//		auto it_mn = ans[lf].begin() , it_mx = ans[lf].end();
//		it_mx --;
//		int mn = *it_mn , mx = *it_mx;
		int mn = *ans[lf].begin() , mx = *ans[lf].rbegin(); // 这里不知道为什么需要这么写，不会 stl。
		if(x == mn) // 这东西恰好是最优解
			update(1 , 1 , n , lf , x , mx); // 最小是最小，最大是最大 
	}
	for(int i = 1 ; i <= pos ; i ++) for(int j : ans[i]) printf("%d\n" , j);
	return 0;
}
```
