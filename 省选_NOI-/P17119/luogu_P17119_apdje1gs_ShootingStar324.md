> 出题人题解。

考虑将羊圈转化为一个图，每行/列为一个节点，共 $2n$ 个节点。对于每头羊，连接其行（记为 $u$）和列（记为 $v$）。我们定义一只蓝羊为边 $u\to v$，一只红羊为边 $v\to u$。由于每列最多有一头蓝羊，每行最多有一头红羊，容易发现每个节点的入度最多为 1。由于蓝羊可以转化成红羊（即反转方向），所以问题就转化成了：在一张有向二分图上，有一些边可以被修改，你需要计算选择一些可以被修改的边反转方向，使得反转后每个节点的入度不超过 1 的方案数。

:::info[展开以查看图片]
这是样例 1 中修改前的羊圈：
![](https://cdn.luogu.com.cn/upload/image_hosting/5zvqd5ym.png)

四种方案如图所示，其中紫色的边由反转得到：
![](https://cdn.luogu.com.cn/upload/image_hosting/kflpl86p.png)
:::

由于红边影响判断，我们先去除红边。定义节点 $u$ 的**节点容量**表示节点 $u$ 可以容纳的**最大入度数**，初始为 1。发现红边无法进行任何修改，也就是说红边始终消耗某个固定节点的节点容量。不难想到将被红边指向的节点的节点容量减去 1。由于蓝边如果是单向不好处理，我们将其改为无向边，问题转化为对无向边进行定向。

我们发现对边的定向只会影响同一个连通块中的方案数，不同的连通块方案数互不影响。容易得到总方案数为所有连通块方案数的乘积。形式化地，设原图 $G$ 的连通块为 $G_{1},G_{2},\dots,G_{k}$，记 $\text{ways}(G_{i})$ 为第 $i$ 个连通块的方案数，则总方案数
$$
\text{ans} = \left( \prod_{i=1}^{k} \text{ways}(G_i) \right) \bmod 218105633.
$$


接下来对于每个连通块 $G_{i}$，我们需要计算每个连通块的答案 $\text{ways}(G_{i})$。

我们定义一个连通块的**特征**为一个三元组 $(V,E,K)$，其中：
- $V$ 为连通块中的点数；
- $E$ 为连通块中的边数；
- $K$ 为连通块中节点容量为 $0$ 的节点个数。

接下来我们分情况讨论：

**情况一：$E>V$** \
由于一共只有 $V$ 个节点，所以该连通块的总入度最大为 $V$。然而，连通块中一共有 $E$ 条边，由于 $E>V$，所以必然导致某个节点的入度大于 1，故此时 $\text{ways}(G_{i})=0$。

**情况二：$E=V$（基环树）** \
此时总入度 $E$ 与节点数 $V$ 相等，恰好每个节点入度均为 1。\
环上的定向有两种（顺时针或逆时针），树枝只能向外。所以： 
- 若 $K=0$，则 $\text{ways}(G_{i})=2$；
- 若 $K>0$，则必然有至少一个节点无法承担 1 的入度，此时 $\text{ways}(G_{i})=0$。

**情况三：$E=V-1$（树）** \
此时总入度 $E$ 比节点数 $V$ 少一个，说明恰好 1 个节点入度为 0（即根节点），其他节点入度为 1。 
- 若 $K=0$，则任何一个节点都可以作为根，$\text{ways}(G_{i})=V$；
- 若 $K=1$，则节点容量为 0 的节点必须当根，$\text{ways}(G_{i})=1$；
- 若 $K>1$，即存在多个节点容量 0 的节点，则必有至少一个不是根，然而不是根的节点必须承担一条入度，所以无法使该连通块合法，即 $\text{ways}(G_{i})=0$。

**不可能出现 $E<V-1$**，因为连通图至少有 $V-1$ 条边。

:::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define PLL pair<ll,ll>
const ll N=2e5+10;
const ll P=218105633;
ll n,m;
vector<ll> g[N*2];
ll cap[N*2];	//节点容量
struct result{
	ll v,e,k;
};
bool vis[N*2];
result bfs(ll s){
	result res={0,0,0};
	queue<ll> q;
	vis[s]=1;
	q.push(s);
	while(!q.empty()){
		ll u=q.front();
		q.pop();
		res.v++;
		if(cap[u]==0){
			res.k++;
		}
		for(auto v:g[u]){
			res.e++;
			if(vis[v]){
				continue;
			}
			vis[v]=1;
			q.push(v);
		}
	}
	res.e/=2;	//由于是无向图，所以统计出的边数要除二
	return res;
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(ll i=1;i<=2*n;i++){	//注意一下，是 2n 个节点
		cap[i]=1;
	}
	while(m--){
		ll r,c;
		char x;
		cin>>r>>c>>x;
		if(x=='R'){
			cap[r]--;
			if(cap[r]<0){	//如果一个节点的容量已经未付，直接判断无解
				cout<<0;
				return 0;
			}
		}
		else{
			g[r].push_back(n+c);
			g[n+c].push_back(r);
		}
	}
	ll ans=1;
	for(ll u=1;u<=2*n;u++){
		if(!vis[u]){
			auto res=bfs(u);
			ll ways;
			if(res.e>res.v){
				ways=0;
			}
			else if(res.e==res.v){
				if(res.k==0){
					ways=2;
				}
				else{	//res.k>0
					ways=0;
				}
			}
			else{	//res.e==res.v-1
				if(res.k==0){
					ways=res.v;
				}
				else if(res.k==1){
					ways=1;
				}
				else{	//res.k>1
					ways=0;
				}
			}
			ans*=ways;
			ans%=P;
		}
	}
	cout<<ans;
	return 0;
}
```
:::
