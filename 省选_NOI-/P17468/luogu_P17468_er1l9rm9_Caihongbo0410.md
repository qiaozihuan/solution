# 思路

直接模拟每一辆车显然是不行的，所以我们先观察一次整体移动会对棋盘产生什么影响。

假设所有车向左移动 $k$ 格。

那么原本处于最左边若干列中的车都会撞到左边界，并停在第 $1$ 列；剩下的车则整体向左平移 $k$ 格。

也就是说，一次向左操作实际上做了两件事情：

1. 整体向左平移；
2. 超出边界的部分全部压到左边界上。

向右、向上、向下都是同理。

由于上下移动只会改变横坐标，左右移动只会改变纵坐标，所以两个方向可以完全分开考虑。

---

## 维护当前能够活动的区域

我们维护四个边界：

- $lx$：当前最上面的有效横坐标；
- $rx$：当前最下面的有效横坐标；
- $ly$：当前最左边的有效纵坐标；
- $ry$：当前最右边的有效纵坐标。

再维护两个累计位移：$dx,\ dy$。

其中 $dx$ 表示所有车在横坐标方向上的累计位移，$dy$ 表示纵坐标方向上的累计位移。

例如向上移动 $d$ 格时：$dx \leftarrow dx-d$。

同时当前两个横坐标边界也会一起向上移动：$lx \leftarrow \max(1,lx-d)$，$rx \leftarrow \max(1,rx-d)$。

其他三个方向同理。

所以每次移动操作只需要 $\mathcal O(1)$ 修改这几个变量。

---

## 查询单个车的位置

假设第 $k$ 个车初始位置为：$(x_k,y_k)$。

如果完全不考虑边界，那么经过当前所有操作之后，它应该位于：$(x_k+dx,\ y_k+dy)$。

但是如果它已经撞到了边界，那么它不会继续向外移动。

所以横坐标实际上就是：$\min(rx,\max(lx,x_k+dx))$，

纵坐标同理：$\min(ry,\max(ly,y_k+dy))$。

因此 `? k` 可以直接在 $\mathcal O(1)$ 内回答。

---

# 如何统计重合的车

接下来考虑 `!` 操作。

初始时每一行、每一列都恰好有一个车。

所以只经过上下移动时，可能会有若干辆车进入同一行，但由于它们初始列不同，它们仍然不会处于同一个格子。

同理，只经过左右移动也不会产生重合。

所以两个车最终想要处于同一个格子，必须满足：

- 横坐标被压到了同一个上下边界；
- 纵坐标也被压到了同一个左右边界。

因此，当四个边界都还没有完全合并时，所有可能产生重合的位置只有四个角。

我们只需要统计四个角分别有多少辆车。

---

## 四个角分别是什么

当前左上角中的车，需要同时满足：$x_k+dx\le lx$，$y_k+dy\le ly$。

移项之后就是：$x_k\le lx-dx$，$y_k\le ly-dy$。

所以左上角需要统计初始位置满足：$x\le lx-dx,\qquad y\le ly-dy$ 的车数。

同理，另外三个角分别是：

### 右上角

$$
x\ge rx-dx,\qquad y\le ly-dy.
$$

### 左下角

$$
x\le lx-dx,\qquad y\ge ry-dy.
$$

### 右下角

$$
x\ge rx-dx,\qquad y\ge ry-dy.
$$

如果某个角最终有 $c$ 辆车，那么其中任意两辆都会处于同一个格子，所以贡献：$\binom c2=\frac{c(c-1)}2$。

最后把四个角的贡献加起来即可。

---

# 如何快速统计二维区域中的车数

所以现在问题变成了：

> 给定最开始的 $n$ 个点，需要不断查询类似 $x\le X,\ y\le Y$ 的二维偏序点数。

由于所有点都是静态的，不会发生修改，所以可以使用树状数组套有序数组。

对每一个横坐标 $x$，将这一行中的所有 $y$ 加入树状数组中对应的节点。

也就是对于一个点 $(x,y)$，它会被加入：$x,\ x+\operatorname{lowbit}(x),\dots$ 这些树状数组节点对应的 `vector` 中。

最后把每个 `vector` 排序。

这样查询 $x\le X,\ y\le Y$ 时，只需要像普通树状数组一样枚举 $X$ 的前缀节点，并在每个节点的有序数组中二分即可。

一次查询复杂度为：$\mathcal O(\log^2 n)$。

# 代码

```cpp
#include <iostream>
#include <algorithm>
#include <cstdio>
#include <vector>
using namespace std;
#define int long long
const int maxn = 3e5 + 5;
int n, m;
int x[maxn], y[maxn];
int dx[maxn], dy[maxn];
vector<int> X[maxn], Y[maxn];
int tr[maxn], tr2[maxn];
vector<int> t[maxn];
inline void add(int x){
	int tp = x;
	for(; x <= n; x += x & (-x)){
		tr[x]++;
		for(int v : X[tp]) t[x].push_back(v);
	}
}
inline void add2(int y){
	for(; y <= n; y += y & (-y)) tr2[y]++;
}
inline int sum_x(int x){
	int sum = 0;
	for(; x > 0; x -= x & (-x)) sum += tr[x];
	return sum;
}
inline int sum_y(int y){
	int sum = 0;
	for(; y > 0; y -= y & (-y)) sum += tr2[y];
	return sum;
}
inline int sum_l(int x, int l){
	int sum = 0;
	for(; x > 0; x -= x & (-x)){
		int num = upper_bound(t[x].begin(), t[x].end(), l) - t[x].begin();
		sum += num;
	}
	return sum;
}
inline int sum_r(int x, int r){
	int sum = 0;
	for(; x > 0; x -= x & (-x)){
		int num = lower_bound(t[x].begin(), t[x].end(), r) - t[x].begin();
		sum += ((int)t[x].size() - num);
	}
	return sum;
}
inline void solve(){
	cin >> n >> m;
	
	for(int i = 1; i <= n; i++){
		cin >> x[i] >> y[i];
		X[x[i]].push_back(y[i]);
		Y[y[i]].push_back(x[i]);
		
		add(x[i]), add2(y[i]);
	}
	for(int i = 1; i <= n; i++) sort(t[i].begin(), t[i].end());
	
	int lx = 1, ly = 1, rx = n, ry = n;
	
	for(int i = 1; i <= m; i++){
		char ch;
		cin >> ch;
		dy[i] = dy[i - 1];
		dx[i] = dx[i - 1];
		
//		printf("dx[%d]:%d, dy[%d]:%d\n", i, dx[i], i, dy[i]);
//		printf("lx:%d, ly:%d, rx:%d, ry:%d\n", lx, ly, rx, ry); 
		
		if(ch == '!'){
			int cnt1 = 0, cnt2 = 0, cnt3 = 0, cnt4 = 0;
			if(lx == rx && ly == ry){
				cout << n * (n - 1) / 2 << '\n';
			}else if(lx == rx){
				int uy = ly - dy[i], dwy = ry - dy[i];
				int lc = sum_y(uy), rc = sum_y(n) - sum_y(dwy - 1);
				cout << lc * (lc - 1) / 2 + rc * (rc - 1) / 2 << '\n';
			}else if(ly == ry){
				int lfx = lx - dx[i], rgx = rx - dx[i];
				int lc = sum_x(lfx), rc = sum_x(n) - sum_x(rgx - 1);
				cout << lc * (lc - 1) / 2 + rc * (rc - 1) / 2 << '\n';
			}else{
				int lfx = lx - dx[i], rgx = rx - dx[i];
				int lfy = ly - dy[i], rgy = ry - dy[i];
				
				int cnt1 = sum_l(lfx, lfy);
				int cnt2 = sum_l(n, lfy) - sum_l(rgx - 1, lfy);
				int cnt3 = sum_r(lfx, rgy);
				int cnt4 = sum_r(n, rgy) - sum_r(rgx - 1, rgy);
				cout << cnt1 * (cnt1 - 1) / 2 + cnt2 * (cnt2 - 1) / 2 + cnt3 * (cnt3 - 1) / 2 + cnt4 * (cnt4 - 1) / 2 << '\n';
			}
		}else if(ch == '?'){
			int k; cin >> k;
			
			int nx = min(rx, max(lx, x[k] + dx[i]));
			int ny = min(ry, max(ly, y[k] + dy[i]));
			cout << nx << ' ' << ny << '\n';
		}else{
			int d; cin >> d;
			if(ch == 'U') dx[i] -= d, lx = max(1ll, lx - d), rx = max(1ll, rx - d);
			else if(ch == 'D') dx[i] += d, lx = min(n, lx + d), rx = min(n, rx + d); 
			else if(ch == 'L') dy[i] -= d, ly = max(1ll, ly - d), ry = max(1ll, ry - d);
			else if(ch == 'R') dy[i] += d, ly = min(n, ly + d), ry = min(n, ry + d);
		}
	}
	
	for(int i = 1; i <= max(n, m); i++) dx[i] = dy[i] = tr[i] = tr2[i] = 0;
	for(int i = 1; i <= max(n, m); i++) X[i].clear(), Y[i].clear(), t[i].clear();
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	
	int T; cin >> T;
	while(T--) solve();
	return 0;
}
```
