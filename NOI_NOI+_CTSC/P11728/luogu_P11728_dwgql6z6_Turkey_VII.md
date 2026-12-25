钳制芝士：李超线段树。题解区的大佬都没有详细讲李超线段树，那就给我的博客打个广告：[link](https://www.cnblogs.com/-114514/p/19581536)。

回到这道题，容易发现每一个机器人离原点的距离是关于 $t$ 的一次函数。也就是说，以时间为横坐标，离原点的距离为纵坐标建立平面直角坐标系，可以用一条条线段（也就是有定义域限制的一次函数）。

那现在有 `command` 操作，线段变成了一段折线，又该怎么做呢？很容易发现，折线中的每一段还是一条条限制了定义域的一次函数，所以本质上没区别。

为了确定每一条线段的定义域，需要把操作离线，然后对于每一个机器人分别操作，把它对应的折线一段一段加进去。

注意由于是离原点的距离，$y$ 的负半轴也要考虑，所以函数求值时要加绝对值。另外 $t$ 的值域过大，~~但是我不想写动态开点~~，所以写了离散化。

代码：
```
#include<bits/stdc++.h>
#define int long long
#define pi pair<int, int> 
using namespace std;
const int N = 6e5 + 5;
int n, m, maxt, len, tot, c[N], a[N], tg[4 * N], dp[N];
vector<int> ask;
vector<pi> cg[N];
struct line{
	int k, b;
	line(int x = 0, int y = 0){
		k = x; b = y;
	}
}l[N];
int g(int x){
	return lower_bound(a + 1, a + len + 1, x) - a;
}
int f(int x, int id){
	return abs(l[id].k * x + l[id].b);
}
void update(int x, int l, int r, int id){
	int &v = tg[x];
	int mid = (l + r) >> 1;
	if(f(a[mid], id) > f(a[mid], v)) swap(id, v);
	if(f(a[l], id) > f(a[l], v)) update(2 * x, l, mid, id);
	if(f(a[r], id) > f(a[r], v)) update(2 * x + 1, mid + 1, r, id);
}
void modify(int x, int l, int r, int cl, int cr, int id){
	if(r < cl || l > cr) return; 
	if(l >= cl && r <= cr) update(x, l, r, id);
	else {
		int mid = (l + r) >> 1;
		modify(2 * x, l, mid, cl, cr, id);
		modify(2 * x + 1, mid + 1, r, cl, cr, id);
	}
}
int query(int x, int l, int r, int k){
	int ans = f(a[k], tg[x]);
	if(l == r) return ans;
	int mid = (l + r) >> 1;
	if(k <= mid) return max(ans, query(2 * x, l, mid, k));
	return max(ans, query(2 * x + 1, mid + 1, r, k));
}
signed main(){
	cin >> n >> m;
	for(int i = 1; i <= n; i++){
		cin >> c[i];
		cg[i].push_back({0, 0});
	}
	a[1] = 0;
	for(int i = 1; i <= m; i++){
		int t, k, x;
		string s;
		cin >> t >> s;
		maxt = max(maxt, t);
		a[i + 1] = t;
		if(s[0] == 'c'){
			cin >> k >> x;
			if((*cg[k].rbegin()).first == t) cg[k].pop_back();
			cg[k].push_back({t, x});
		}
		else ask.push_back(t);
	}
	m++;
	sort(a + 1, a + 1 + m);
	len = unique(a + 1, a + m + 1) - a - 1;
	for(int i = 1; i <= n; i++){
		cg[i].push_back({maxt + 1, 0});
		int h = c[i];
		for(int j = 0; j < cg[i].size() - 1; j++){
			l[++tot] = line(cg[i][j].second, h - cg[i][j].first * cg[i][j].second);
			modify(1, 0, len + 1, g(cg[i][j].first), g(cg[i][j + 1].first - 1), tot);
			h += (cg[i][j + 1].first - cg[i][j].first) * l[tot].k;
		}
	}
	for(int i = 0; i < ask.size(); i++){
		cout << query(1, 0, len + 1, g(ask[i])) << '\n';
	}
	return 0;
}
```
