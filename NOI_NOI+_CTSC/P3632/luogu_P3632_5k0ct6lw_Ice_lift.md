> $\texttt{TAG}$：模拟、最短路

目前能通过该题所有 hack。

题意略，求 $(X_s,Y_s)$ 到 $(X_t,Y_t)$ 的最短路。

首先，考虑暴力建图，点的值域范围到了 $10^9$ 显然是不能直接暴力建图的。

由于中间的点其实不重要，我们只需要考虑转弯的情况和同一条边上相邻的点，即在矩形的顶点直线走到**最近的**其他矩形边上的情况。

这个时候你可能会问，为什么只考虑在矩形顶点转弯的情况呢？如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/hrdzv8rk.png)

$EF$，显然是等价于 $C_1G$ 的，即平行线间垂线段长度相等。那么，我们仅考虑矩形顶点的情况一定能把所有最短路径考虑到。

所以，我们对于每个顶点暴力找距离该点最近的矩形，在其边上建立新点，连边，然后再对于每个矩形边上相邻的点连边即可。点的量级：$O(n)$。

接下来就是实现的难度。

首先，对于每个矩形，肯定需要存储四个顶点和四条边上的点，那么可以这样储存：

```cpp
struct node {
	point top_left, lower_left, top_right, lower_right;
	/*
	tl --1--- tr
	|**********|
	3**********4
	|**********|
	ll --2--- lr
	*/
	vector<point> edge[5];
}s[N];
```

接着就是连边：

对于每个顶点及起点和终点，枚举四个方向，接着枚举 $n$ 个矩形，找到按这个方向走距离最近的一个矩形。

这里我编写了一个函数，返回从一个点到一个矩形按 $4$ 种方向走的距离。

```cpp
// 注：这个函数写在结构体里
int check (point x, int dec) {
	if(dec == 1) { 	// This rectangles is below the given point
		if(top_left.y <= x.y && top_left.x <= x.x && top_right.x >= x.x) return x.y - top_left.y;
		return -1;
	} else if(dec == 2) { // This rectangles is over the given point
		if(lower_left.y >= x.y && lower_left.x <= x.x && lower_right.x >= x.x) return lower_left.y - x.y;
		return -1;
	} else if(dec == 3) { // This rectangles is on the left of the given point
		if(top_right.x <= x.x && top_right.y >= x.y && lower_right.y <= x.y) return x.x - top_right.x;
		return -1;
	} else { // This rectangles is on the right of the given point
		if(top_left.x >= x.x && top_left.y >= x.y && lower_left.y <= x.y) return top_left.x - x.x;
		return -1;
	}
}
```

如果到不了会返回 $-1$。

接着按上文所述模拟即可：

```cpp
void find_near (point x, int dec) {
	// 1 : Down 2 : Up  3 : Left 4 : Right
	int pos = -1, minn = inf;
	for (int i = 1; i <= n; i ++) {
		int len = s[i].check(x, dec);
		if(len != -1) {
			if(len < minn) minn = len, pos = i;
		}
	}
	if(pos == -1) return;
	point y;
	if(dec == 1) y = {x.x, x.y - minn}, s[pos].edge[1].push_back(y);
	if(dec == 2) y = {x.x, x.y + minn}, s[pos].edge[2].push_back(y);
	if(dec == 3) y = {x.x - minn, x.y}, s[pos].edge[4].push_back(y);
	if(dec == 4) y = {x.x + minn, x.y}, s[pos].edge[3].push_back(y);
	graph::addedge(id(x), id(y), minn);
}
```

接着，考虑矩形边内连边，排序去重后模拟即可：

```cpp
void in_squar(int i) { // 表示第 i 个矩形
	for (int k = 1; k <= 4; k ++) {
		vector<point> &f = s[i].edge[k];
		sort(f.begin(), f.end());
		f.erase(unique(f.begin(), f.end()), f.end());
		for (int j = 0; j < (int)f.size() - 1; j ++) {
			point x = f[j], y = f[j + 1];
			graph::addedge(id(x), id(y), getdis(x, y));
		}
	}
}
```

处理完后，跑 dijkstra。

但是答案还有以下一种**特殊情况**：起点和终点在同一条直线上且直线上不存在矩形，此时直接输出两点间的距离即可。

实现如下：

```cpp
if(st.x == ed.x || st.y == ed.y) {
	bool flag = 0;
	if(st > ed) swap(st, ed);
	for (int i = 1; i <= n; i ++) {
		if(st.x == ed.x) {
			flag |= (s[i].top_left.x <= st.x && s[i].top_right.x >= st.x && s[i].top_left.y >= st.y && s[i].lower_left.y <= ed.y);
		} else {
			flag |= (s[i].top_left.y >= st.y && s[i].lower_left.y <= st.y && s[i].top_left.x >= st.x && s[i].top_right.x <= ed.x);
		}
	}
	if(flag) {
		if(graph::dis[id(ed)] != inf)cout << graph::dis[id(ed)] << endl;
		else cout << "No Path" << endl;
	} else cout << getdis(st, ed) << endl;
	return;
}
```

否则直接输出，
```cpp
if(graph::dis[id(ed)] != inf) cout << graph::dis[id(ed)] << endl;
else cout << "No Path" << endl;
```

然后这题就愉快地结束了……吗？

注意到**多测**，记得**清空**：

```cpp
void init () {
	for (int i = 1; i <= point_cnt; i ++) graph::g[i].clear();
	for (int i = 1; i <= n; i ++) {
		for (int d = 1; d <= 4; d ++) 
			s[i].edge[d].clear();
	}
	_id.clear();
	point_cnt = 0;
}
```

注：这里我用 map 将点映射为一个数值，方便存储。

```cpp
map<point, int> _id;
int point_cnt;
int id (point x) {
	if(!_id[x]) _id[x] = ++ point_cnt;
	return _id[x];
} 
```

以下是主函数：

```cpp
void solve () {
	init();
	point st, ed;
	cin >> st.x >> st.y >> ed.x >> ed.y;
	cin >> n;
	for (int i = 1; i <= n; i ++) {
		int x_1, y_1, x_2, y_2;
		cin >> x_1 >> y_1 >> x_2 >> y_2;
		if(x_1 > x_2) swap(x_1, x_2);
		if(y_1 > y_2) swap(y_1, y_2);
		s[i].lower_left = {x_1, y_1}, s[i].top_right = {x_2, y_2}, s[i].top_left = {x_1, y_2}, s[i].lower_right = {x_2, y_1};
		s[i].edge[1].push_back(s[i].top_left), s[i].edge[1].push_back(s[i].top_right);
		s[i].edge[2].push_back(s[i].lower_left), s[i].edge[2].push_back(s[i].lower_right);
		s[i].edge[3].push_back(s[i].top_left), s[i].edge[3].push_back(s[i].lower_left);
		s[i].edge[4].push_back(s[i].top_right), s[i].edge[4].push_back(s[i].lower_right);
	}
	for (int i = 1; i <= n; i ++) {
		for (int d = 1; d <= 4; d ++) 
			make_graph::find_near(s[i].top_left, d), make_graph::find_near(s[i].lower_left, d), make_graph::find_near(s[i].top_right, d), make_graph::find_near(s[i].lower_right, d);
	}
	for (int d = 1; d <= 4; d ++) make_graph::find_near(st, d), make_graph::find_near(ed, d);
	for (int i = 1; i <= n; i ++) make_graph::in_squar(i);
	id(st), id(ed);
	graph::dijkstra(id(st));
	if(st.x == ed.x || st.y == ed.y) {
		bool flag = 0;
		if(st > ed) swap(st, ed);
		for (int i = 1; i <= n; i ++) {
			if(st.x == ed.x) {
				flag |= (s[i].top_left.x <= st.x && s[i].top_right.x >= st.x && s[i].top_left.y >= st.y && s[i].lower_left.y <= ed.y);
			} else {
				flag |= (s[i].top_left.y >= st.y && s[i].lower_left.y <= st.y && s[i].top_left.x >= st.x && s[i].top_right.x <= ed.x);
			}
		}
		if(flag) {
			if(graph::dis[id(ed)] != inf)cout << graph::dis[id(ed)] << endl;
			else cout << "No Path" << endl;
		} else cout << getdis(st, ed) << endl;
		return;
	}
	if(graph::dis[id(ed)] != inf) cout << graph::dis[id(ed)] << endl;
	else cout << "No Path" << endl;
}
```
