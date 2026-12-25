首先，我们阅读题目，发现题目所给关键信息被做成了阅读理解，尝试从题目中一点点挖信息：

- “如今，我们的西安之旅即将结束”：本题起点为西安。
- 第二自然段：中间必须经过上海，从上海经过任意路线抵达青岛，从青岛再经过任意路线抵达上海。
- “于每个机场，我们只能到达它一次”：任意一点只能到达一次。
- 第五、六自然段：若选择获得补偿，则第一次必须在浦东落地转机至虹桥、第二次落地虹桥转机至浦东，否则第一次必须落地虹桥、在虹桥离开，第二次在浦东落地、在浦东离开。
- 第七自然段：限制只能走飞机。
- 第八自然段：提出要求，即不限制路径长度，但限制总费用。

值得注意的是，第五、六自然段的转机补偿并不违反每一点只能到达一次的限制。

做完阅读理解后，我们发现最大流难以同时刻画点被经过的次数与总费用，因此考虑使用费用流求解：
我们可以用流量来限制方案合法性，用费用来描述方案代价。

确定采用哪种模型以后，我们发现本题中的路线限制如果直接建图的话，就算可以满足也会导致建图极其繁琐，所以我们考虑进一步转化题目限制：我们发现本题所有边都是双向边，因此西安到上海、上海到青岛、青岛到上海可以被转换成西安到上海、青岛到上海、青岛到上海，这三条路线不能经过重复的点。事实上，这一步转化与航空路线问题相同。

做完这一个转化后，我们发现此时的建图就非常的板子了：每一个点拆成入点和出点，入点向出点连容量为一、费用为零的边；对于每一条边，从起始点出点向终点入点连容量无限、费用为边权的边；从超级源点向西安入点建容量为一的边，向青岛入点建容量为二的边；从浦东出点向超级汇点建容量为一的边，从虹桥出点向汇点建容量为二的边。  
特殊的，对于虹桥和青岛，其内部边容量限制应为二。

建完图跑最小费用最大流，若最大流为三，则输出最小费用，否则无解。

给出本题代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
struct edge{
	int from, to, cost;
}e[20007];
struct node{
	int to, val, cost;
}ma[400007];
map<string, int> p;
int ans_cost, ans_f;
int m, s, t, cnt, T;
int head[400007], tot = 1;
int cur[400007], dis[400007];
int vis[400007], nxt[400007];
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
void add(int x, int y, int val, int cost){
	ma[++tot].to = y;
	ma[tot].val = val;
	ma[tot].cost = cost;
	nxt[tot] = head[x];
	head[x] = tot;
}
int spfa(){
	queue<int> q;
	for(int i = s;i <= t;++i){
		dis[i] = 1e9;
		vis[i] = 0;
	}
	dis[s] = 0;
	vis[s] = 1;
	q.push(s);
	while(!q.empty()){
		int u = q.front();
		q.pop();
		vis[u] = 0;
		for(int i = head[u];i;i = nxt[i]){
			int v = ma[i].to;
			if(ma[i].val){
				if(dis[v] > dis[u] + ma[i].cost){
					dis[v] = dis[u] + ma[i].cost;
					if(!vis[v]){
						vis[v] = 1;
						q.push(v);
					}
				}
			}
		}
	}
	return dis[t] != 1e9;
}
int dfs(int u, int lim){
	if(u == t || !lim){
		return lim;
	}
	vis[u] = 1;
	int ans = 0;
	for(int i = cur[u];i;i = nxt[i]){
		cur[u] = i;
		int v = ma[i].to;
		if(!vis[v] && ma[i].val && dis[v] == dis[u] + ma[i].cost){
			int f = dfs(v, min(lim, ma[i].val));
			if(f){
				ma[i].val -= f;
				ma[i ^ 1].val += f;
				ans_cost += f * ma[i].cost;
				lim -= f;
				ans += f;
				if(!lim){
					break;
				}
			}
		}
	}
	vis[u] = 0;
	return ans;
}
signed main(){
	T = read();
	while(T--){
		p.clear();
		memset(head, 0, sizeof(head));
		tot = 1;
		cnt = 0;
		ans_f = 0;
		ans_cost = 0;
		m = read();
		for(int i = 1;i <= m;++i){
			string u, v;
			int c;
			cin >> u >> v;
			c = read();
			if(!p.count(u)){
				p[u] = ++cnt;
			}
			if(!p.count(v)){
				p[v] = ++cnt;
			}
			e[i] = {p[u], p[v], c};
		}
		s = 0;
		t = cnt * 2 + 1;
		for(int i = 1;i <= m;++i){
			add(e[i].from + cnt, e[i].to, 0x7fffffff, e[i].cost);
			add(e[i].to, e[i].from + cnt, 0, -e[i].cost);
			add(e[i].to + cnt, e[i].from, 0x7fffffff, e[i].cost);
			add(e[i].from, e[i].to + cnt, 0, -e[i].cost);
		}
		for(int i = 1;i <= cnt;++i){
			if(i == p["Qingdao"] || i == p["Hongqiao"]){
				add(i, i + cnt, 2, 0);
				add(i + cnt, i, 0, 0);
			}else{
				add(i, i + cnt, 1, 0);
				add(i + cnt, i, 0, 0);
			}
		}
		add(s, p["Xian"], 1, 0);
		add(p["Xian"], s, 0, 0);
		add(s, p["Qingdao"], 2, 0);
		add(p["Qingdao"], s, 0, 0);
		add(p["Hongqiao"] + cnt, t, 2, 0);
		add(t, p["Hongqiao"] + cnt, 0, 0);
		add(p["Pudong"] + cnt, t, 1, 0);
		add(t, p["Pudong"] + cnt, 0, 0);
		while(spfa()){
			memcpy(cur, head, sizeof(head));
			ans_f += dfs(s, 0x7fffffff);
		}
		if(ans_f == 3){
			cout << ans_cost << '\n';
		}else{
			cout << -1 << '\n';
		}
	}
	return 0;
}
```
