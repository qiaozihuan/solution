学校模拟赛做到了，为梳理思路写下这篇题解。

## 题意

在平面直角坐标系的第一象限中，给你 $n$ 个“贡献点”$(x_i, y_i)$ 和 $m$ 个“检查点”$(x_i', y_i')$。“检查点”有时间顺序，每个检查点给出时都会向其左方和下方分别作水平和竖直直线，不断延伸直至与其它“检查点”发出的直线或坐标轴相交，并形成一个封闭图形。要求输出每个“检查点”在**给出时**所形成的封闭图形内包含的“贡献点”的个数。其中 $1 \le n, m \le 3 \times 10^5$。

保证点对 $(x_i, y_i)$ 两两不同，$x_i'$ 两两不同，$y_i'$ 两两不同。即“贡献点”位置不重复，“检查点”发出的直线不发生重合。

$1 \le n, m \le 3 \times 10^5$，$1 \le x_j, y_j, x'_j, y'_j \le 10^9$。

## 题解

#### Part 1：理清题意

可以通过手玩样例的方式搞懂这题想干嘛：

![](https://cdn.luogu.com.cn/upload/image_hosting/ajjzt3h9.png)

样例给的输出是：2 1 3 2。

第一个点很好理解，它圈住了两个点；第二个点也很好理解，只圈住一个点；第三个点虽然按照定义只圈到了 $(7, 5)$ 的点，但是看题目：**给出时**圈点数。而 $4$ 号“检查点”在 $3$ 号点之后才给出，所以在 $3$ 号点给出时是圈住了 $3$ 个点的。之后 $4$ 号点才把 $3$ 号点圈住的其中两个点圈住，所以答案是 $2$。

#### Part 2：解题

真的按照时间顺序，给出每个“检查点”时进行在线统计复杂度肯定会爆炸。正难则反，我们可以离线下来，求出最终情况后倒推回去。

将两种点全部按照 $(x_i, y_i, t_i)$ 的格式存起来，进行处理。

首先思考：离线后，如何找到将“贡献点”圈住的“检查点”。

一个很简单的想法：可以直接从“贡献点”（设为 $(x_0, y_0)$）的位置向右找到第一个 $x_0 \le x$ 的“检查点”。显然具有单调性，因此我们可以二分找到这个“检查点”。

但是这种想法在下面图示中就会假：（下面的叉是“贡献点”）

![](https://cdn.luogu.com.cn/upload/image_hosting/pr6sp4qm.png)

如图所示，按照上述方法找“检查点”，第一个不是我们想要的。形式化地说，在此种限制下，方法会失效：

$$
\begin{cases}
x_0 \le x_j \le x_i \\
y_i \le y_j \\
t_j \le y_j
\end{cases}
$$

因此，我们显然需要将 $(x_j, y_j)$ 从我们存储的集合中除去。我们可以令 $(x_j, y_j)$ 最先被处理，删去后便不必考虑这个“检查点”。

看到上面那么多的偏序，肯定是越少越好操作。自然而然地使用扫描线，按照 $(y_i, x_i, t_i)$ 分别为第一、二、三关键字降序排序，先消除 $y$ 的影响，这样考虑 $x$ 和 $t$ 的影响就好多了。

总结就是：碰到一个“检查点”时就删去满足上面条件的其它“检查点”。用代码实现就是直接`while`循环，找到第一个不满足条件的就`break`掉，因为后续的“检查点”绝对不可能满足上述条件，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/xxpe6rk6.png)

处理到红圈内的“检查点”时，会把打了红叉的“检查点”去掉，这样下面的小黑叉“贡献点”就不会收到影响了。

这样，我们上面的二分的想法就是正确的了。

接下来考虑两个“检查点”间的另一种情况：包含。

![](https://cdn.luogu.com.cn/upload/image_hosting/a2robp9s.png)

很简单，由于扫描线消除了 $y$ 的影响，所以我们直接找到第一个 $x_i \le x_j$ 的点 $(x_j, y_j)$ 即可。

综上，怎么从“贡献点”找到其所属的“检查点”，怎么除去其它“检查点”的影响，怎么处理包含关系这几个问题都解决了。这题就可做了。

最后倒序处理回去，处理到一个“检查点”直接找到它包含的“检查点”并加上它们的贡献，就是答案。可用并查集实现。

至于你问我这种情况：（“检查点”标的是时间，即这两个有先后顺序）

![](https://cdn.luogu.com.cn/upload/image_hosting/t22653eo.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

![](https://cdn.luogu.com.cn/upload/image_hosting/a9h6fsss.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

那么如果按你说的，在第一幅图里用这种方法，$2$ 号“检查点”找到它所包含的 $1$ 号检查点，还加上 $1$ 号点的贡献，那不就假了吗？

所以我们实现代码时耍一个小花招：在统计答案时按照时间倒序枚举，这样先处理后来的“检查点”$2$ 号，再处理“检查点”$1$ 号，就不会受影响了。

我还想过另一个问题：既然题目都提出了：保证 $x_i'$ 两两不同，$y_i'$ 两两不同，即“检查点”发出的直线不发生重合，那我们按照按照 $(y_i, x_i, t_i)$ 分别为第一、二、三关键字降序排序消除 $y$ 的影响，是不是后面的 $(x_i, t_i)$ 的排序是多余的？

我想了很久，才发现：我们排序的不止有“检查点”，还有“贡献点”啊。草。

## 代码

不懂的可以看看注释。

```cpp
#include <iostream>
#include <algorithm>
#include <set>
#define fs first
#define sc second
#define mp make_pair
#define pii pair <int, int>
using namespace std; 
const int N = 1e6+5;
int n, m, fa[N], outer[N], sum[N], ans[N];
set <pii> s;
int find(int x) { return fa[x] = fa[x] == x? x : find(fa[x]); }
void unite(int u, int v){
	int fu = find(u), fv = find(v);
	if (fu != fv){
		fa[fv] = fu;
		sum[fu] += sum[fv]; // 记得将贡献加上 
	} 
}
struct node{
	int x, y, t;
} a[2*N]; // 记得开两倍，因为贡献点和检查点都在这里面 
bool cmp(node x, node y){
	if (x.y != y.y) return x.y > y.y;
	if (x.x != y.x) return x.x > y.x;
	return x.t > y.t;
}
int main(){
	ios::sync_with_stdio(0); cin.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++) cin >> a[i].x >> a[i].y;
	cin >> m;
	for (int i = 1; i <= m; i++) cin >> a[i+n].x >> a[i+n].y, a[i+n].t = fa[i] = i;
	sort(a+1, a+n+m+1, cmp);
	for (int i = 1, x, t; i <= n+m; i++){
		x = a[i].x, t = a[i].t;
		pii pr(x, t);
		if (!t){ // 贡献点 
			auto it = s.lower_bound(pr); // upper也行 
			if (it != s.end()) sum[it->sc]++; // 贡献加1 
		} else { // 检查点 
			s.insert(pr);
			auto it = s.find(pr);
			while (it != s.begin() && (--it)->sc > t){ // 不是第一个 且关系成立 
				s.erase(it); // 删掉再找一个新的 
				it = s.find(pr); // 注意这里要重新找，因为你把it删掉后再++或--是错的 
			}
			it = ++s.find(pr);
			if (it != s.end()) outer[t] = it->sc; // 处理包含关系 
		}
	}
	for (int i = m; i >= 1; i--){ // 细节倒序枚举 
		ans[i] = sum[find(i)];
		if (outer[i]) unite(i, outer[i]);
	}
	for (int i = 1; i <= m; i++) cout << ans[i] << '\n';
	
	return 0;
}
```

## 后日谈

本人第一篇紫题题解。

打 CSP-S 的 T4 就给我出这题，考试开摆，闲的慌，用原题机一搜是紫，直接给我干傻了。
