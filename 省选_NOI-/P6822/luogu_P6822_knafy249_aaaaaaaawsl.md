果然还是写的全面一点吧。

为了方便阅读，下文原图的边点权不变，**新图**的**边点权**用黑体表示。最短路只**在新图**上跑，和原图没有关系。

----

对于一个点，经过这个点的代价是进入和离开这个点的两条边的边权的较大值，所以可以想到一个比较暴力的方法：建新图，对于一个点，把它连着的每条边看做一个**点**，把每一条边对应的**点**向其他的边对应的**点**连**边**，**边权**为这两条边边权的最大值。等于模拟了经过这两条原边的情况。

如下图。

![](https://cdn.luogu.com.cn/upload/image_hosting/3490vm24.png)

黑图为原图，红图为**新图**。

这样建一个虚拟源点，与 $1$ 号点连边，边权为 $0$，建一个虚拟汇点，与 $n$ 号点连边，边权为 $0$。把这些加上题目所给的图作为原图，然后建出**新图**，在**新图**上以虚拟源点与 $1$ 号点连的边对应的**点**为原点在**新图**上跑最短路，取出 $n$ 号点与虚拟汇点连的边对应的**点**的 $dis$ 即可。

考虑对于一个点所连的每条边都向所连的其他边连**新边**，所以**新图**的**边数**为 $O(m^2)$ 级别，比如菊花图的**新图**（例子没有很好的表示主要是因为画不开了）。所以考虑优化建图。

首先把一条边用两个**点**表示，注意这里不是原图中这条边所连的两点。

然后两个**点**之间连**双向边**，**边权**为原图中该边边权。

这两个**点**的理解有点抽象，它的作用是给**边**定向。对于一条边 $(u,v)$ 其中表示它的两个**点**中其中一个表示从 $u$ 走到 $v$，另一个表示从 $v$ 走到 $u$。然后对于原图中某个点 $u$ 连接的所有边，如果按照边权排序，从小到大为 $e_1, e_2 , \dots ,e_x$ 其对应的**点对**为 $(a_1, b_1),(a_2, b_2), \dots,(a_x, b_x)$，其中 $a$ 表示拆分边后表示走向 $u$ 这种状态对应的**点**，那么连**有向边** $(a_i, a_{i+1})$ **边权**为原边边权之差，再连边 $(a_{i + 1}, a_{i})$ **边权**为 $0$。

向前文所提在原图上连上虚拟源汇点，然后整张图按这种构造方式建新图。跑最短路即可。

如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/mcc03kqw.png)

在一条边两侧，颜色不同，有着**权值**相同的**边**的**点**为该边拆出来的两个**点**，相同颜色的**点**为指向相同的**边**对应的**点**。

为什么这样建图是正确的？

考虑当前在 $u$ 点，此时也代表着处于新图上的代表着走入这个点的边拆出的**点**，当要跨越一个点的时候，首先要转变到走出这个点的边拆出来的**点**，这个过程中累加了这条边的权值 $v$，即图中不同颜色**点**之间的转化。然后跨越这个点走下一条边，此时由于按照权值大小排序后从小到大按照差分值为**权值**连的**正向边**，$0$ 权值连的**反向边**，所以如果走到一个边权更大的边上，就会继续累加 $\det v$，如果走到更小的边上，就会累加零，等于在走过这一个点的时候得到了 $\max(v_1, v_2)$。

如果还不懂就照着图走一走，从**绿点**开始走，走到**黄点**结束。

------

可以看出只要定向与连边是一致的，和具体那个**点**代表向内向外走是没关系的。所以下面代码为了好写把向外走的**点**和向内走的**点**颠倒了一下。

```

#include<iostream>
#include<cstring>
#include<algorithm>
#include<cstdio>
#include<queue>
#define int long long

using namespace std;

inline int read(){
	register int x = 0, f = 1; register char ch = getchar();
	for(; ch > '9' || ch < '0'; ch = getchar()) if(ch == '-') f = -1;
	for(; ch >= '0' && ch <= '9'; ch = getchar()) x = (x << 1) + (x << 3) + (ch ^ '0');
	return x * f;
}

int n, m, S, T;
const int N = 4e5 + 10;
const int M = 8e5 + 10;

struct Graph{
	int head[N], Next[M << 1], e[M << 1], idx = 1, val[M << 1];
	inline void add(int a, int b, int c){
		e[++ idx] = b; Next[idx] = head[a]; head[a] = idx; val[idx] = c;
	}
}G1, G2;

int tmp[N];
int vis[N];

inline bool cmp(int a, int b){
	return G1.val[a] < G1.val[b];
}

void dfs(int now){
	int cnt = 0; vis[now] = 1;
	for(int i = G1.head[now]; i; i = G1.Next[i]){
		int j = G1.e[i];
		if(vis[j]) continue;
		dfs(j);
	}
	for(int i = G1.head[now]; i; i = G1.Next[i]) tmp[++ cnt] = i;
	sort(tmp + 1, tmp + cnt + 1, cmp);
	for(int i = 1; i < cnt; ++ i){
		G2.add(tmp[i], tmp[i + 1], G1.val[tmp[i + 1]] - G1.val[tmp[i]]);
		G2.add(tmp[i + 1], tmp[i], 0);
	}
}

struct node{
	int pos, val;
	inline bool operator < (const node &a) const{
		return a.val < val;
	}
};

priority_queue<node> q;

int dist[N], vs[N];
void dij(){
	memset(dist, 63, sizeof dist); 
	q.push(node{S, 0}); dist[S] = 0;
	while(!q.empty()){
		node tp = q.top();
		q.pop();
		int now = tp.pos;
		if(vs[now]) continue;
		vs[now] = 1;
		for(int i = G2.head[now]; i; i = G2.Next[i]){
			int j = G2.e[i];
			if(dist[j] > dist[now] + G2.val[i]){
				dist[j] = dist[now] + G2.val[i];
				if(!vs[j]) q.push(node{j, dist[j]});
			}
		}
	}
}

signed main(){
	n = read(); m = read();
	for(int i = 1; i <= m; ++ i){
		int a = read(), b = read(), c = read();
		G1.add(a, b, c);
		G1.add(b, a, c);
		G2.add(G1.idx, G1.idx ^ 1, c);
		G2.add(G1.idx ^ 1, G1.idx, c);
	}
	G1.add(n + 1, 1, 0); S = G1.idx;
	G1.add(1, n + 1, 0);
	G2.add(G1.idx, G1.idx ^ 1, 0);
	G2.add(G1.idx ^ 1, G1.idx, 0);
	G1.add(n + 2, n, 0);
	G1.add(n, n + 2, 0); T = G1.idx;
	G2.add(G1.idx, G1.idx ^ 1, 0);
	G2.add(G1.idx ^ 1, G1.idx, 0);
	dfs(n + 1);
	dij();
	printf("%lld", dist[T]);
	return 0;
}

```
