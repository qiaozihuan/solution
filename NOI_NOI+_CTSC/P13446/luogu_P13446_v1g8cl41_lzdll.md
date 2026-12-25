模拟赛出了这道题，成功场切。

我们把每个球员看成一个点，然后建一个图。要求一条边的两端点不能有相同的颜色，求所需颜色数的最小值。

众所周知有一个定理叫做四色定理。也就是说，对于一个**平面图**染色，相邻两点不能染相同的颜色，所需颜色个数**上界**为 $4$。

然后我们发现，这里所建的图也是一个平面图。也就是说，两条边不会相交。

>考虑反证。如果两条边相交，则这四个端点一定在相邻的两行中，其中一条边应该连更近的点，所以不会有相交的边。

因此我们得到答案一定小于等于 $4$，接下来我们需要分别判断是否能用 $1$、$2$、$3$ 种颜色完成染色。

---

首先，一种颜色是好判断的，此时所有点都是孤点。

然后两种颜色也好判断，只需进行二分图的判定。

然后我们考虑如何判断是否能用三种颜色进行染色，此时我们发现这个图还有另外一个很强的性质，那就是所有出现的环一定都是三元环。也就是图由一堆三角形构成。

> 考虑环上的两条边 $A\to B$ 和 $A\to C$。若 $B$ 和 $C$ 所在行相邻，则 $B$ 要向 $C$ 所在行的某个点连边，这条边一定是 $B\to C$。若 $B$ 和 $C$ 所在行不相邻，那么如果中间有边 $A\to D$，就一定会有 $B\to D$ 和 $C\to D$。

我们这个时候先假设它可以用三色染，然后找矛盾就好了。

注意到如果一个点存在相邻的两个点都确定为不同颜色了，那么这个点颜色也就确定了。所以我们先钦定一些点的颜色，然后不断地把颜色能够确定的点染上色即可。

具体地，如果存在一个点，它邻接点有两种颜色，那么它就可以被染成第三种颜色。

如果不存在这样的点，那我们自由度比较高，我们可以选择一个邻接点有一种颜色的点，钦定它是另一种颜色。注意这里不能随便找一个点，因为可能最优方案中，这个随便找的点只能染成一种另外的颜色。

如果出现矛盾，说明不能三色染，那么只能用四色了。

时间复杂度 $\mathcal O(n^2)$。

## 代码

这是赛时代码，可能比较长，但是我认为逻辑比较清晰。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1005,inf=0x3f3f3f3f;
int n,cnt;
struct node {
	int x,y;
} a[N];
vector<int>G[N];
set<pair<int,int> > vec[35];
int col[N];
bool ok2;
void check2(int u) {
	for(auto v:G[u]) {
		if(col[v]==-1) {
			col[v]=col[u]^1;
			check2(v);
		} else if(col[u]==col[v]) ok2=0;
	}
}
int solve() {
	cin>>n;
	for(int i=1; i<=30; ++i) vec[i].clear();
	for(int i=1; i<=n; ++i) G[i].clear();

	for(int i=1; i<=n; ++i) {
		cin>>a[i].x>>a[i].y;
		vec[a[i].y].insert({a[i].x,i});
	}
	for(int i=1; i<=n; ++i) {
		for(int y=a[i].y-1; y<=a[i].y+1; ++y) {
			auto it=vec[y].upper_bound({a[i].x,inf});
			if(it!=vec[y].end()) {
				int id=it->second;
				G[i].push_back(id);
				G[id].push_back(i);
			}
		}
	}
	//1 color -> single points
	bool ok1=1;
	for(int i=1; i<=n; ++i) if(!G[i].empty()) ok1=0;
	if(ok1) return 1;
	//2 color -> efGraph
	memset(col,-1,sizeof col),ok2=1;
	for(int i=1; i<=n; ++i) {
		if(col[i]==-1) {
			col[i]=0;
			check2(i);
			if(!ok2) break;
		}
	}
	if(ok2) return 2;
	//3 color -> bfCheck
	memset(col,-1,sizeof col);
	int nw=0;
	bool ok3=1;
	while(1) {
		int mx=0;
		for(int u=1; u<=n; ++u) {
			if(col[u]!=-1) continue;
			bool vis[3]= {0};
			for(auto v:G[u]) {
				if(col[v]!=-1) vis[col[v]]=1;
			}
			int cnt=0;
			for(int i=0; i<3; ++i) cnt+=vis[i];
			mx=max(mx,cnt);
		}
		if(mx==3) {
			ok3=0;
			break;
		}
		for(int u=1; u<=n; ++u) {
			if(col[u]!=-1) continue;
			bool vis[3]= {0};
			for(auto v:G[u]) {
				if(col[v]!=-1) vis[col[v]]=1;
			}
			int cnt=0;
			for(int i=0; i<3; ++i) cnt+=vis[i];
			if(cnt==mx) {
				++nw;
				for(int i=0; i<3; ++i) if(!vis[i]) col[u]=i;
				break;
			}
		}
		if(nw==n) break;
	}
	if(ok3) return 3;
	return 4;
}
signed main() {
	// freopen("jersey.in","r",stdin);
	// freopen("jersey.out","w",stdout);
	std::ios::sync_with_stdio(0),cin.tie(0);
	int T=1;
	cin>>T;
	for(int id=1; id<=T; ++id) {
		cout<<"Case #"<<id<<": "<<solve()<<"\n";
	}
	return 0;
}
```
