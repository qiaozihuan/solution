# Solution

考虑所有路径对 $(S,T)$ ，满足起点和终点相同。那么他们就会形成一个异或方程组对边权进行限制。路径的个数是有限的，方程的个数也是有限的。

考虑优化方程的个数。容易发现，对于一组相交路径，我们只用在它第一个交点处的情况即可，剩下的部分可以换个起点继续考虑。

因此我们的思路很简单：选定一个起点，DFS。如果到了一个访问过的点（这一轮中，每次更改起点都要清空标记）就将一组路径组放进线性基里，最后求 $2^{m-\dim B}$ 即可。

每一轮一条边最多对应一个“方程”，所以一共有 $O(nm)$ 个方程，在线性基里面插入一个元素复杂度为 $O(\dfrac{m^2}{w})$，总复杂度为 $O(\dfrac{nm^3}{w})$，足以通过本题。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=400+10,MOD=1e9+7;
int n,m,vis[MAXN];
vector<pair<int,int>> G[MAXN];
bitset<MAXN> bt[MAXN],bs[MAXN];
void insert(bitset<MAXN> bt) {
	ffor(i,1,m) if(bt[i]) {
		if(bs[i][i]) bt^=bs[i];
		else return bs[i]=bt,void();
	}
	return ;
}
void dfs(int u,bitset<MAXN> b) {
	if(vis[u]) return insert(bt[u]^b),void();
	vis[u]=1,bt[u]=b;
	for(auto pr:G[u]) {
		int v=pr.first,id=pr.second;
		bitset<MAXN> nw=b;
		nw[id]=1;
		dfs(v,nw);	
	}
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,m) {int u,v;cin>>u>>v,G[u].push_back({v,i});}
	ffor(i,1,n) {
		memset(vis,0,sizeof(vis));
		ffor(j,1,n) bt[j]=0;
		bitset<MAXN> tmp=0;
		dfs(i,tmp);	
	}
	int cnt=m;
	ffor(i,1,m) if(bs[i][i]) cnt--;
	int ans=1;
	ffor(i,1,cnt) ans=ans*2%MOD;
	cout<<ans;
	return 0;
}
```
