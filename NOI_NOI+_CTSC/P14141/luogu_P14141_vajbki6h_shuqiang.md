~~这么简单的题我居然不会。~~

考虑在每一个时间发射迫击炮会怎么样。

如图是每一个时间敌人可能走到的位置：

![](https://cdn.luogu.com.cn/upload/image_hosting/g2zqbb26.png)

假设我们在第二时刻发射炮弹 $1,2$ 那么就会变成如图的样子：

![](https://cdn.luogu.com.cn/upload/image_hosting/kwtyk1s4.png)

~~有点抽象~~，发现没有，由于路程长度一定为 $n+m-2$，**爆炸后左下角的部分全部都走不了**。

所以为了让火力覆盖，我们要找到一条线，使得它从左下方走到右上方，这个线长这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/juf9iyss.png)

然后如果将绿色的点都可以当作起点，蓝色的线都可以当作终点，这些线的权值为矩形大小，这个就可以当成一个最短路问题。

根据上面的观察，爆炸后左下角的部分全部都走不了，所以往下走和往左走都是可以的，所以对于每一个点往左边和下边连一条权值为 $0$ 的边。

那么这个线怎么找呢？

设这个矩形的左下角为 $(xl_i,yl_i)$，右上角为 $(xr_i,yr_i)$。

容易观察到一个规律：一条线上所有点的横坐标和纵坐标之和相等，范围是 $[xl_i+yl_i,xr_i+yr_i]$，遍历这个范围，设为 $s$，然后随意找一个横坐标 $x$，显然满足：

$$
xl_i \le x \le xr_i
$$

那么纵坐标为 $s-x$，同样满足：

$$
yl_i \le s-x \le yr_i
$$

解得：

$$
s-yr_i \le x \le s-yl_i
$$

然后可以得到线段的 $x$ 坐标范围为 $[\min(xl_i,s-yr_i),\max(xr_i,s-yl_i)]$，注意这里由于炮弹连接两个点，所以可以让右边界加 $1$。

线段结构体参考代码：

```cpp
struct Line{
	int l, r, s, cost, id;
};
vector<Line> a;
```


输入线段参考代码：

```cpp
cin >> xl >> yl >> xr >> yr;
for(int i = xl+yl; i <= xr+yr; i++){
    a.push_back({max(xl, i-yr), min(xr, i-yl)+1, i, (xr - xl + 1) * (yr - yl + 1)});
}
```

连边参考代码：
```cpp
for(Line i: a){
    if(id(i.r-1, i.s-i.r) == id(1, 0) && id(i.l-1, i.s-i.l) == id(0, 1)) continue;
    if(id(i.r-1, i.s-i.r) == id(n, m-1) && id(i.l-1, i.s-i.l) == id(n-1, m)) continue;
    g[id(i.r-1, i.s-i.r)].push_back({id(i.l-1, i.s-i.l), i.cost});
}
```

注意时刻 $0$ 和 $n+m-1$ 时不能发射炮弹，所以不能连接边 $(1,0)$ 到 $(0,1)$ 和边 $(n,m-1)$ 到 $(n-1,m)$。

最后就是输出方案了，这个就可以建反向边，然后对于每个点的最短路如果减去一条边的权值等于另一个点的最短路，那么这个边所在矩形就是其中一个炮弹。

输出方案参考代码：

```cpp
void dfs(int u){
	for(auto i: f[u]){
		if(dis[u] == dis[i.v] + i.w){
			b[i.id][i.t] = 1;
			dfs(i.v);
			return;
		}
	}
}
```

当 $n,m,k$ 同阶时时间复杂度 $\mathcal{O}(n^2 \log n^2)$，空间复杂度 $\mathcal{O}(n^2)$，可以通过。

:::success[参考代码]
```cpp
#include<iostream>
#include<vector>
#include<queue>

using namespace std;
typedef long long ll;

const int N = 1010, M = 1e6 + 3e3 + 10;
int n, m, k, xl, yl, xr, yr;
bool vis[M], b[N][N*2]; ll dis[M];
vector<pair<int, int> > g[M];

struct Line{
	int l, r, s, cost, id;
};
vector<Line> a;

int id(int x, int y){
	return x+y*(n+1);
}

struct Node{
	int v; ll w;
	
	bool operator < (const Node & o) const{
		return w > o.w;
	}
};
priority_queue<Node> pq;

struct Node2{
	int v, w, id, t;
};
vector<Node2> f[M];

void dfs(int u){
	for(auto i: f[u]){
		if(dis[u] == dis[i.v] + i.w){
			b[i.id][i.t] = 1;
			dfs(i.v);
			return;
		}
	}
}

int main(){
	cin >> n >> m >> k;
	for(int j = 1; j <= k; j++){
		cin >> xl >> yl >> xr >> yr;
		for(int i = xl+yl; i <= xr+yr; i++){
			a.push_back({max(xl, i-yr), min(xr, i-yl)+1, i, (xr - xl + 1) * (yr - yl + 1), j});
		}
	}
	for(Line i: a){
		if(id(i.r-1, i.s-i.r) == id(1, 0) && id(i.l-1, i.s-i.l) == id(0, 1)) continue;
		if(id(i.r-1, i.s-i.r) == id(n, m-1) && id(i.l-1, i.s-i.l) == id(n-1, m)) continue;
		g[id(i.r-1, i.s-i.r)].push_back({id(i.l-1, i.s-i.l), i.cost});
		f[id(i.l-1, i.s-i.l)].push_back({id(i.r-1, i.s-i.r), i.cost, i.id, i.s-2});
	}
	for(int i = 0; i < n; i++){
		for(int j = 0; j <= m; j++){
			g[id(i, j)].push_back({id(i+1, j), 0});
			f[id(i+1, j)].push_back({id(i, j), 0, 0, 0});
		}
	}
	for(int i = 0; i <= n; i++){
		for(int j = 1; j <= m; j++){
			g[id(i, j)].push_back({id(i, j-1), 0});
			f[id(i, j-1)].push_back({id(i, j), 0, 0, 0});
		}
	}
	pq.push({id(0, 0), 0});
	pq.push({id(n, m), 0});
	for(int i = 1; i < id(n, m); i++) dis[i] = 1e18;
	while(pq.size()){
		Node tp = pq.top();
		pq.pop();
		if(vis[tp.v]) continue;
		dis[tp.v] = tp.w; vis[tp.v] = 1;
		for(auto ed: g[tp.v]){
			int v = ed.first; ll w = ed.second;
			if(dis[v] > dis[tp.v] + w){
				dis[v] = dis[tp.v] + w;
				pq.push({v, dis[v]});
			}
		}
	}
	ll ans = 1e18, ed;
	for(int i = 1; i < n; i++){
		if(ans > dis[id(i, m)]){
			ans = dis[id(i, m)];
			ed = id(i, m);
		}
	}
	for(int i = 1; i <= m; i++){
		if(ans > dis[id(0, i)]){
			ans = dis[id(0, i)];
			ed = id(0, i);
		}
	}
	if(ans == 1e18) cout << "Impossible!\n";
	else{
		dfs(ed);
		cout << ans << '\n';
		for(int i = 1; i <= k; i++){
			for(int j = 1; j <= n+m-2; j++) cout << b[i][j] << ' ';
			cout << '\n';
		}
	}
	return 0;
} 
```

:::
