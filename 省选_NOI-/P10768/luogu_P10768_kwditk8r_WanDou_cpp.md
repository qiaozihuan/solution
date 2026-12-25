## 前言
我说怎么没人证明最小生成树那一个结论，怎么这么难 QAQ。
## 题解
题意：在完全图 $G$ 中有 $n$ 个点，点权分别为 $a_1,a_2..a_n$，边 $(u,v)$ 的权值为 $a_u \times a_v$，求保留 $m(m\ge n-1)$ 条边后任然保持联通的子图边权最小值与其中的方案。
### 子问题一（最难）
如果直接求图太麻烦了，关键在于连通性问题，于是考虑去先构造一棵树，在这颗树的基础上再添 $(m-n+1)$ 个点。

想到要求边权最小和，于是想到最小生成树，便猜测最后构造出来的图一定是建立于该完全图的最小生成树的基础上，也就是说最小边权图的 MST 一定是 $G$ 的 MST。

~~命苦的来了~~。

以下为严格证明的广义情况，即边权无限制时该定理也成立。

#### 证明
声明：证明非本人独立完成，给出证明的人已同意（以下证明经本人改编）。

![](https://cdn.luogu.com.cn/upload/image_hosting/quoti2ry.png)

引理：在 $G$ 的某个最小生成树 $T$ 中，选出一条边 $(u,v)$，会将 $T$ 分为两个连通块，块中的点集为 $S_u,S_v$，定义图 $G$ 中关于 $S_u,S_v$ 的割 $E(S_u,S_v)=\{(x,y)|(x,y) \in G,x \in S_u,y \in S_v\}$，那么 $(u,v)$ 一定是这其中边权最小的边。

证明：假设 $\exist  (x,y) \in E(S_u,S_v) ,W_{(u,v)} > W_{(x,y)} $，那么在 $T$ 中将 $(u,v)$ 替换为 $(x,y)$ 有 $S_u,S_v$ 中的连通性不变，并且 $(x,y)$ 连接 $S_u,S_v$，$T$ 仍然保持联通，并且权值更小，与 $T$ 是 MST 矛盾。

---
接下来证明上面猜想的正确性。

证明：设 $G$ 的取 $m$ 条边的最小权值图为 $G'$。

取 $(u,v),(u,v) \in T,(u,v) \notin G'$，会将 $T$ 分为两个无关联的点集 $(S_v,S_u)$（交集为空）。

相应的，取 $(x,y) \in G'$，$(x,y) \notin T$，满足 $(x,y) \in  E(S_v,S_u)$（$(x,y)$ 不一定是 $G'$ 割边，因为 $G'$ 连通，所以一定存在这样的 $(x,y)$）。

讨论 $W_{(u,v)}$ 与 $W_{(x,y)}$ 的关系，由引理可知 $W_{(x,y)} \ge W_{(u,v)}$。

---



情况 $1$：$W_{(x,y)} > W_{(u,v)}$。

那么将 $(x,y)$ 替换为 $(u,v)$。

- 如果 $(x,y)$ 是 $G'$ 的割边，那将 $(x,y)$ 去除后 $S_v,S_u$ 仍保持内部联通，而且加入 $(u,v)$ 后 $S_u,S_v$ 重新连接。

- 如果不是，去了 $(x,y)$ 也保持连通，加上 $(u,v)$ 后也是连通。

因为 $W_{(x,y)} > W_{(u,v)}$，所以 $W_{G_{new}} \le W_{G'}$，并且边数一样，所以与 $G'$ 的定义不符，该情况不存在。

---

情况 $2$：$W_{(x,y)} = W_{(u,v)}$。


把 $T$ 里的 $(u,v)$ 换成 $(x,y)$，得到 $T'=T-(u,v)+(x,y)$。

- $(x,y) \in E(S_u,S_v)$，所以 $T'$ 还是棵生成树。
- 权值没变，所以 $T'$ **也是一棵 MST**。
- 原来 $(u,v)\notin G'$，现在换成 $(x,y)\in G'$——**$T'$ 比 $T$ 多一条边落在 $G'$ 里**。

同理，对于所有的这样的 $\{(x,y),(u,v)\}$，都可以将 $(u,v)$ 替换为 $(x,y)$，并且仍然为 $G$ 的 MST，直到不存在这样的边集，此时 $T$ 就是 $G'$ 的 MST（不好理解的话就可以认为是将 $T$ 变为 $T'$ 接着去换边，因为 $T$ 始终是 $G$ 的 MST，所以这样的替换可以直到不存在这样的边对，回顾定义，那么 $T$ 就是 $G'$ 的 MST）。

证毕。

### 子问题二
解决了最难证明的子问题一，现在来看如何求出 MST。

首先都可以想到要按照正负来讨论，$0$ 连谁都一样，不用管。

对于一个正数我们就会尽量让他连接最小的点，负数就会让他连一个大的点，那么就假设所有正数连最小的点，所有负数连最大的，这是理论最小，只要构造的出来就是 MST（为了方便，下面统一将 $0$ 记为正数）。

- 边数：最小的点连接了所有除自身（当它为正）的正点，最大的点连接了所有除自身（当它为负）负点，共连了 $n$ 次，但最小和最大连了 $2$ 次，共 $n-1$ 条边。
- 连通性：所有正点连接了最小的点，最小的点连接了最大的点（或没有连，此时所有点都可以通过它保持连通），最大的点连接了所有负点（也会没连，理由同上），所有正点可以通过最小点连通，所有负点通过最大点连通，正点可以通过最小连最大连通负点，所以连通。

于是我们构造出来了 MST。

### 子问题三
现在来求剩下的边，我们将点按权排序。

首先不难发现对于一个点和它连的所有边在排序后一定是连续的（证明简单，因为点权单调，所以乘积单调，若选了一个不连续的，那一定存在另一个点使得边权更小），于是相当于求 $a_u\times a_v$ 前 $m-n+1$ 大（排除树边），可以用一个类似 [丑数](https://www.luogu.com.cn/problem/P2723) 的处理方式，将每一个点除了树边的最小边加入堆，然后一个个去计算，因为下一个要连的点可以很快求出（连续），所以复杂度 $O((m+n) \log n)$。

或者看作另类的 Prim，单次处理只加入下一个会选的最小点，正确性显然。

## Code
用 gp_hash_table 去判连通性，（[map](https://www.luogu.com.cn/record/276532594)，[unordered_set](https://www.luogu.com.cn/record/276535861)，[unordered_map](https://www.luogu.com.cn/record/277050729) 我都试过了 TLE）。
::::info[代码]

```cpp
#include<bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
using namespace __gnu_pbds;
#define int long long
using namespace std;
const int N=1e6+10;
inline int read(){
	int k=0,f=1,c=getchar();
	for(;!isdigit(c);c=getchar())if(c=='-')f=-1;
	for(;isdigit(c);c=getchar())k=(k<<1)+(k<<3)+(c^48);
	return k*f;
}
int n,m;
struct node{
	int id,v;
}a[N];
int ans;
int cur[N];
priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > > q;
gp_hash_table<int,bool>mp[N];
bool add(int x,int y){
	if(mp[x][y]){return 0;} 
	mp[x][y]=mp[y][x]=1; 
	ans+=a[x].v*a[y].v;
	return 1;
}
bool com(node x, node y){return x.v<y.v;}
signed main(){
	cout.tie(0);
	n=read(),m=read();
	for(int i=1; i<=n; i++){a[i].v=read(),a[i].id=i;}
	sort(a+1,a+n+1,com);
	for(int i=1;i<=n;i++){mp[i][i]=1;cur[i]=(a[i].v>=0)?1:n;(a[i].v>=0)?add(1,i):add(i,n);}
	for(int i=1;i<=n;i++){//类似prime
		if(a[i].v>=0){
			while(cur[i]<=n&&mp[i][cur[i]])cur[i]++; 
			if(cur[i]<=n)
				q.push(make_pair(a[cur[i]].v*a[i].v,i)); 
		}else{
			while(cur[i]>=1&&mp[i][cur[i]])cur[i]--;
			if(cur[i]>=1)
				q.push(make_pair(a[cur[i]].v*a[i].v,i));
		}
	}
	m-=n-1;
	int x;
	while(m){
		x=q.top().second;
		q.pop();
		m-=add(x,cur[x]);
		if(a[x].v>=0){
			while(cur[x]<=n&&mp[x][cur[x]])cur[x]++;
			if(cur[x]<=n)
				q.push(make_pair(a[cur[x]].v*a[x].v,x));
		}else {
			while(cur[x]>=1&&mp[x][cur[x]])cur[x]--;
			if(cur[x]>=1)
				q.push(make_pair(a[cur[x]].v*a[x].v,x));
		}
	}
	
	cout<<ans<<'\n';
	for(int i=1;i<=n;i++){
		for(pair<int,int>j:mp[i])if(j.first>i&&j.second){
			cout<<a[i].id<<' '<<a[j.first].id<<'\n';
		}
	}
	return 0;
}

```
::::
