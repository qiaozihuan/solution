~~这么好的紫题竟然还可以写题解，赶紧来水一篇~~

### [题意](https://www.luogu.com.cn/problem/P4177)

这道题是最大流的板子题，主要思考怎么建图。

### 思路

首先我们建立源点和汇点，这不用多说。然后我们将每个工作与源点连一条流量为收入的边，每个机器与汇点建一条流量为购买费用的边，每个工作与它所需的机器连一条流量为租用费用的边。最后我们用总收入减去最大流就可以得到答案。

### 代码如下

```cpp
#include<bits/stdc++.h>
#define int long long
#define inf 0x7f7f7f7f
using namespace std;
const int maxn = 1e5 + 100;
inline int read() {
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
int n , m , s , t , dis[maxn] , head[maxn] , cul[maxn] , tot = 1 , u , w , v;
struct node {
	int to , next , w;
}e[maxn << 6];
inline void add(int u , int v , int w) {
	e[++tot] = {v , head[u] , w};
	head[u] = tot;
}
inline bool bfs() {
	memset(dis , -1 , sizeof(dis));
	queue<int> q;
	q.push(s);
	dis[s] = 0;
	while(!q.empty()) {
		int u = q.front();
		q.pop();
		for(int i = head[u]; i; i = e[i].next) {
			int v = e[i].to;
			if(dis[v] == -1 && e[i].w) {
				dis[v] = dis[u] + 1;
				q.push(v);
			}
		}
	}
	return dis[t] != -1;
}
inline int dfs(int x , int sum) {
	if(x == t) return sum;
	int last = sum;
	for(int i = cul[x]; i; i = e[i].next) {
		cul[x] = i;
		int v = e[i].to;
		if(dis[v] == dis[x] + 1 && e[i].w) {
			int w = dfs(v , min(last , e[i].w));
			e[i].w -= w;
			e[i ^ 1].w += w;
			last -= w;
			if(!last) break;
		}
	}
	return sum - last;
}
signed main() {
	n = read();
	m = read();
	s = n + m + 1;
	t = s + 1;
	int sum = 0;
	for(int i = 1; i <= n; i++) {
		w = read();
		u = read();
		sum += w;
		add(s , i , w);
		add(i , s , 0);
		for(int j = 1; j <= u; j++) {
			v = read();
			w = read();
			add(i , v + n , w);
			add(v + n , i , 0);
		}
	}
	for(int i = 1; i <= m; i++) {
		w = read();
		add(i + n , t , w);
		add(t , i + n , 0);
	}
	int ans = 0;
	while(bfs()) {
		memcpy(cul , head , sizeof(head));
		ans += dfs(s , inf);
	}
	cout << sum - ans << endl;
	return 0;
} 
```
