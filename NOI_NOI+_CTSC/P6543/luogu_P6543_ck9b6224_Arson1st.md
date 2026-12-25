## [[CEOI2014] 007](https://www.luogu.com.cn/problem/P6543) 题解

### 最短路+分讨

题面说的基本清楚了，给出警家 $s$、匪家 $d$、AB 包点位置 $a,b$，一旦有包点被爆破了就算失败。

首先分别从 $s,d$ 开始跑一遍最短路，因为边权为 $1$，可以直接考虑 BFS。记从 $s$ 起始到 $a,b$ 的最短距离为 $dis1[a],dis1[b]$，从 $d$ 起始到 $a,b$ 的最短距离为 $dis2[a],dis2[b]$。计算 $\Delta_a=dis2[a]-dis1[a],\Delta_b=dis2[b]-dis1[b]$，$\Delta$ 的意义就是 007（警） 比 Dr.Null（匪） 先到包点的时间。根据题意两人起码要能同时到达 **同一** 包点，否则无论警怎么走， 匪都至少有一个单位时间下包。所以如果 $\Delta=\min(\Delta_a,\Delta_b)<0$，输出 $-1$ 即可。

现在考虑 **可能** 合法的情况：

注意到两个包点紧邻，所以一定有 $|dis1[a]-dis1[b]|\le 1,|dis2[a]-dis2[b]|\le 1$。如果我们记 $x=\min(dis1[a],dis1[b]),y=\min(dis2[a],dis2[b])$，不区分 $a,b$，那么无非出现这几种组合：（包点加粗，警家和匪家分别位于 $1,5$，守点用其到 $s,d$ 的距离组成的二元组描述）

|     与警家距离     |     与匪家距离     |                             图示                             |   守点    |
| :-------: | :-------: | :----------------------------------------------------------: | :-------: |
|  $(x,x)$  |  $(y,y)$  | ![](https://cdn.luogu.com.cn/upload/image_hosting/y7ekidq3.png) |           |
|  $(x,x)$  | $(y,y+1)$ | ![](https://cdn.luogu.com.cn/upload/image_hosting/po461m71.png) |  $(x,y)$  |
| $(x,x+1)$ |  $(y,y)$  | ![](https://cdn.luogu.com.cn/upload/image_hosting/gcex7xf2.png) |  $(x,y)$  |
| $(x,x+1)$ | $(y,y+1)$ | ![](https://cdn.luogu.com.cn/upload/image_hosting/ew7pbxqf.png) |  $(x,y)$  |
| $(x,x+1)$ | $(y+1,y)$ | ![](https://cdn.luogu.com.cn/upload/image_hosting/5tzslwt6.png)| $(x+1,y)$ |

有一个明显的性质：如果要出现 $(x,x),(y,y)$ 这样的组合，**到两个包点的最短路一定存在一个岔路口（称两个包点的连接），且一旦在连接分开后，我们就可以预见是在往哪个点转移**。

1. 如果 $\Delta_a\not=\Delta_b$，或属于图四的情况，那么我们最大只能取到 $\min(\Delta_a,\Delta_b)$。正确性显然，构造的方案（警去守的包点）已给出，可对照上表一一验证。

2. 此时 $\Delta_a=\Delta_b$，且属于图一的情况，那么我们就不能直接输出 $\Delta$ 了，因为题目有一句话：

	> 007 和 Dr. Null 都入侵了一个卫星系统，所以他们总是知道对方的位置

	两人都是有智慧的，在晚出发 $\Delta$ 的时间后，两人都可以同时走到任一点。再直接指定警的去向，可能导致警跑到了 $a$ 守包，但匪通过透视认出了行踪于是转 $b$ 的情况。总之，此时匪可以最终胜利的充要条件就是警先暴露行踪，跑去了错误的包点。反之亦然。所以有时我们需要预留单位时间的提前量，以保证警去了 $a$ 点才发现匪转的 $b$ 点时，能再抢先一步到 $b$ 点。

	既然双方都要晚暴露行踪，又要一直走最短路……到了这里可能你就反应过来了：两人行进路线一定是先走两条最短路径的公共部分，一直到连接处才转点。记警家到警连接的距离为 $c_1$，匪家到匪连接的距离为 $c_2$（也是 BFS 得到）。那么我们比较的就是警到警连接的时间 $c_1+\Delta$ 与匪到匪连接的时间 $c_2$ 哪个更长。明显 $c_1+\Delta<c_2$ 时，警先“误入歧途”，就得准备提前量，输出 $\Delta-1$。否则输出 $\Delta$。（顺便也满足 $\Delta=0$ 的不合法情况输出 $-1$ 的条件，省的特判）

```cpp
#include<bits/stdc++.h>
#define Counter return
#define Strike2 0
using namespace std;
const int N = 2e5+10;

queue<int> Q;
vector<int> E[N];
int n, m, s, t, a, b;
int dis[N], dit[N], sid[N], tid[N];

void bfs(int d[]) {
	while (!Q.empty()) {
		int u = Q.front(); Q.pop();
		for (int v : E[u]) {
			if (~d[v]) continue;
			d[v] = d[u] + 1; Q.push(v);
		}
	}
}

int main() {
	scanf("%d%d %d%d%d%d", &n, &m, &s, &t, &a, &b);
	for (int i = 1; i <= m; i ++) {
		int u, v; scanf("%d%d", &u, &v);
		E[u].push_back(v); E[v].push_back(u);
	}
	memset(dis, -1, sizeof dis); Q.push(s); dis[s] = 0; bfs(dis);
	memset(dit, -1, sizeof dit); Q.push(t); dit[t] = 0; bfs(dit);
	//两次bfs处理dis1、dis2 
	int der1 = dit[a] - dis[a], der2 = dit[b] - dis[b];
	//处理delta 
	if (min(der1, der2) < 0) printf("-1");
	else if (der1 == der2) {
		memset(sid, -1, sizeof sid);
		sid[a] = 0;	Q.push(a); bfs(sid);
		memset(tid, -1, sizeof tid);
		tid[b] = 0;	Q.push(b); bfs(tid);
		int c1 = 0, c2 = 0;
		for (int i = 1; i <= n; i ++) {
			if (sid[i] != tid[i]) continue;
			if (sid[i] + dis[i] == dis[a])
				c1 = max(c1, dis[i]);
			if (tid[i] + dit[i] == dit[a])
				c2 = max(c2, dit[i]);
		}
		//bfs处理c1、c2 
		if (c1 + der1 >= c2) printf("%d", der1);
		else printf("%d", der1-1);
	}
	else printf("%d", min(der1, der2));
	Counter Strike2;
}
```
