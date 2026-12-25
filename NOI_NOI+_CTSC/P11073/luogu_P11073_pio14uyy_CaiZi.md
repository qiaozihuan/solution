## Game King 题解
**[题目链接](https://www.luogu.com.cn/problem/P11073)（[加强版](https://www.luogu.com.cn/problem/CF1062F)）**
### 题目分析
很好玩的题！

首先，每个强连通分量内部的点都可以互相到达，所以只要一个强连通分量内有一个点满足条件，那么其他点都可以先到达这个点，进而也满足条件。于是我们先缩点，于是该图变成一张 DAG（有向无环图）。**接下来我们讲的图均指缩点后的 DAG。**

接下来，由于是一张 DAG，因此对于点 $x$，只能到达拓扑序比它大的点，同样只能被拓扑序比它小的点到达。因此我们现在有两个问题，分别是判断**某个点**能否到达**拓扑序**比它大的点，和**某个点**能否被**拓扑序**比它小的点到达。第一个问题可以直接拓扑排序；而第二个问题，我们先建出**反图**，就可以转换成第一个问题。任何时候拓扑排序中队列中的点都互相不可到达。所以将一个点弹出队列时，如果队列任**有**元素，该点就是不满足条件的。
> 证：因为如果拓扑排序中队列中的点 $a$ 可以到达点 $b$，那么点 $b$ 的入度就会加 $1$，此时需要先将 $a$ 弹出队列，才可以将点 $b$ 加入队列，与假设冲突，故命题成立。

然后，这题还没有做完，我们对于**某个点**，还需要记录两次拓扑排序时，在该点之后被弹出队列（即拓扑序更大）的点的个数，因为**某个点**有可能两次拓扑排序被弹出队列时，队列内均没有点，但是却不满足条件。最简单的情况是图不弱连通，但是图弱连通时应该也有这种情况。所以我们要判断这两个记录的值之和加 $1$ 是否为点的总个数。

最后，对于每个满足条件的点，加上该点所代表强连通分量的大小。
### 代码展示
时间复杂度 $O(n+m)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
int head[3000001],to[3000001],nxt[3000001],cnt,dfn[1000001],low[1000001],siz[1000001],be[1000001],tim,scc,in[1000001],a[1000001],n,m,x,y;
bool vis[1000001],b[1000001];
stack<int>t;
queue<int>q;
vector<int>g[1000001];
inline void tarjan(int i){
	vis[i]=true;
	tim++;
	dfn[i]=low[i]=tim;
	t.push(i);
	for(int j=head[i];j!=0;j=nxt[j]){
		if(vis[to[j]]){
			if(!be[to[j]]){
				low[i]=min(low[i],dfn[to[j]]);
			}
		}
		else{
			tarjan(to[j]);
			low[i]=min(low[i],low[to[j]]);
		}
	}
	if(low[i]==dfn[i]){
		scc++;
		int j;
		do{
			j=t.top();
			t.pop();
			be[j]=scc;
			siz[scc]++;
		}while(j!=i);
	}
	return;
}
signed main(){
	cin.tie(nullptr)->sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		cnt++;
		cin>>x>>to[cnt];
		nxt[cnt]=head[x];
		head[x]=cnt;
	}
	for(int i=1;i<=n;i++){
		if(!vis[i]){
			tarjan(i);
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=head[i];j!=0;j=nxt[j]){
			if(be[i]!=be[to[j]]){
				g[be[i]].push_back(be[to[j]]);
				in[be[to[j]]]++;
			}
		}
	}
	x=scc;
	for(int i=1;i<=scc;i++){
		b[i]=true;
		if(in[i]==0){
			q.push(i);
		}
	}
	while(!q.empty()){
		y=q.front();
		q.pop();
		x--;
		a[y]+=x;
		if(!q.empty()){
			b[y]=false;
		}
		for(int i:g[y]){
			in[i]--;
			if(in[i]==0){
				q.push(i);
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=head[i];j!=0;j=nxt[j]){
			if(be[i]!=be[to[j]]){
				g[be[to[j]]].push_back(be[i]);
				in[be[i]]++;
			}
		}
	}
	x=scc;
	for(int i=1;i<=scc;i++){
		if(in[i]==0){
			q.push(i);
		}
	}
	while(!q.empty()){
		y=q.front();
		q.pop();
		x--;
		a[y]+=x;
		if(!q.empty()){
			b[y]=false;
		}
		for(int i:g[y]){
			in[i]--;
			if(in[i]==0){
				q.push(i);
			}
		}
	}
	x=0;
	for(int i=1;i<=scc;i++){
		if(b[i]&&a[i]+1==scc){
			x+=siz[i];
		}
	}
	cout<<x;
	return 0;
}
```
**[提交记录](https://www.luogu.com.cn/record/178525251)**
