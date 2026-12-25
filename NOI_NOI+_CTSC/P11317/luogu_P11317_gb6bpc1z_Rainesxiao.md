## 思路
我们先想固定根节点的情况：每次贪心的选取最长的链。然后将其去掉，选 $k$ 次。

这个操作其实就是长链剖分后选前 $k$ 长的链，直接排序即可。

接着我们再来考虑换根。假设现在从根节点 $u$ 换根到儿子 $v$，边权为 $w$，实际上长度变化的长链只有两条：
- 经过 $v$ 的长链长度减 $w$；
- 不经过 $v$ 的最长链长度加 $w$。

原因也很简单：对于原本既不是 $u$ 的重儿子，也不是 $v$ 的重儿子的节点，换根后它们仍然不会成为重儿子，因此对应的其他长链长度均不会发生变化。

现在相当于我们需要插入、删除、查询前 $k$ 大的和，用对顶堆即可，复杂度 $O(n\log n)$。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
#define int long long
#define pii pair<int,int>
struct heap{//可删堆
	priority_queue<int> add,del;
	int size(){return add.size()-del.size();}
	void push(int x){add.push(x);}
	void erase(int x){del.push(x);}
	int top(){while(!del.empty()&&del.top()==add.top()) del.pop(),add.pop();return add.empty()?0:add.top();}
	void pop(){while(!del.empty()&&del.top()==add.top()) del.pop(),add.pop();add.pop();}
};
struct subaru{//对顶堆
	int siz,sum;
	heap h1,h2;
	void add(int x){
		if(h1.size()<siz) h1.push(-x),sum+=x;
		else if(x>-h1.top()){int res=h1.top();h1.pop();h2.push(-res),h1.push(-x),sum+=x+res;}
		else h2.push(x);
	}
	void del(int x){
		if(x>=-h1.top()){
			h1.erase(-x),sum-=x;
			if(h1.size()<siz){int res=h2.top();h1.push(-res),h2.pop(),sum+=res;}
		}else h2.erase(x);
	}
}s;
int dis[N],mx[N][2],son[N],fa[N],top[N],up[N],ans[N],n;
//dis:深度 mx:最长次长链 son:重儿子 top:长链顶点 up:除自己的最长链（换根后父亲的最长链） 
vector<pii> e[N];
//长链剖分
void dfs1(int u){
	for(auto [v,w]:e[u]){
		if(v==fa[u]) continue;
		dis[v]=dis[u]+w,fa[v]=u;
		dfs1(v);
		if(mx[v][0]+w>mx[u][0]) mx[u][1]=mx[u][0],mx[u][0]=mx[v][0]+w,son[u]=v;
		else mx[u][1]=max(mx[u][1],mx[v][0]+w);
	}
}
void dfs2(int u,int t){
	top[u]=t;
	if(son[u]) dfs2(son[u],t);
	for(auto [v,w]:e[u]) if(v!=fa[u]&&v!=son[u]) dfs2(v,v);
}
//换根dp
void dfs3(int u){
	ans[u]=s.sum;
	for(auto [v,w]:e[u]){
		if(v==fa[u]) continue;
		up[v]=max(up[u],mx[v][0]+w==mx[u][0]?mx[u][1]:mx[u][0])+w;
		s.del(up[v]-w),s.add(up[v]),s.del(mx[v][0]+w),s.add(mx[v][0]);
		dfs3(v);
		s.del(up[v]),s.add(up[v]-w),s.del(mx[v][0]),s.add(mx[v][0]+w);
	}
}
signed main(){
	cin>>n>>s.siz;
	for(int i=1;i<n;i++){
		int x,y,z;cin>>x>>y>>z;
		e[x].push_back({y,z}),e[y].push_back({x,z});
	}
	dfs1(1),dfs2(1,1);
	for(int i=1;i<=n;i++) if(!son[i]) s.add(dis[i]-dis[fa[top[i]]]);
	dfs3(1);
	for(int i=1;i<=n;i++) cout<<ans[i]<<"\n";
	return 0;
}
```
