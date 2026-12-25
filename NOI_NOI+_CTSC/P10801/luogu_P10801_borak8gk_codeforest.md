### 子任务 1~5
吾辈可观之，唯当一舟与他舟相触之时，下一次碰撞之时刻方有变动。

吾辈先算出所有可能发生的 $O(N^2)$ 次碰撞，再依时间先后排序，逐一审视，以验证每次碰撞是否真正发生。

然而，此处有一难点，即可能有超过两舟同时碰撞。为解此难，吾辈可为每舟记录“殒命”之时，若某舟之“殒命”时已过，则该碰撞便不会发生。

此过程因排序之需，耗时 $O(N^2\log N)$。
### 子任务 6
题解所遵方向依【上北下南左西右东】之常规。

初观之，须知唯同东南对角线上而航向各异之舟乃相触也。又，南行之舟必居东行之舟之右。且此二舟间之对角线上不可有他舟，否则必先与一舟相触。

吾辈可喻由南至东对角线上之舟为括弧序列，东行者为左括弧，南行者为右括弧。于是，配对之括弧即示相触之舟。（相邻之配对括弧可划去之，续寻他之配对括弧）

今欲对角线上排序舟只，则需费 $O(N\log N)$ 之时也。
### 子任务 1~7
仿照子任务 6 解法，一舟或与他向之三舟相触，故一舟必入三不同之“双向线”中。于“双向线”中，舟只将以链表存之。唯相邻之左右括弧方能相撞，吾辈将此等碰撞依其发生时序置于优先队列中。

今需处理一事件，首当查其二舟是否已沉。若均未沉，则在对应“双向线”链表中撤去二舟，此举或生新相邻之配对括弧，故必要时当构新碰撞。于同时刻之诸事件中，宜先逐一验其是否真发，继而撤去此刻所沉之舟。

一舟于优先队列中仅存三可能之碰撞，各对应一他向。碰撞至多 $O(N)$，而优先队列每操作需 $O(\log N)$。终解之时间复杂度为 $O(N\log N)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,x,y;char tp;bool vis[200002];
vector<pair<int,int>>g[200002];
struct node{int t,x,y;bool operator<(node o)const{return o.t<t;}};priority_queue<node>q;
struct Graph{
	int n;vector<int>l,r;
	struct node{int id,x,y;bool tp;};vector<node>v;
	void init(int id){
		sort(v.begin(),v.end(),[](node a,node b){return a.x==b.x?a.y<b.y:a.x<b.x;});
		n=v.size(),v.insert(v.begin(),{0,0,0,1}),v.push_back({0,0,0,0}),
		l.resize(v.size()),r.resize(v.size());
		for(int i=1;i<=n;i++)g[v[i].id].push_back({id,i});
		for(int i=1;i<=n;i++)l[i]=v[i].x==v[i-1].x?i-1:0,r[i]=v[i].x==v[i+1].x?i+1:n+1;
		for(int i=1;i<=n;i++)if(!v[l[i]].tp&&v[i].tp)
			q.push({v[i].y-v[l[i]].y,v[l[i]].id,v[i].id});
	}
	void del(int i){
		if(!v[l[i]].tp&&v[r[i]].tp)q.push({v[r[i]].y-v[l[i]].y,v[l[i]].id,v[r[i]].id});
		r[l[i]]=r[i],l[r[i]]=l[i];
	}
}t[6];
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>x>>y>>tp;
		if(tp=='E')
			t[0].v.push_back({i,x+y,y,1}),
			t[2].v.push_back({i,x-y,y,0}),
			t[4].v.push_back({i,y,x/2,0});
		if(tp=='W')
			t[1].v.push_back({i,x-y,y,1}),
			t[3].v.push_back({i,x+y,y,0}),
			t[4].v.push_back({i,y,x/2,1});
		if(tp=='S')
			t[0].v.push_back({i,x+y,y,0}),
			t[1].v.push_back({i,x-y,y,0}),
			t[5].v.push_back({i,x,y/2,0});
		if(tp=='N')
			t[2].v.push_back({i,x-y,y,1}),
			t[3].v.push_back({i,x+y,y,1}),
			t[5].v.push_back({i,x,y/2,1});
	}
	for(int i=0;i<6;i++)t[i].init(i);
	while(!q.empty()){
		vector<int>v;
		for(int t=q.top().t;!q.empty()&&q.top().t==t;q.pop())
			if(!vis[x=q.top().x]&&!vis[y=q.top().y])v.push_back(x),v.push_back(y);
		for(int i:v)if(!vis[i]){
			vis[i]=1;
			for(auto j:g[i])t[j.first].del(j.second);
		}
	}
	for(int i=1;i<=n;i++)if(!vis[i])cout<<i<<'\n';
}
```
