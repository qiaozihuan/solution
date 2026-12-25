每根横杆都相当于交换两个相邻位置，因此从上到下经过所有横杆，最终会得到一个排列。我们需要删除尽可能少的横杆，使得最终排列变成单位排列。

考虑最终排列的置换环。假设它有 $cnt$ 个置换环，我们希望通过删除横杆，让这 $cnt$ 个环最终变成 $w$ 个长度为 $1$ 的环。

先考虑删除一根横杆会发生什么。删除横杆相当于撤销一次交换，而交换两个位置只有两种情况：

- 如果两个位置属于不同的置换环，那么交换会将两个环合并成一个，置换环数量减少 $1$。
- 如果两个位置属于同一个置换环，那么交换会将一个环拆成两个，置换环数量增加 $1$。

所以，删除一根横杆，置换环数量最多增加 $1$。

初始排列有 $cnt$ 个置换环，而最终的单位排列有 $w$ 个置换环，因此至少需要删除 $w-cnt$ 根横杆。

由于 $w\leq 20$，可以直接用数组维护排列。考虑使用线段树维护每段高度对应的排列。设 $tr_{x,i}$ 表示在线段树节点 $x$ 所代表的高度区间内，从第 $i$ 条腿出发，最终会到达的位置。

对于叶子节点，先令排列为单位排列，再枚举当前高度的所有横杆，交换对应的两个位置。由于同一高度的横杆互不重叠，因此这些交换不会相互影响。每次修改只会影响一个高度，所以在线段树上单点修改，向上更新即可。

最后，根节点维护的就是整个游戏的最终排列。直接遍历所有位置，利用 `vis` 数组统计置换环数量，输出 $w-cnt$ 即可，时间复杂度 $$O(qw\log h)$$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int w , h , q;
bool vis[25] , have[200005][25];
int tr[800005][25];
void build(int x , int l , int r){
	for(int i = 1 ; i <= w ; i++) tr[x][i] = i;
	if(l == r) return;
	int mid = (l + r) >> 1;
	build(x << 1 , l , mid);
	build(x << 1 | 1 , mid + 1 , r);
}
void pushup(int x){
	for(int i = 1 ; i <= w ; i++) tr[x][i] = tr[x << 1 | 1][tr[x << 1][i]];
}
void update(int x , int l , int r , int p){
	if(l == r){
		for(int i = 1 ; i <= w ; i++) tr[x][i] = i;
		for(int i = 1 ; i < w ; i++)
			if(have[p][i]) swap(tr[x][i] , tr[x][i + 1]);
		return;
	}
	int mid = (l + r) >> 1;
	if(p <= mid) update(x << 1 , l , mid , p);
	else update(x << 1 | 1 , mid + 1 , r , p);
	pushup(x);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0) , cout.tie(0);
	cin >> w >> h >> q;
	build(1 , 1 , h);
	while(q--){
		int y , x1 , x2;
		cin >> y >> x1 >> x2;
		if(x1 > x2) swap(x1 , x2);
		have[y][x1] ^= 1;
		update(1 , 1 , h , y);
		memset(vis , 0 , sizeof vis);
		int cnt = 0;
		for(int i = 1 ; i <= w ; i++){
			if(vis[i]) continue;
			cnt++;
			int u = i;
			while(!vis[u]){
				vis[u] = 1;
				u = tr[1][u];
			}
		}
		cout << w - cnt << "\n";
	}
	return 0;
}
```

$\mathrm{upd \ in \ 26.11.19}$ 被题解爆破贴爆破了，来修一下代码。
