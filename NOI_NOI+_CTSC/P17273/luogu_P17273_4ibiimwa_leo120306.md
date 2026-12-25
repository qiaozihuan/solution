场切了记录一下。

定义点 $x$ 是 peak，如果 $p_x \ge $ 它的所有接近点。

定义点 $x$ 是 valley，如果 $p_x \le $ 它的所有接近点。

显然 peak 和 valley 一定是交错分布的，$0$ 和 $N-1$ 都是 peak/valley，相邻 peak/valley 之间是一个单调段。于是预处理出每个点所在单调段端点处的 peak/valley。

然后发现，peak 一定会有一条出边指向自己，还有一条出边向左边的 valley 或者右边的 valley。Valley 同理。于是忽略自环，这些点就成为了基环树森林，且环大小为 $2$。进一步地，同一个基环树森林内部的点互相可达，可以考虑反复做 `MAXMAX...MAXMINMIN...MIN...` 最后都到达了环较高或较低的端点。于是可以预处理这些连通块，从左到右编号。

每个点相邻的 peak/valley 可能在同一个连通块，也可能并不是。把点相邻的 peak/valley 称为邻域，开始分类讨论：

- 如果询问中存在两个点，各自邻域在同一连通块，但是连通块编号不同，显然无解。
- 如果询问中每个点邻域所在连通块最大编号与最小编号的差 $> 2$，显然无解。
- 如果询问中存在点，邻域在同一连通块，那么所有点都应该要到这个连通块，称为 $g$。
- 如果询问中不存在点，邻域在同一连通块，并且每个点邻域所在连通块最大编号与最小编号的差 $=1$，显然有解（不断取 `MIN` 或 `MAX`）。
- 如果询问中不存在点，邻域在同一连通块，并且每个点邻域所在连通块最大编号 $mx$ 与最小编号 $mn$ 的差 $=2$，显然所有点都要尝试到中间的连通块，于是 $g=\frac{mx+mn}2$。
- 如果询问中存在点，邻域在同一连通块，那么所有点都应该要到这个连通块 $g$，但如果有点的邻域所在连通块均不为 $g$（比如 $g+1$ 和 $g+2$），显然无解。

仅剩都要去同一连通块的情况。最后把邻域不在同一连通块的点单独拿出来，分为想要上升（去 peak）的点和想要下降（去 valley）的点，分三类情况讨论：

- 先上升：上升点到相邻 peak 距离的 $\max<$ 下降点到相邻 peak 距离的 $\min$，有解。
- 先下降：下降点到相邻 valley 距离的 $\max<$ 上升点到相邻 valley 距离的 $\min$，有解。
- 都不满足则无解。

实现有细节。

```cpp
#include<bits/stdc++.h>
using namespace std;
#include "automata.h"

#define N 200005
int n,p[N];

bool is_high(int x){
	if(x-1>=1&&p[x-1]>p[x])return 0;
	if(x+1<=n&&p[x+1]>p[x])return 0;
	return 1;
}

bool is_low(int x){
	if(x-1>=1&&p[x-1]<p[x])return 0;
	if(x+1<=n&&p[x+1]<p[x])return 0;
	return 1;
}

int toh[N],tol[N],dish[N],disl[N];

void dfs1(int x){
	if(toh[x])return;
	if(is_high(x)){
		toh[x]=x;
		return;
	}
	if(x-1>=1&&p[x-1]>p[x]&&(p[x-1]>p[x+1]||x+1>n))
		dfs1(x-1),toh[x]=toh[x-1];
	else
		dfs1(x+1),toh[x]=toh[x+1];
}

void dfs2(int x){
	if(tol[x])return;
	if(is_low(x)){
		tol[x]=x;
		return;
	}
	if(x-1>=1&&p[x-1]<p[x]&&(p[x-1]<p[x+1]||x+1>n))
		dfs2(x-1),tol[x]=tol[x-1];
	else
		dfs2(x+1),tol[x]=tol[x+1];
}

int bel[N];
void initialize(std::vector<int> p_) {
    n=(int)p_.size();
    for(int i=1;i<=n;i++)p[i]=p_[i-1];
    for(int i=1;i<=n;i++){
    	if(!toh[i])dfs1(i);
    	if(!tol[i])dfs2(i);
    	dish[i]=abs(i-toh[i]);
    	disl[i]=abs(i-tol[i]);
	}
	vector<int>x;
	for(int i=1;i<=n;i++)
		if(is_high(i)||is_low(i))
			x.push_back(i);
	int cur=1;
	for(int i=0;i<x.size();i++){
		bel[x[i]]=cur;
		if(i<x.size()-1&&max(toh[x[i]],tol[x[i]])<min(toh[x[i+1]],tol[x[i+1]]))
			cur++;
	}
    return;
}

bool exists_program(std::vector<int> x) {
    int k = (int)x.size();
    for(int&y:x)y++;
    int go=0,mx=0,mn=0x3f3f3f3f;
    for(int i=0;i<k;i++){
    	if(bel[toh[x[i]]]==bel[tol[x[i]]]){
    		if(!go)go=bel[toh[x[i]]];
    		else if(go!=bel[toh[x[i]]])return false;
		}
		mx=max(mx,max(bel[toh[x[i]]],bel[tol[x[i]]]));
		mn=min(mn,min(bel[toh[x[i]]],bel[tol[x[i]]]));
	}
	if(mx-mn>2)return false;
	if(!go){
		if(mx-mn<=1)return true;
		else go=mn+1;
	}
	int th=0,th2=1e9,tl=0,tl2=1e9;
    for(int i=0;i<k;i++){
    	if(bel[toh[x[i]]]!=bel[tol[x[i]]]){
    		if(bel[toh[x[i]]]==go)th=max(th,dish[x[i]]),tl2=min(tl2,disl[x[i]]);
    		else if(bel[tol[x[i]]]==go)tl=max(tl,disl[x[i]]),th2=min(th2,dish[x[i]]);
    		else return false;
		}
	}
	if(th<th2)return true;
	if(tl<tl2)return true;
    return false;
}
```
