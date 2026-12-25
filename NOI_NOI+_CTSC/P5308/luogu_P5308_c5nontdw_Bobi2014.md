~~为什么没有人写李超树题解啊，我来写一篇。~~

### 前置知识

- [wqs 二分](https://oi.wiki/dp/opt/wqs-binary-search/)
- [李超线段树](https://oi.wiki/ds/li-chao-tree/)

### 思路

考虑没有 $k$ 的限制下怎么用动态规划，令 $dp_{i}$ 为某一轮中，剩下 $i$ 个人的最大价值，那么转移方程就是 $dp_{i} = \max_{j \in [0,i - 1]} (dp_{j} + \frac{i - j}{i})$，展开后得到 $dp_{j} - \frac{j}{i} + 1$，那么就可以使用李超线段树优化，每次查询时查询 $x = \frac{1}{i}$ 时线段最大的 $y$，再加上 $1$，添加线段时添加一条 $k = -i$，$b = dp_{i}$ 的线段即可。

接下来考虑加上了 $k$ 的限制后如何做，我们可以使用 wqs 二分，考虑如何让李超线段树优先转移分段数量最小的位置，我们可以先让两个线段同样优时优先考虑分段数量少的，然后对于每个 $dp_{i}$ 都减去 $mid$，这样分段数量越多，被扣掉的就越多，就会优先考虑分段数量少的，这里李超线段树需要卡常，我使用了非递归李超树：

```cpp
namespace SegmentTree{
	int maxx[N << 2];
	bool cmp(int id1,int id2,db x){
		db y_1 = lines[id1].calc(x),y_2 = lines[id2].calc(x);
		if(y_1 != y_2){
			return y_1 > y_2;
		}else{
			return g[id1] < g[id2];
		}
	}
	void insert(int id){
		int p = 1,l = 1,r = n;
		while(l <= r){
			int mid = (l + r) >> 1;
			if(cmp(id,maxx[p],o[mid]) == true){
				swap(id,maxx[p]);
			}
			if(l == r){
				break;
			}
			if(cmp(id,maxx[p],o[l]) == true){
				r = mid;
				p <<= 1;
			}else if(cmp(id,maxx[p],o[r]) == true){
				l = mid + 1;
				p = p << 1 | 1;
			}else{
				break;
			}
		}
	}
	int query(int x){
		int p = 1,l = 1,r = n,res = maxx[1];
		while(l < r){
			int mid = (l + r) >> 1;
			if(x <= mid){
				r = mid;
				p <<= 1;
			}else{
				l = mid + 1;
				p = p << 1 | 1;
			}
			if(cmp(maxx[p],res,o[x]) == true){
				res = maxx[p];
			}
		}
		return res;
	}
}
```

`check` 函数：

```cpp
void check(db mid){
	memset(SegmentTree::maxx,0,sizeof(SegmentTree::maxx));
	for(int i = 1;i <= n;i ++){
		int res = SegmentTree::query(n - i + 1);
		dp[i] = lines[res].calc(o[n - i + 1]) - mid + 1;
		g[i] = g[res] + 1;
		lines[i].k = -i;
		lines[i].b = dp[i];
		SegmentTree::insert(i);
	}
}
```

这样就可以通过了，注意二分的写法，如果写成直接二分 $200$ 遍会超时，写成不断缩小区间判断是否接近的写法又需要卡精度，这里我卡了一下，发现 `while(fabs(r - l) > 1e-12)` 这样写既不会错误，也不会超时。

### Code

```cpp
#include<bits/stdc++.h>
#define db long double
#define N 100005
using namespace std;
struct line{
	db k,b;
	db calc(db x){
		return k * x + b;
	}
} lines[N];
int n,k,g[N];
db dp[N],o[N];
namespace SegmentTree{
	int maxx[N << 2];
	bool cmp(int id1,int id2,db x){
		db y_1 = lines[id1].calc(x),y_2 = lines[id2].calc(x);
		if(y_1 != y_2){
			return y_1 > y_2;
		}else{
			return g[id1] < g[id2];
		}
	}
	void insert(int id){
		int p = 1,l = 1,r = n;
		while(l <= r){
			int mid = (l + r) >> 1;
			if(cmp(id,maxx[p],o[mid]) == true){
				swap(id,maxx[p]);
			}
			if(l == r){
				break;
			}
			if(cmp(id,maxx[p],o[l]) == true){
				r = mid;
				p <<= 1;
			}else if(cmp(id,maxx[p],o[r]) == true){
				l = mid + 1;
				p = p << 1 | 1;
			}else{
				break;
			}
		}
	}
	int query(int x){
		int p = 1,l = 1,r = n,res = maxx[1];
		while(l < r){
			int mid = (l + r) >> 1;
			if(x <= mid){
				r = mid;
				p <<= 1;
			}else{
				l = mid + 1;
				p = p << 1 | 1;
			}
			if(cmp(maxx[p],res,o[x]) == true){
				res = maxx[p];
			}
		}
		return res;
	}
}
void check(db mid){
	memset(SegmentTree::maxx,0,sizeof(SegmentTree::maxx));
	for(int i = 1;i <= n;i ++){
		int res = SegmentTree::query(n - i + 1);
		dp[i] = lines[res].calc(o[n - i + 1]) - mid + 1;
		g[i] = g[res] + 1;
		lines[i].k = -i;
		lines[i].b = dp[i];
		SegmentTree::insert(i);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> k;
	for(int i = 1;i <= n;i ++){
		o[n - i + 1] = 1.0 / (db)(i);
	}
	db l = 0,r = 1e6,mid = 0,ans = 0;
	while(fabs(r - l) > 1e-12){
		mid = (l + r) / 2;
		check(mid);
		if(g[n] >= k){
			ans = dp[n] + mid * k;
			l = mid;
		}else{
			r = mid;
		}
	}
	cout << fixed << setprecision(9) << ans;
	return 0;
}
```
