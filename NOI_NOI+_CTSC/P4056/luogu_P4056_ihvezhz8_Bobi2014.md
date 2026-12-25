这是一道~~可癌的~~斜率优化题。

### 前置知识

- [李超线段树](https://oi.wiki/ds/li-chao-tree/)

### 思路

令 $3$ 个点的坐标分别为 $(x_{1},y_{1})$、$(x_{2},y_{2})$、$(x_{3},y_{3})$，其中 $x_{1} = x_{2} < x_{3}$ 并且 $y_{1} > y_{2} \geq y_{3}$，那么直接从第一个到第三个的代价为 $(x_{3} - x_{1})^{2} + (y_{1} - y_{3})^{2}$，经过第二个代价为 $(x_{3} - x_{1})^{2} + (y_{1} - y_{2})^{2} + (y_{2} - y_{3})^{2}$，两个式子都含有 $(x_{3} - x_{1})^{2}$，为了方便比大小，将这这部分都删除，接下来令 $a = y_{1} - y_{2}$、$b = y_{2} - y_{3}$，那么式子一就是 $(a + b)^{2}$，式子二是 $a^{2} + b^{2}$，所以式子二绝对是更优的。

所以令 $dp_{i,j}$ 为到达这个点最大的答案，令 $f_{i}$ 为第 $j$ 列能转移来的中的店行数最大的行数，那么 $dp_{i,j} = \max_{k \in [1,j]} (dp_{f_{k},k} - (f_{k} - i)^{2} - (k - j)^{2} + a_{i,j})$。

考虑如何优化，将式子展开，$dp_{i,j} = \max_{k \in [1,j]} ((2kj) + (dp_{f_{k},k} + 2if_{k} - k^{2} - f_{k}^{2}) + (-i^{2} - {j}^{2} + a_{i,j}))$。

所以每次插入一条 $k = 2j$，$b = dp_{f_{j},j} + 2if_{j} - j^{2} - f_{j}^{2}$，然后查询 $x = j$ 时的最大值加上 $-i^{2} - j^{2} + a_{i,j}$，这部分可以结合代码理解：

```cpp
for(int i = 1;i <= n;i ++){
	memset(SegmentTree::maxx,0,sizeof(SegmentTree::maxx));
	int tot = 0;
	for(int j = 1;j <= n;j ++){
		if(f[j] != 0){
			lines[++ tot].k = 2 * j;
			lines[tot].b = dp[f[j]][j] + 2 * i * f[j] - j * j - f[j] * f[j];
			SegmentTree::insert(1,1,n,tot);
		}
		if(dat[i][j] == 0){
			continue;
		}	
		f[j] = i;
		if(i == 1 and j == 1){
			dp[i][j] = dat[i][j];
			lines[++ tot].k = 2 * j;
			lines[tot].b = dp[f[j]][j] + 2 * i * f[j] - j * j - f[j] * f[j];
			SegmentTree::insert(1,1,n,tot);
			continue;
		}
		dp[i][j] = SegmentTree::query(1,1,n,j) - j * j - i * i + dat[i][j];
		lines[++ tot].k = 2 * j;
		lines[tot].b = dp[f[j]][j] + 2 * i * f[j] - j * j - f[j] * f[j];
		SegmentTree::insert(1,1,n,tot);
	}
}
```

### Code

```cpp
#include<bits/stdc++.h>
#define N 1005
using namespace std;
struct line{
	int k,b;
	int calc(int x){
		return k * x + b;
	}
} lines[N << 1];
int n,m,dp[N][N],dat[N][N],f[N];
namespace SegmentTree{
	int maxx[N << 2];
	void insert(int p,int l,int r,int id){
		if(lines[maxx[p]].calc(l) >= lines[id].calc(l) and lines[maxx[p]].calc(r) >= lines[id].calc(r)){
			return;
		}
		if(lines[maxx[p]].calc(l) <= lines[id].calc(l) and lines[maxx[p]].calc(r) <= lines[id].calc(r)){
			maxx[p] = id;
			return;
		}
		int mid = (l + r) >> 1;
		if(lines[maxx[p]].calc(mid) < lines[id].calc(mid)){
			swap(maxx[p],id);
		}
		if(lines[maxx[p]].calc(l) < lines[id].calc(l)){
			insert(p << 1,l,mid,id);
		}
		if(lines[maxx[p]].calc(r) < lines[id].calc(r)){
			insert(p << 1 | 1,mid + 1,r,id);
		}
	}
	int query(int p,int l,int r,int x){
		int res = lines[maxx[p]].calc(x);
		if(l == r){
			return res;
		}
		int mid = (l + r) >> 1;
		if(x <= mid){
			return max(res,query(p << 1,l,mid,x));
		}else{
			return max(res,query(p << 1 | 1,mid + 1,r,x));
		}
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> m >> n;
	while(m --){
		int x,y;
		cin >> x >> y;
		cin >> dat[x][y];
	}
	for(int i = 1;i <= n;i ++){
		memset(SegmentTree::maxx,0,sizeof(SegmentTree::maxx));
		int tot = 0;
		for(int j = 1;j <= n;j ++){
			if(f[j] != 0){
				lines[++ tot].k = 2 * j;
				lines[tot].b = dp[f[j]][j] + 2 * i * f[j] - j * j - f[j] * f[j];
				SegmentTree::insert(1,1,n,tot);
			}
			if(dat[i][j] == 0){
				continue;
			}	
			f[j] = i;
			if(i == 1 and j == 1){
				dp[i][j] = dat[i][j];
				lines[++ tot].k = 2 * j;
				lines[tot].b = dp[f[j]][j] + 2 * i * f[j] - j * j - f[j] * f[j];
				SegmentTree::insert(1,1,n,tot);
				continue;
			}
			dp[i][j] = SegmentTree::query(1,1,n,j) - j * j - i * i + dat[i][j];
			lines[++ tot].k = 2 * j;
			lines[tot].b = dp[f[j]][j] + 2 * i * f[j] - j * j - f[j] * f[j];
			SegmentTree::insert(1,1,n,tot);
		}
	}
	cout << dp[n][n];
	return 0;
}
```
