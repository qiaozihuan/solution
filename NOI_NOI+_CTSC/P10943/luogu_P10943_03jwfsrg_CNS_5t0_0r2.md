比较板的二分图带权匹配。

注意到人之间是相互独立的，房子之间也是相互独立的，并且一个人只能住在一个房子里，这恰好满足二分图的建模条件。

对于任意 $i \in [1,n],j \in [1,n]$ 将第 $i$ 个人和第 $j$ 个房子连边，边权为两点的曼哈顿距离。最小费用就是最大权匹配中边权和最小者。

我用的是费用流写法，本题不卡费用流，所以用普通的 EK 就能过。

```cpp
#include<bits/stdc++.h>
#define int long long
#define x first
#define y second
using namespace std;
const int N = 5002,M = 5e4 + 9,INF = 0x3f3f3f3f3f3f3f3f;//5002好闪！ 
int n,m;
int s,t;
pair<int,int> l[N],r[N];
int cnt_l,cnt_r;
struct edge{
	int to,cap,cost,nex;
} e[M << 1];
int head[N],ecnt;
void addedge(int u,int v,int c,int w){
	ecnt++;
	e[ecnt] = (edge){v,c,w,head[u]};
	head[u] = ecnt;
}
int pre[N];
int flow[N],dis[N];
bool in_queue[N];
int SPFA(int s,int t){
	for(int i = 0;i <= cnt_l + cnt_r + 1;i++){
		dis[i] = INF;
		in_queue[i] = false;
	}
	flow[s] = INF;
	dis[s] = 0;
	queue<int> q;
	q.push(s);
	in_queue[N] = true;
	while(!q.empty()){
		int u = q.front();
		q.pop();
		in_queue[u] = false;
		for(int i = head[u];i;i = e[i].nex){
			int v = e[i].to,c = e[i].cap,w = e[i].cost;
			if(!c)
				continue;
			if(dis[v] > dis[u] + w){
				dis[v] = dis[u] + w;
				flow[v] = min(flow[u],c);
				pre[v] = i;
				if(!in_queue[v]){
					in_queue[v] = true;
					q.push(v);
				}
			}
		}
	}
	if(dis[t] == INF)
		return 0;
	return flow[t];
}
void update(int f){
	int cur = t;
	while(cur != s){
		int i = pre[cur];
		e[i].cap -= f;
		e[i ^ 1].cap += f;
		cur = e[i ^ 1].to;
	}
}
int max_flow,min_cost;
void clear(){
	ecnt = 1;
	max_flow = min_cost = 0;
	for(int i = 0;i <= cnt_l + cnt_r + 1;i++)
		head[i] = 0;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	while(1){
		cin >> n >> m;
		if(!n && !m)
			return 0;
		cnt_l = cnt_r = 0;
		for(int i = 1;i <= n;i++){
			char str[N];
			cin >> (str + 1);
			for(int j = 1;j <= m;j++){
				if(str[j] == 'H')
					l[++cnt_l] = make_pair(i,j);
				if(str[j] == 'm')
					r[++cnt_r] = make_pair(i,j);
			}
		}
		clear();
		s = 0;t = cnt_l + cnt_r + 1;
		for(int i = 1;i <= cnt_l;i++){
			for(int j = 1;j <= cnt_r;j++){
				addedge(i,j + cnt_l,1,abs(l[i].x - r[j].x) + abs(l[i].y - r[j].y));
				addedge(j + cnt_l,i,0,-(abs(l[i].x - r[j].x) + abs(l[i].y - r[j].y)));
			}
		}
		for(int i = 1;i <= cnt_l;i++){
			addedge(s,i,1,0);
			addedge(i,s,0,0);
		}
		for(int i = cnt_l + 1;i <= cnt_l + cnt_r;i++){
			addedge(i,t,1,0);
			addedge(t,i,0,0);
		}
		while(1){
			int f = SPFA(s,t);
			if(!f)
				break;
			max_flow += f;
			min_cost += f * dis[t];
			update(f);
		}
		cout << min_cost << '\n';
	}
	return 0;
}
```
