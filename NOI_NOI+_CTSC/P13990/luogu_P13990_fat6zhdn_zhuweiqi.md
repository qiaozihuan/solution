## 思路部分：

本题解中下标均从 $0$ 开始。

原问题可以转换为：给定内向基环树森林，某些节点上有物品，每一轮所有物品会同时朝着出边移动一次，移动后若一个节点出现两个及以上的物品，立刻销毁。

显然我们可以把所有物品分成：没进环（即在树上），和已经进环了进行处理。

对于一棵树的每个节点而言，我们先递归遍历其各个子树，统计出每个子树有物品的节点的各个深度，假如说一个深度在至少两棵子树中出现，那么这个深度的所有物品就需要被销毁，记录深度的同时还需要记录其对应的原来的位置，这部分可以使用启发式合并 map 实现，由于只需要用到 find 函数，可以将 map 换成 unordered_map。

现在对于每个环上的点，我们已经求出以其为根的树上有哪些深度的节点是会入环的，而入环的时间就是其深度，入环的位置就是这个节点。我们要求出物品在环上被销毁的情况。首先对于环上每个点，显然最多只有一个物品，由于环是动态会转的，我们可以对坐标操作，找出这个点在初始环上的位置。把所有需要进入环的点的深度（即时间）从小到大排序（这里笔者实现用的是优先队列），进环时判断入环的位置是否有物品即可，有就销毁，入环时间相同时，由于入环位置不同，所以先后顺序并无影响。

然后我们会发现一个问题：假如一棵树里的物品和环上的物品同时撞在一起了，我们只会销毁树里的物品，并没有销毁环上的那个物品，因此我们对于在根节点被销毁的深度需要记录下来，我们可以“假装”这个时间要在环内加入一个物品，然后实则不加入，仅需要判断有没有销毁操作即可。

时空复杂度：$O(n\log n)$。其中 $n$ 为格子总数。

## 实现细节：

1. 把每个点 $(i,j)$ 压成 $i\times m+j$。需要稍微注意一下编号为 $0$ 的点。

2. 必须先遍历完子树，再进行启发式合并，不然会导致全局数据混在一起。合并完需要清空临时的 vector。

3. 环上找原来的位置是对入环的位置进行运算，而不是对入环的位置的编号进行运算。

4. 找出环上的点后需要 reverse 整个数组。

## 参考代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef pair<int,pair<pair<int,int>,int>> pip;
const int N=1e6+5;
int n,m,q,nn,tp=0;
string a;
int e[N],s[N],obj[N],ins[N],ans[N],cir[N],dep[N];
bool vis[N],hav[N];
vector<int> v[N],tmp;
unordered_map<int,int> d[N],inc;
priority_queue<pip,vector<pip>,greater<pip>> pq;
void merge(int x,int y){
	if(d[x].size()<d[y].size()) swap(d[x],d[y]);
	for(auto it:d[y]){
		if(d[x].find(it.first)!=d[x].end()){
			tmp.push_back(it.first);
			ans[it.second]=x;
		}
		else d[x].insert(it);
	}
	return;
}
void dg(int x){
	if(hav[x]) d[x].insert({dep[x],x});
	for(auto y:v[x]){
		if(dep[y]==0) continue;
		dep[y]=dep[x]+1;
		dg(y);
	}
	for(auto y:v[x]) if(dep[y]) merge(x,y);
	for(auto it:tmp){
		auto j=d[x].find(it);
		if(j!=d[x].end()){
			ans[j->second]=x;
			d[x].erase(j);
		}
	}
	tmp.clear();
	return;
}
void solve(){
	for(int i=0;i<nn;i++){
		int x=cir[i];
		if(hav[x]) d[x].insert({dep[x],x});
		for(auto y:v[x]){
			if(dep[y]==0) continue;
			dep[y]=dep[x]+1;
			dg(y);
		}
		for(auto y:v[x]) if(dep[y]) merge(x,y);
		for(auto it:tmp){
			auto j=d[x].find(it);
			if(j!=d[x].end()){
				ans[j->second]=x;
				pq.push({it,{{i,j->second},0}});
				d[x].erase(j);
			}
		}
		tmp.clear();
		for(auto it:d[cir[i]]) pq.push({it.first,{{i,it.second},1}});
	}
	while(!pq.empty()){
		int nt=pq.top().first;
		int ent=pq.top().second.first.first;
		int pt=pq.top().second.first.second;
		int op=pq.top().second.second;
		pq.pop();
		int yd=(ent+nn-nt%nn)%nn;
		auto it=inc.find(yd);
		if(it!=inc.end()){
			ans[pt]=ans[it->second]=cir[ent];
			inc.erase(it);
		}
		else if(op) inc.insert({yd,pt});
	}
	inc.clear();
	return;
}
void tarjan(int x){
	vis[x]=1;s[++tp]=x;ins[x]=1;
	int y=e[x];
	if(vis[y]){
		if(ins[y]){
			nn=0;
			while(s[tp]!=y){
				dep[s[tp]]=0;
				cir[nn++]=s[tp];
				ins[s[tp]]=0;
				tp--;
			}
			dep[s[tp]]=0;cir[nn++]=s[tp];ins[s[tp]]=0;tp--;
			reverse(cir,cir+nn);solve();
		}
	}
	else tarjan(y);
	if(tp>0 && s[tp]==x) ins[x]=0,tp--;
	return;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	memset(dep,-1,sizeof(dep));
	memset(ans,-1,sizeof(ans));
	cin>>n>>m>>q;
	for(int i=0;i<n;i++){
		cin>>a;
		for(int j=0;j<m;j++){
			if(a[j]=='^') v[(i-1)*m+j].push_back(i*m+j),e[i*m+j]=(i-1)*m+j;
			if(a[j]=='v') v[(i+1)*m+j].push_back(i*m+j),e[i*m+j]=(i+1)*m+j;
			if(a[j]=='<') v[i*m+j-1].push_back(i*m+j),e[i*m+j]=i*m+j-1;
			if(a[j]=='>') v[i*m+j+1].push_back(i*m+j),e[i*m+j]=i*m+j+1;
		}
	}
	for(int i=1;i<=q;i++){
		int x,y;
		cin>>x>>y;
		obj[i]=x*m+y;
		hav[obj[i]]=1;
	}
	for(int i=n*m-1;i>=0;i--) if(!vis[i]) tarjan(i);
	for(int i=1;i<=q;i++){
		if(ans[obj[i]]==-1) cout<<"cycle\n";
		else cout<<ans[obj[i]]/m<<" "<<ans[obj[i]]%m<<"\n";
	}
    return 0;
}
```
