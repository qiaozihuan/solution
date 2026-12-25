# Solution

这是一个弦图。

你用最大势算法求出完美消除序列之后贪心即可。

完美消除序列使用堆去实现复杂度 $O(n^2 \log n)$，可以接受。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=200+10;
vector<int> G[MAXN];
int n,m,deg[MAXN],leb[MAXN],rev[MAXN],vis[MAXN];
struct INFO {int deg,id;};
bool operator <(INFO A,INFO B) {return A.deg<B.deg;}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,m) {int u,v;cin>>u>>v,G[u].push_back(v),G[v].push_back(u);}
	priority_queue<INFO> q;
	ffor(i,1,n) q.push({0,i});
	ffor(tc,1,n) {
		while(leb[q.top().id]) q.pop();
		int u=q.top().id;
		leb[u]=tc,rev[tc]=u;
		for(auto v:G[u]) if(!leb[v]) deg[v]++,q.push({deg[v],v});
	}
	int sum=0;
	roff(i,n,1) {
		int flg=0,u=rev[i];
		for(auto v:G[u]) flg|=vis[v];
		if(!flg) sum++,vis[u]=1;
	}
	cout<<sum;
	return 0;
}
```
