Lyd 蓝书上的题。

本题要求二分图最大匹配的不可行边。

等价于求跑完最大流后，残量网络中两个端点不在同一个强连通分量中的点对。因为如果形成强连通分量成环，那么连接两个端点的边可以任取，不是不可行边。

实现即可。

Code:

```python
#include<bits/stdc++.h>
using namespace std;;
const int maxn = 400010;
const int maxm = 20010;
const int inf = 0x3f3f3f3f;
int nxt[maxn],head[maxm],ver[maxn],tot = 1;
int edg[maxn],now[maxm],d[maxm],n,m,s,t,id[maxn];
int low[maxn],dfn[maxn],ins[maxn],stk[maxn],c[maxn];
int num,cnt,top,tt;
inline int read(){
	int x = 0,f = 1; char c = getchar();
	while('0' > c || c > '9') c = getchar();
	while('0' <= c && c <= '9') x = x * 10 + c - '0',c = getchar();
	return x * f;
}
void add(int x,int y,int z,int d){
	ver[++tot] = y,edg[tot] = z,id[tot] = d,nxt[tot] = head[x],head[x] = tot;
	ver[++tot] = x,edg[tot] = 0,id[tot] = d,nxt[tot] = head[y],head[y] = tot;
}
bool bfs(){
	memset(d,0,sizeof d); memcpy(now,head,sizeof head);
	queue<int> q; q.push(s); d[s] = 1;
	while(!q.empty()){
		int x = q.front(); q.pop();
		for(int i = head[x] ; i ; i =nxt[i]){
			int y = ver[i];
			if(edg[i] && !d[y]){
				d[y] = d[x] + 1;
				if(y == t) return 1;
				q.push(y);
			}
		}
	} return 0;
}
int dinic(int x,int flow){
	if(x == t) return flow;
	int rest = flow,k,i;
	for(i = now[x] ; i && rest ; i = nxt[i]){
		int y = ver[i];
		if(edg[i] && d[y] == d[x] + 1){
			k = dinic(y,min(edg[i],rest));
			if(!k) d[y] = 0;
			edg[i] -= k,edg[i ^ 1] += k,rest -= k;
		}
	} return flow - rest;
}
int Dinic(){
	int x,y = 0;
	while(bfs()) while(x = dinic(s,inf)) y += x;
	return y;
}
void tarjan(int x){
	dfn[x] = low[x] = ++num;
	stk[++top] = x,ins[x] = 1;
	for(int i = head[x] ; i ; i = nxt[i]){
		int y = ver[i],z = edg[i];
		if(!z) continue;
		if(!dfn[y]) tarjan(y),low[x] = min(low[x],low[y]);
		else if(ins[y]) low[x] = min(low[x],dfn[y]);
	}
	if(dfn[x] == low[x]){
		cnt += 1; int y;
		do{y = stk[top--],c[y] = cnt,ins[y] = 0;} 
		while(x != y);
	}
}
int main(){
	//freopen("a.txt","r",stdin);
	cin >> n >> m >> tt;
	for(int i = 1 ; i <= tt ; i ++){
		int u = read(),v = read() + n;
		add(u,v,1,i);
	}
	s = 0,t = n + m + 1;
	for(int i = 1 ; i <= n ; i ++) add(s,i,1,inf);
	for(int i = 1 ; i <= m ; i ++) add(i + n,t,1,inf);
	
	int f = Dinic(); vector<int> ans;
	for(int i = 1 ; i <= n + m ; i ++) if(!dfn[i]) tarjan(i);
	for(int x = 1 ; x <= n ; x ++){
		for(int i = head[x] ; i ; i = nxt[i]){
			int y = ver[i];
			if(c[x] != c[y] && edg[i] && x != s && x != t && y != s && y != t){
				ans.push_back(id[i]);
			}
		}
	}
	printf("%d\n",(int)ans.size());
	sort(ans.begin(),ans.end());
	for(int i = 0 ; i < ans.size() ; i ++) printf("%d ",ans[i]);
	return 0;
}
```
