考虑根号分治，设禁止的点数量为 $x$，那么考虑如下策略。

当 $x \ge \sqrt{n}$ 时，考虑这样的 $x$ 出现的次数不会超过 $\sqrt{n}$，考虑暴力拓扑排序跑最长路即可。这部分的时间复杂度为 $O(n\sqrt{n})$

当 $x \le \sqrt{n}$ 时，考虑对每个点维护一个长度为 $\sqrt{n}$ 的序列 $B$，它维护以下信息，距离点 $u$ 前 $\sqrt{n}$ 大的点，和这个距离构成的有序集合，每次询问时只需要查询起点 $T$ 的 $B$ 集合，因为 $x\le{\sqrt{n}}$，那么这个 $B$ 集合必然不可能每个点都被禁了，只需要找到第一个没有被禁的点直接返回即可。

考虑如何维护这个 $B$，遍历 $u$ 的所有出边所连的点 $v$，因为一个点到 $u$ 的距离加 $1$ 就是到 $v$ 的距离，也就是需要把 $u$ 的 $B$ 序列每个值 $+1$ 后和 $v$ 的原 $B$ 序列的每个值，这一共 $2\sqrt{n}$ 个值取前 $\sqrt{n}$ 大的值作为 $v$ 的新 $B$ 序列，注意去重，比如说在 $(3,10)$ 和 $(3,8)$ 之间，应该选择前者而不是选择后者，如何避免呢，维护一个 $tag$ 数组表示每个点上次被 $merge$ 更新的时间，在维护一个 $tim$ 变量维护当前 $merge$ 的次数，考虑归并更新时找到一个点，若它的 $tag$ 不为 $tim$，说明它在这次 $merge$ 中没有被更新过，由于我们维护的是有序集合，那么后来的一定没有它优，放心大胆把这个值插入 $v$ 的 $B$ 序列即可，同时更新 $tag[v]=tim$，基本就做完了。

还有每次清空一个点的禁用标记时尽量用一个向量存下，不要每次都 $1$ 到 $n$ 遍历。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define _for(i,a,b) for(int i = (a) ; i <= (b) ; i ++)
#define for_(i,a,b) for(int i = (a) ; i >= (b) ; i --)
#define ls k << 1
#define rs k << 1 | 1
#define inf 0x3f3f3f3f
int n,m,q;
const int maxn = 1e6 + 10;
vector<int>v[maxn]; 
int dis[maxn],dis2[maxn];
int rd[maxn],rd2[maxn];
int tag[maxn];
int vis[maxn];
int SQRT,tim;
struct node{
	int id,val;
};
vector<node>tmp[maxn];
void Merge(int a,int b){
	//b->a
	int x = 0,y = 0,z = 0;
	//x是a的指针，y是b的指针，z是a更新的指针 
	vector<node>p;
	++ tim;
	while(z <= SQRT && !(x >= tmp[a].size() && y >= tmp[b].size())){
		node cur;
		if(x >= tmp[a].size()) {
			cur = tmp[b][y];
			++ y;
		}
		else if(y >= tmp[b].size()){
			cur = tmp[a][x];
			++ x;
		}
		else if(tmp[a][x].val > tmp[b][y].val + 1) cur = tmp[a][x ++];
		else{
			int id = tmp[b][y].id;
			int val = tmp[b][y].val + 1;
			cur = {id,val};
			++ y;
		}
		if(tag[cur.id] != tim){
			tag[cur.id] = tim;
			p.push_back(cur);
			++ z;
		}
	}
	tmp[a] = p;
}
void init(){
	_for(i , 1 , n) tmp[i].push_back({i,0});
	queue<int>q;
	_for(i , 1 , n){
		rd2[i] = rd[i];
		if(!rd2[i]) q.push(i);
	}
	while(!q.empty()){
		int u = q.front();
		q.pop();
		for(auto itr:v[u]){
			dis[itr] = max(dis[u] + 1,dis[itr]);
			Merge(itr,u);
			rd2[itr] --;
			if(!rd2[itr]) q.push(itr);
		}
	}
}

int solve1(int s){
	queue<int>q;
	_for(i , 1 , n) {
		rd2[i] = rd[i];
		dis2[i] = -inf;
		if(!rd2[i]) q.push(i);
		if(!vis[i]) dis2[i] = 0;
		
	}
	while(!q.empty()){
		int u = q.front();
		q.pop();
		for(auto itr:v[u]) {
			dis2[itr] = max(dis2[u] + 1,dis2[itr]);
			rd2[itr] --;
			if(!rd2[itr]) q.push(itr);
		}
	}
	return max(-1,dis2[s]);
} 
int solve2(int s){
	for(auto itr:tmp[s]){
		if(!vis[itr.id]) return itr.val;
	}
	return -1;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >> n >> m >> q;
	_for(i , 1 , m){
		int x,y;
		cin >> x >> y;
		v[x].push_back(y);
		rd[y] ++;
	}
	SQRT = sqrt(n);
	init();
	while(q --){
		int s;
		cin >> s;
		int x;
		cin >> x;
		vector<int>c;
		_for(i , 1 , x) {
			int y;
			cin >> y;
			vis[y] = 1;
			c.push_back(y);
		}
		if(x >= SQRT) cout << solve1(s) << '\n';
		else cout << solve2(s) << '\n';
		for(auto itr:c) vis[itr] = 0;
	}
	return 0;
}
```
