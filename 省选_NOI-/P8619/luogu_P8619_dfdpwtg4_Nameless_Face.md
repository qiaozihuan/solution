前言：比较板子的最小割，感觉和狼和羊的故事还有海拔关系不小。所以这题为什么没人写呢？

首先阅读题目，发现如下约束：
- 每个格子要么被选要么被放弃。
- 相邻的两个格子若被选择状态不同则必须在中间建围栏。

很容易发现这就是最小割板题，先套路的建出部分边：
- 源点向正权点连边，容量为点权。
- 负权点向汇点连边，容量为负点权。
- 相邻点之间建双向边，容量均为该位置栅栏的成本。

最后还剩组成边界的栅栏没有被处理，我们思考一个点属于源点可达点集和汇点可达点集的意义就会发现，还应从边界上的方格向汇点连边，将这些栅栏作为容量。建完图跑最大流就行了。

解释一下边界栅栏的意义：一个格子属于源点可达点集意味着接受建栅栏的代价、获得对应收益，一个格子属于汇点可达点集意味着放弃其收益来避免过大代价，边界上的栅栏若被建设就代表对应的方格被选择，即将他与汇点相连的边割掉，既然栅栏另一侧没有方格就直接将他与汇点连边就行了。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct edge{
	int to, next, val;
} ma[1000007];
int head[50007], tot = 1, d[50007], cur[50007];
int m, n, s, t, sum;
int a[205][205], b[205][205], c[205][205];
int read(){
	int k = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '-'){
			f = -1;
		}
		c = getchar();
	}
	while(c >= '0' && c <= '9'){
		k = k * 10 + c - '0';
		c = getchar();
	}
	return k * f;
}
int id(int x, int y){
	return (x - 1) * n + y;
}
void add(int x, int y, int val){
	ma[++tot].to = y;
	ma[tot].val = val;
	ma[tot].next = head[x];
	head[x] = tot;
}
int bfs(){
	queue<int> q;
	memset(d, 0, sizeof(d));
	q.push(s);
	d[s] = 1;
	while(!q.empty()){
		int u = q.front();
		q.pop();
		for(int i = head[u];i;i = ma[i].next){
			int v = ma[i].to;
			if(!d[v] && ma[i].val){
				d[v] = d[u] + 1;
				q.push(v);
				if(v == t){
					return 1;
				}
			}
		}
	}
	return 0;
}
int dfs(int u, int lim){
	if(u == t || !lim){
		return lim;
	}
	int ans = 0;
	for(int i = cur[u];i;i = ma[i].next){
		cur[u] = i;
		int v = ma[i].to;
		if(d[v] == d[u] + 1 && ma[i].val){
			int f = dfs(v, min(lim, ma[i].val));
			if(!f){
				d[v] = 0;
				continue;
			}
			ma[i].val -= f;
			ma[i ^ 1].val += f;
			ans += f;
			lim -= f;
			if(!lim){
				break;
			}
		}
	}
	return ans;
}
signed main(){
	m = read();
	n = read();
	s = 0;
	t = n * m + 1;
	for(int i = 1;i <= m;++i){
		for(int j = 1;j <= n;++j){
			a[i][j] = read();
		}
	}
	for(int i = 1;i <= m + 1;++i){
		for(int j = 1;j <= n;++j){
			b[i][j] = read();
		}
	}
	for(int i = 1;i <= m;++i){
		for(int j = 1;j <= n + 1;++j){
			c[i][j] = read();
		}
	}
	for(int i = 1;i <= m;++i){
		for(int j = 1;j <= n;++j){
			int u = id(i, j);
			int val = a[i][j];
			if(val > 0){
				add(s, u, val);
				add(u, s, 0);
				sum += val;
			}
			if(val < 0){
				add(u, t, -val);
				add(t, u, 0);
			}
		}
	}
	for(int i = 1;i < m;++i){
		for(int j = 1;j <= n;++j){
			int u = id(i, j);
			int v = id(i + 1, j);
			int w = b[i + 1][j];
			add(u, v, w);
			add(v, u, w);
		}
	}
	for(int i = 1;i <= m;++i){
		for(int j = 1;j < n;++j){
			int u = id(i, j);
			int v = id(i, j + 1);
			int w = c[i][j + 1];
			add(u, v, w);
			add(v, u, w);
		}
	}
	for(int j = 1;j <= n;++j){
		add(id(1, j), t, b[1][j]);
		add(t, id(1, j), 0);
		add(id(m, j), t, b[m + 1][j]);
		add(t, id(m, j), 0);
	}
	for(int i = 1;i <= m;++i){
		add(id(i, 1), t, c[i][1]);
		add(t, id(i, 1), 0);
		add(id(i, n), t, c[i][n + 1]);
		add(t, id(i, n), 0);
	}
	int ans = 0;
	while(bfs()){
		memcpy(cur, head, sizeof(head));
		ans += dfs(s, 0x7fffffff);
	}
	cout << sum - ans << endl;
	return 0;
}


/*
Carmen triste nos non canimus  
Etsi flentes pro nostrorum malo  
Sed non lacrima tollit dura  
Patria somno non potest reddi
*/
```
