这是一道~~可癌的~~李超线段树题。

~~为什么都没有人写李超线段树啊~~

### 前置知识

- [李超线段树](https://oi.wiki/ds/li-chao-tree/)

### 思路

定义 $dp_{i}$ 为经过第 $i$ 辆车后最小的烦躁值，如果 $j$ 能转移过来，那么必须满足 $y_{j} = x_{i}$ 且 $q_{j} \le p_{i}$，所以我们可以使用双指针，将车的数组分别按照 $p$ 和 $q$ 排序，然后 $i$ 遍历 $p$，$j$ 遍历 $q$，满足要求就加入根为 $y_{j}$ 的动态开点李超线段树中。

接下来考虑转移方程，将方程展开后可以变为 $(A \times p_{i}^{2} + B \times p_{i} + C + q_{i}) + (-2A \times p_{i} \times q_{j}) + (A \times q_{j}^{2} - B \times q_{j} + dp_{j} - q_{j})$。

这样就可以把每辆车变成一条 $k = -2A * q_{i}$，$b = A \times q_{i}^{2} - B \times q_{i} + dp_{i} - q_{i}$ 的直线，每次查询 $x = p_{i}$ 时的最小值加上 $A \times p_{i}^{2} + B \times p_{i} + C + q_{i}$。

接下来就可以使用李超线段树了，注意线段和 $dp$ 的下标一定要统一，不能一个用 $i$ 一个用 $j$。

### Code

```cpp
#include<bits/stdc++.h>
#define N 100005
#define maxn 1000
#define ll long long
#define P(x) ((x) * (x))
using namespace std;
struct lines{
	ll k,b;
	ll calc(ll x){
		return k * x + b;
	}
} lines[N << 1];
struct train{
	int id;
	ll x,y,p,q;
} t1[N << 1],t2[N << 1];
int n,m;
ll a,b,c,dp[N << 1],ans = LLONG_MAX;
namespace SegmentTree{
	struct node{
		int l,r,minn;
	} tri[N * 50];
	int root[N << 1],tot;
	int insert(int p,int l,int r,int id){
		if(p == 0){
			p = ++ tot;
		}
		if(lines[tri[p].minn].calc(l) > lines[id].calc(l) and lines[tri[p].minn].calc(r) > lines[id].calc(r)){
			tri[p].minn = id;
			return p;
		}
		if(lines[tri[p].minn].calc(l) <= lines[id].calc(l) and lines[tri[p].minn].calc(r) <= lines[id].calc(r)){
			return p;
		}
		int mid = (l + r) >> 1;
		if(lines[tri[p].minn].calc(mid) > lines[id].calc(mid)){
			swap(tri[p].minn,id);
		}
		if(lines[tri[p].minn].calc(l) > lines[id].calc(l)){
			tri[p].l = insert(tri[p].l,l,mid,id);
		}
		if(lines[tri[p].minn].calc(r) > lines[id].calc(r)){
			tri[p].r = insert(tri[p].r,mid + 1,r,id);
		}
		return p;
	}
	ll query(int p,int l,int r,ll x){
		if(p == 0){
			return 1e18;
		}
		int mid = (l + r) >> 1;
		if(x <= mid){
			return min(lines[tri[p].minn].calc(x),query(tri[p].l,l,mid,x));
		}else{
			return min(lines[tri[p].minn].calc(x),query(tri[p].r,mid + 1,r,x));
		}
	}
}
bool cmp1(train a,train b){
	return a.p < b.p;
}
bool cmp2(train a,train b){
	return a.q < b.q;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m >> a >> b >> c;
	for(int i = 1;i <= m;i ++){
		cin >> t1[i].x >> t1[i].y >> t1[i].p >> t1[i].q;
		t1[i].id = i;
		t2[i] = t1[i];
	}
	sort(t1 + 1,t1 + m + 1,cmp1);
	sort(t2 + 1,t2 + m + 1,cmp2);
	lines[0].b = 1e18;
	lines[1] = {0,0};
	SegmentTree::root[1] = SegmentTree::insert(SegmentTree::root[1],0,maxn,1);
	for(int i = 1,j = 0;i <= m;i ++){
		while(j < m and t2[j + 1].q <= t1[i].p){
			j ++;
			lines[t2[j].id + 1] = {-2 * a * t2[j].q,a * P(t2[j].q) - b * t2[j].q + dp[t2[j].id] - t2[j].q};
			SegmentTree::root[t2[j].y] = SegmentTree::insert(SegmentTree::root[t2[j].y],0,maxn,t2[j].id + 1);
		}
		dp[t1[i].id] = a * P(t1[i].p) + b * t1[i].p + c + t1[i].q + SegmentTree::query(SegmentTree::root[t1[i].x],0,maxn,t1[i].p);
		if(t1[i].y == n){
			ans = min(ans,dp[t1[i].id]);
		}
	}
	cout << ans;
	return 0;
}
```
