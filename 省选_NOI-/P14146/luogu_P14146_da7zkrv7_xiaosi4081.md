对于每一条边，如果它两端点都不为 $1$，则选择 $1$ 和这个两端点，这样子就生成了一个以 $1$ 为根的菊花，代价 $9m$。

每次选择 $1$ 节点的三个儿子和 $1$，然后会生成一个只包含这三个儿子的完全图，然后再选这三个儿子就能消完，这里的代价是 $25 \lfloor \frac n 3 \rfloor$。

最后 $1$ 节点最多剩下两个儿子，分讨一下，没有儿子了不用管，有一个儿子变成消线段，有两个儿子选择这两个儿子和 $1$，就能生成只含这两个儿子的线段，仍然是消线段问题。

结合样例 2，选上这两个线段端点和 $4$ 个其他点，然后再选择这 $4$ 个点消掉这 $4$ 点之间的线段，最后选两个线段端点和这 $4$ 个点的每一个点各做一次操作即可。最坏情况是 $1$ 节点接着 $2$ 个儿子，代价为 $3^2+6^2+4^2+4\times 3^2 = 97$。

最坏代价是 $9m+25 \lfloor \frac n 3 \rfloor+97$。

```c++
#include<bits/stdc++.h>
using namespace std;
const int V = 3e6+100+5, N = 1e5+5;
int n, m, cnt, vis[N];
vector<int> rs[V];
void add(int a = 0, int b = 0, int c = 0, int d = 0, int e = 0, int f = 0){
	++cnt;
	if(a) rs[cnt].push_back(a);
	if(b) rs[cnt].push_back(b);
	if(c) rs[cnt].push_back(c);
	if(d) rs[cnt].push_back(d);
	if(e) rs[cnt].push_back(e);
	if(f) rs[cnt].push_back(f);	
}
vector<int> l, tmp;
void del1(int a, int b){
	for(int i = 1; i <= n; i++) if(i != a && i != b) tmp.push_back(i);
	add(a, b, tmp[0], tmp[1], tmp[2], tmp[3]);
	add(tmp[0], tmp[1], tmp[2], tmp[3]);
	for(int i = 0; i < 4; i++) add(a, b, tmp[i]);
}
int main(){
	cin >> n >> m;
	for(int i = 1; i <= m; i++){
		int u, v; cin >> u >> v;
		if(u == 1 || v == 1){
			if(u != 1) vis[u] ^= 1;
			else vis[v] ^= 1;
		}
		else{
			vis[u] ^= 1, vis[v] ^= 1;
			add(1, u, v);
		}
	}
	for(int i = 2; i <= n; i++) if(vis[i]) l.push_back(i);
	while(l.size() >= 3){
		int a = l.back(); l.pop_back();
		int b = l.back(); l.pop_back();
		int c = l.back(); l.pop_back();
		add(1, a, b, c);
		add(a, b, c);
	}
	if(l.size() == 2){
		add(1, l[0], l[1]);
		del1(l[0], l[1]);
	} else if(l.size()) del1(1, l[0]);
	cout << cnt << '\n';
	for(int i = 1; i <= cnt; i++){
		cout << rs[i].size() << " ";
		for(auto x:rs[i]) cout << x << " ";
	}
	return 0;
}
```
