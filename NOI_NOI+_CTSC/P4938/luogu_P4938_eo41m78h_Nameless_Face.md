网络流题。感觉写网络流的人好少啊。

我们把每单位流量看成一点能量，一个点初始有多少能量，就从源点向该点连容量为初始能量值的边，表示源点向这个点提供了这些能量。一个点最后至少要多少能量值，就从这个点向汇点连容量为要求值的边。注意这个地方理论上是应该连下界为要求值、上界为正无穷的边的，可稍加思考就会发现没必要，因为按照这种方法如果所有向汇点连的边均满流那就已经满足了，至于源点多出来的流去哪我们并不关心，丢掉就行，而如果不能满流这样也能正常判断。

然后我们发现，题目给出的通道如果直接连会出现流量互相传递的情况，而我们只需要拆一下点，以此来限制流量只能从与源点连的入点连向与汇点连的出点走就行了。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct node{
	int to, val, next;
}ma[100007];
int from[100007], f[20007];
int head[20007], tot = 1, cur[20007];
int n, m, s, t, a[10007], b[10007], sum;
int ans[107][107], vis[20007], d[20007];
void made(){
	for(int i = 2;i <= tot;i += 2){
		int u = from[i];
		int v = ma[i].to;
		if(u == s || v == t || u > n || v <= n){
			continue;
		}
		if(v == u + n){
			a[u] = ma[i ^ 1].val;
		}else{
			ans[u][v - n] = ma[i ^ 1].val;
		}
	}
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
	for(int i = cur[u];i && lim;i = ma[i].next){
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
	cin >> n >> m;
	s = 0;
	t = n * 2 + 1;
	for(int i = 1;i <= n;++i){
		cin >> a[i];
		add(s, i, a[i]);
		from[tot] = s;
		add(i, s, 0);
		from[tot] = i;
	}
	for(int i = 1;i <= n;++i){
		cin >> b[i];
		sum += b[i];
		add(i + n, t, b[i]);
		from[tot] = i + n;
		add(t, i + n, 0);
		from[tot] = t;
	}
	for(int i = 1;i <= n;++i){
		add(i, i + n, 0x7fffffff);
		from[tot] = i;
		add(i + n, i, 0);
		from[tot] = i + n;
	}
	for(int i = 1;i <= m;++i){
		int u, v;
		cin >> u >> v;
		add(u, v + n, 0x7fffffff);
		from[tot] = u;
		add(v + n, u, 0);
		from[tot] = v + n;
		add(v, u + n, 0x7fffffff);
		from[tot] = v;
		add(u + n, v, 0);
		from[tot] = u + n;
	}
	int ans = 0;
	while(bfs()){
		memcpy(cur, head, sizeof(cur));
		ans += dfs(s, 0x7fffffff);
	}
	if(ans != sum){
		cout << "NO";
		return 0;
	}
	made();
	cout << "YES\n";
	for(int i = 1;i <= n;++i){
		for(int j = 1;j <= n;++j){
			if(i == j){
				cout << a[i] << " ";
			}else{
				cout << ::ans[i][j] << " ";
			}
		}
		cout << '\n';
	}
	return 0;
}
```
