https://www.luogu.com.cn/problem/P2906

直接搞合并的话好像不太好维护，不妨把曼哈顿距离转成切比雪夫距离，这里总结一下这个 trick。

:::info[曼哈顿与切比雪夫距离]
下面对矩形的「半径」指其对角线长度的一半。

曼哈顿距离指

$$
d_1(u,v)=|x_u-x_v|+|y_u-y_v|
$$

就是横坐标之差与纵坐标之差的和，可以看作棋盘上能往四个连通方向走，从 $(x_u,y_u)$ 到 $(x_v,y_v)$ 的最小步数，$d_1(0,v)=|x_v|+|y_v|=1$ 在坐标系上表现为一个半径长度为 $1$ 的菱形，被称为曼哈顿球。

切比雪夫距离指

$$
d_2(u,v)=\max(|x_u-x_v|,|y_u-y_v|)
$$

可以看作棋盘上能往八个连通方向走，从 $(x_u,y_u)$ 到 $(x_v,y_v)$ 的最小步数，$d_2(0,v)=\max(|x_v|,|y_v|)=1$ 表现为一个半径为 $\sqrt{2}$ 的正方形，被称为切比雪夫球。

不难发现曼哈顿球旋转 45° 再扩大 $\sqrt{2}$ 倍就是切比雪夫球，这一操作相等于坐标 $(x,y)\to(x+y,x-y)$ 的映射。

于是要将曼哈顿距离转切比雪夫距离只需要让坐标 $(x,y)$ 变为 $(x+y,x-y)$，此时的切比雪夫距离就是原图的曼哈顿距离。

同理，要将切比雪夫距离转曼哈顿距离，也是让坐标 $(x,y)$ 变为 $(x+y,x-y)$，此时曼哈顿距离的一半就是原图上的切比雪夫距离。
:::

然后条件变为 $\max(|x_u-x_v|,|y_u-y_v|)\le C$，即

$$
|x_u-x_v|\le C,\quad |y_u-y_v|\le C
$$

这是很典的，把第一个条件视为一个滑动窗口，第二个视为一个区间查询，随便拿个数据结构维护就行，这里用 set 平衡树。

我们考虑如何快速合并区间 $[y_v-C,y_v+C]$ 内的元素，显然二分找到第一个大于等于 $y_v$ 的元素，分别与她和她的前驱合并即可，如果有其他元素肯定也在这两个连通块里。

合并用并查集即可，复杂度是 $\mathcal{O}(n\log n)$。

:::success[参考实现]
```cpp
#include <bits/stdc++.h>
#define pii pair<int, int>
using namespace std;

const int MAXN = 1e5 + 10;

int n, c, fa[MAXN], sz[MAXN];
pii nds[MAXN];

inline int find(int u) {
   return fa[u] == u ? u : fa[u] = find(fa[u]);
}

inline void merge(int u, int v) {
   int fu = find(u), fv = find(v);
   if (fu != fv) fa[fu] = fv;
}

signed main() {
   cin.tie(0) -> sync_with_stdio(0);
   cin >> n >> c;
   for (int i = 1; i <= n; i ++) {
      int x, y; cin >> x >> y;
      nds[i] = {x + y, x - y};
   }
   iota(fa + 1, fa + n + 1, 1);
   sort(nds + 1, nds + n + 1);
   set<pii> S;
   for (int i = 1, j = 1; i <= n; i ++) {
      while (nds[i].first - nds[j].first > c) {
         S.erase({nds[j].second, j});
         j ++;
      }
      auto it = S.lower_bound({nds[i].second, -1});
      if (it != S.end() && it -> first - nds[i].second <= c)
         merge(i, it -> second);
      if (it != S.begin())
         if (nds[i].second - (-- it) -> first <= c) merge(i, it -> second);
      S.insert({nds[i].second, i});
   }
   int cnt = 0, mx = -1;
   for (int i = 1; i <= n; i ++) {
      int f = find(i);
      if (f == i) cnt ++;
      mx = max(++ sz[f], mx);
   }
   cout << cnt << ' ' << mx << '\n';
}
```
:::

然后 [本题](https://www.luogu.com.cn/problem/P5193) 其实就是上题无需输出最大连通块大小的版本，只计算连通块数目即可。

:::success[参考实现]
```cpp
#include <bits/stdc++.h>
#define pii pair<int, int>
using namespace std;

const int MAXN = 1e5 + 10;

int n, c, fa[MAXN], sz[MAXN];
pii nds[MAXN];

inline int find(int u) {
   return fa[u] == u ? u : fa[u] = find(fa[u]);
}

inline void merge(int u, int v) {
   int fu = find(u), fv = find(v);
   if (fu != fv) fa[fu] = fv;
}

signed main() {
   cin.tie(0) -> sync_with_stdio(0);
   cin >> n >> c;
   for (int i = 1; i <= n; i ++) {
      int x, y; cin >> x >> y;
      nds[i] = {x + y, x - y};
   }
   iota(fa + 1, fa + n + 1, 1);
   sort(nds + 1, nds + n + 1);
   set<pii> S;
   for (int i = 1, j = 1; i <= n; i ++) {
      while (nds[i].first - nds[j].first > c) {
         S.erase({nds[j].second, j});
         j ++;
      }
      auto it = S.lower_bound({nds[i].second, -1});
      if (it != S.end() && it -> first - nds[i].second <= c)
         merge(i, it -> second);
      if (it != S.begin())
         if (nds[i].second - (-- it) -> first <= c) merge(i, it -> second);
      S.insert({nds[i].second, i});
   }
   int cnt = 0;
   for (int i = 1; i <= n; i ++) if (fa[i] == i) cnt ++;
   cout << cnt << '\n';
}
```
:::
