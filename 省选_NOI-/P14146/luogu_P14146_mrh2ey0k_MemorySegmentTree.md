# P14146 朝花 题解报告
## Step1 题意
给定一张 $n$ 个点 $m$ 条边简单无向图，定义一次操作为：
- 选出 $x\ge 3$ 个互不相同的节点；
- 把这些节点两两之间的边的状态取反（有边改为无边，无边改为有边）；
- 该操作的代价为 $x^2$。

- 让你在 $20n+10m+100$ 的代价内将此图消成空图。

## Step2 分析
我们可以发现 $20n+10m+100$ 是一个十分神奇的数，我们可以把上式拆成三部分：$20n$，$10m$ 和 $100$。考虑依次处理。

### 处理 $10m$ 部分
对于每三个点，我们可以发现有以下两种情况。
![](https://cdn.luogu.com.cn/upload/image_hosting/0i80qn73.png)
![](https://cdn.luogu.com.cn/upload/image_hosting/j7sjheg7.png)

我们发现，对于一个点，如果度数大于 $2$，那么必然可以抵消掉 $1$ 条边或 $3$ 条边。则只需要对 $(a,b,c)$ 进行一次操作，使用 $9$ 的代价，即可删去至少一条边。

不难发现，此类操作最多有 $m$ 次，则总共要花 $9m$ 的代价，此构造可行。

### 处理 $20n$ 部分
经过处理，发现对于这一步，我们只会剩下一些长度为 $2$ 的链，可以考虑两两组队消除。
![](https://cdn.luogu.com.cn/upload/image_hosting/zdfxsvg3.png)

优先考虑先将两条链合为一体，对 $(a,c,d)$ 操作，得到下图。
![](https://cdn.luogu.com.cn/upload/image_hosting/b5ttu063.png)

由于对 $(b,c,d)$ 操作可以得到完全图，优先对此进行操作。

![](https://cdn.luogu.com.cn/upload/image_hosting/hvqqnfa4.png)

对 $(a,b,c,d)$ 进行操作，成功将两条链消除。

我们可以求出每一次操作代价为 $3^2+3^2+4^2=34$，一共可以操作 $\frac{n}{4}$ 次，所以总代价为 $8.5n$，可行！

### 处理常数项
最后只剩下 $0$ 或 $1$ 个长度为 $2$ 的链。
解法在样例二中已经给出，这里不过多叙述。

## Step 3 代码细节
在第一部分使用 set 动态维护，在处理常数项时，注意判断剩下是否为奇数即可。
::::info[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m;
set<int> e[100005];
queue<int> q;
vector<vector<int>> ops;
vector<pair<int,int>> edg; 
signed main(){
    cin>>n>>m;
    for(int i=1;i<=m;i++){
    	int u,v;cin>>u>>v;
    	e[u].insert(v),e[v].insert(u);
	}
	for(int i=1;i<=n;i++)
		if(e[i].size()>=2) q.push(i);
	while(!q.empty()){
		int u=q.front();q.pop();
		if(e[u].size()<2) continue;
		int v=*e[u].begin(),w=*next(e[u].begin());
		vector<int> t={u,v,w};
		ops.push_back(t);
		if(e[u].count(v)) e[u].erase(v),e[v].erase(u);
    	else e[u].insert(v),e[v].insert(u);
    	if(e[u].count(w)) e[u].erase(w),e[w].erase(u);
    	else e[u].insert(w),e[w].insert(u);
    	if(e[v].count(w)) e[v].erase(w),e[w].erase(v);
    	else e[v].insert(w),e[w].insert(v);
    	if(e[u].size()>=2) q.push(u);
    	if(e[v].size()>=2) q.push(v);
    	if(e[w].size()>=2) q.push(w);
	}
	for(int i=1;i<=n;i++)
		if(e[i].size()){
			int u=*e[i].begin();
			edg.push_back({i,u});
			e[i].clear(),e[u].clear();
		}
	for(int i=0;i+1<edg.size();i+=2){
		int u1=edg[i].first,v1=edg[i].second,u2=edg[i+1].first,v2=edg[i+1].second;
		ops.push_back({u1,u2,v2});
		ops.push_back({v1,u2,v2});
		ops.push_back({u1,v1,u2,v2});
	}
	if(edg.size()%2){
		auto [u,v]=edg.back();
		int p=-1,q=-1,r=-1,s=-1;
		for(int i=1;i<=n;i++)
			if(i!=u&&i!=v){
				if(p==-1) p=i;
				else if(q==-1) q=i;
				else if(r==-1) r=i;
				else if(s==-1) s=i;
			}
		ops.push_back({u,v,p,q,r,s});
		ops.push_back({p,q,r,s});
    	ops.push_back({u,v,p});
    	ops.push_back({u,v,q});
    	ops.push_back({u,v,r});
    	ops.push_back({u,v,s});
	}
	cout<<ops.size()<<endl;
	for(int i=0;i<ops.size();i++){
		cout<<ops[i].size()<<' ';
		for(int j=0;j<ops[i].size();j++) cout<<ops[i][j]<<' ';
		puts("");
	}
    return 0;
}
::::
