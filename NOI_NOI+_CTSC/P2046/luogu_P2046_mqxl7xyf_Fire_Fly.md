## [原题传送门](https://www.luogu.com.cn/problem/P2046)

## 前置芝士

~~众所周知~~，对偶图上的最短路等于原图的最小割。

## 思路

这道题我们可以很容易地发现这是一道最小割，但我们如果直接跑最小割的话一定会超时，所以我们运用前置知识，先把网格图转化为对偶图，再跑一遍最短路，就可以快速的通过了。

## 建图

![](https://cdn.luogu.com.cn/upload/image_hosting/wt9i0xpo.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

（图中蓝点为平面图中的点，红点为对偶图中的点）

而方格图转对偶图建边也非常简单，只需要将平面图中的每一条边顺时针旋转 90 度即可。

like this

![](https://cdn.luogu.com.cn/upload/image_hosting/97wptsca.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

最后将上方和左方连到外面的边连到源点，右边和下方连到外面的边连到汇点，以源点为起点，汇点为终点跑最短路即可。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define inf 0x7f7f7f7f
using namespace std;
const int maxn = 1e6 + 100;
inline int read() {
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
int n , dis[maxn] , head[maxn] , cul[maxn] , tot = 1 , s , t , vis[maxn];
struct edge {
	int to , w;
};
vector<edge> tt[maxn];
struct node {
	int to , next , w;
}e[maxn];
inline void add(int u , int v , int w) {
	e[++tot] = {v , head[u] , w};
	head[u] = tot;                           
}
inline void spfa() {
	memset(dis , inf , sizeof(dis));
	dis[s] = 0;
	queue<int> q;
	q.push(s);
	while(!q.empty()) {
		int u = q.front();
		q.pop();
		vis[u] = 0;
		for(auto y:tt[u]) {
			int v = y.to;
			if(dis[v] > dis[u] + y.w) {
				dis[v] = dis[u] + y.w;
				if(!vis[v]) {
					vis[v] = 1;
					q.push(v);
				}
			}
		}
	}
	printf("%lld\n" , dis[t]);
}
inline int wei(int x , int y) {
	return (x - 1) * n + y;
}
signed main() {
	n = read();
	s = 0;
	t = (n + 1) * (n + 1) + 1;
	for(int i = 1; i <= n + 1; i++) {
		for(int j = 1; j <= n; j++) {
			int w = read();
			if(i == 1) {
				tt[s].push_back({wei(i , j) , w});
			}else if(i == n + 1) {
				tt[wei(i - 1 , j)].push_back({t , w});
			}else {
				tt[wei(i - 1 , j)].push_back({wei(i , j) , w});
			}
		}
	}
	for(int i = 1; i <= n; i++) {
		for(int j = 1; j <= n + 1; j++) {
			int w = read();
			if(j == 1) {
				tt[wei(i , j)].push_back({t , w});
			}else if(j == n + 1) {
				tt[s].push_back({wei(i , j - 1) , w});
			}else {
				tt[wei(i , j)].push_back({wei(i , j - 1) , w});
			}
		}
	}
	for(int i = 1; i <= n + 1; i++) {
		for(int j = 1; j <= n; j++) {
			int w = read();
			if(i == 1) {
				tt[wei(i , j)].push_back({s , w});
			}else if(i == n + 1) {
				tt[t].push_back({wei(i - 1 , j) , w});
			}else {
				tt[wei(i , j)].push_back({wei(i - 1 , j) , w});
			}
		}
	}
	for(int i = 1; i <= n; i++) {
		for(int j = 1; j <= n + 1; j++) {
			int w = read();
			if(j == 1) {
				tt[t].push_back({wei(i , j) , w});
			}else if(j == n + 1) {
				tt[wei(i , j - 1)].push_back({s , w});
			}else {
				tt[wei(i , j - 1)].push_back({wei(i , j) , w});
			}
		}
	}
	spfa();
	return 0;
} 
```
