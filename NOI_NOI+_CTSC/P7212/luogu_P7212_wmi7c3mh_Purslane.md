#  Solution

NOIP 模拟赛第二题。当时以为是绿题自己都做不出来很沮丧，后来乱搞竟然是正解。（然后 T1 喜提 35 分。）

首先，这是计数题而不是最优化题，选择三元组的顺序与答案无关。

然后发掘题目性质。观察到，如果 $y$ 和 $z$ 是互相关注的，所有和 $y$ 有边与所有和 $z$ 有边的点都相当于和 $y$ 与 $z$ 都有边，因此可以把 $yz$ 当做一个联通块里面的点。而且如果 $x$ 和 $y$ 互相关注，$y$ 和 $z$ 互相关注，那么效果上等价于 $x$ 和 $z$ 互相关注。

那么你只需要维护所有的互相关注的点的集合。先考虑答案怎么计算。联通块内的点肯定两两互相关注，其他如果点 $u$ 向联通块 $S$ 有至少一条连边，那么对答案产生 $size_S$ 的贡献。（多条只能算一条。）以下小写字母表示节点,大写字母表示联通块。于是你注意到，产生贡献的边实际上是点指向联通块的，这意味着你合并两个联通块，它们中的点指向外部联通块的边不必更改。

然后考虑如果联通块 $S$ 已经存在指向 $T$ 的边，那么再有 $T$ 指向 $S$ 的边，那么可以将 $S$ 和 $T$ 合并。你需要更改的是所有 $S$ 中的点向 $T$ 的连边的贡献（将其删除），再加上 $S$ 中的点和 $T$ 中的点两两间的贡献。你还需要加上的是只连向 $S$ 的点对 $T$ 的贡献，以及只连向 $T$ 的点对 $S$ 的贡献。

然后你发现你需要维护点指向联通块的边，前者的反图；联通块指向联通块的边（不仅要记录是否存在还要记录数量），前者的反图；每个联通块的节点集合。这个使用启发式合并可以在 $O(\log^2 n)$ 的复杂度内快速解决。

细节巨多，但是需要自行思考。如果细节挂了可以在博客底下评论。

代码：
```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10;
int n,m,fa[MAXN],sze[MAXN],ans; vector<int> idx[MAXN];
set<int> tv[MAXN],iv[MAXN];
map<int,int> tb[MAXN],ib[MAXN];
//Two kinds of Edges:original vertex -> blocks & blocks -> blocks
//Every time we add an edge,if the anti-order edge exists,we can merge the two blocks
//First we should consider changing the answer between the two blocks
//We are supposed to minus the answer from A to B and add szeA*szeB*2
//Then consider merging the blocks.Using qifashihebing,we add the smaller one into the bigger one
//Consider the outer edge. vertex->blocks don't change at all,but we should change the number of edge blocks->blocks
//Consider the iner edge. We should know how many appear in both blocks(0) and how many appear in exactly A or B,which will add the size of the other block
//Thus we should record v->b and b<-v (1) but it's easy to change,and don't have anything to do with the number of edges.

//Then consider the edge between blocks. Since we should minus the the current answer,the number of edges is important.
//Consider the outer edge,simply add them together. Consider the inner edge. Since a vertex may link to both blocks,but now it's useless.After add two blocks together we should minus the situation (0) above.
//use long long and set(first) and map(second,to distinguish the difference)
//Also,we should iterate other blocks so that we can deal with new mergings.
int find(int k) {return (fa[k]==k)?k:(fa[k]=find(fa[k]));}
int merge(int u,int v) {
	int U=find(u),V=find(v); if(U==V) return U;
	int uv=0,vu=0;
	if(tb[V].count(U)) ans-=sze[U]*tb[V][U],vu=tb[V][U],tb[V].erase(U),ib[U].erase(V);
	if(tb[U].count(V)) ans-=sze[V]*tb[U][V],uv=tb[U][V],tb[U].erase(V),ib[V].erase(U);
	ans+=2*sze[U]*sze[V]; //cout<<"DEBUG:"<<ans<<'\n';
	if(sze[U]<sze[V]) swap(U,V),swap(uv,vu);
	int cnt1=0,cnt2=0,cnt3=0; //cnt1:only U cnt2:both U&V cnt3:only V
	for(auto id:iv[V]) {
		if(tv[id].find(U)!=tv[id].end()) cnt2++; else cnt3++;
	}
	cnt1=iv[U].size()-cnt2-vu,cnt3-=uv;
	ans+=cnt1*sze[V]+cnt3*sze[U]; //cout<<"DEBUG"<<U<<' '<<V<<' '<<uv<<' '<<vu<<' '<<cnt1<<' '<<cnt2<<' '<<cnt3<<'\n';
	for(auto id:iv[V]) {
		if(tv[id].find(U)==tv[id].end()) {tv[id].erase(V);if(find(id)!=U) tv[id].insert(U),iv[U].insert(id);}
		else tb[find(id)][U]--,ib[U][find(id)]--,tv[id].erase(V);
	}
	for(auto v:idx[V]) if(tv[v].count(U)) tv[v].erase(U),iv[U].erase(v);
	for(auto v:idx[V]) idx[U].push_back(v); idx[V].clear();
	vector<int> nxt;
	iv[V].clear();
	for(auto pr:tb[V]) {
		int to=pr.first,cnt=pr.second;
		tb[U][to]+=cnt,ib[to][U]+=cnt,ib[to].erase(V);
		if(tb[to].count(U)) nxt.push_back(to);
	}
	for(auto pr:ib[V]) {
		int frm=pr.first,cnt=pr.second;
		tb[frm][U]+=cnt,ib[U][frm]+=cnt,tb[frm].erase(V);
		if(tb[U].count(frm)) nxt.push_back(frm);
	}
	tb[V].clear(),ib[V].clear(),iv[V].clear();
	fa[V]=U,sze[U]+=sze[V];
	for(auto id:nxt) U=merge(U,id);
	return U;
}
signed main() {
//	freopen("friends.in","r",stdin);
//	freopen("friends.out","w",stdout);
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m; ffor(i,1,n) fa[i]=i,sze[i]=1,idx[i].push_back(i);
	ffor(i,1,m) {
		int u,v; cin>>u>>v;
		if(find(u)==find(v)) {cout<<ans<<'\n';continue;}
		if(tb[find(v)].count(find(u))) merge(u,v);
		else if(tv[u].find(find(v))==tv[u].end()) tv[u].insert(find(v)),iv[find(v)].insert(u),tb[find(u)][find(v)]++,ib[find(v)][find(u)]++,ans+=sze[find(v)];
		cout<<ans<<'\n';
	}
	return 0;
}
```
