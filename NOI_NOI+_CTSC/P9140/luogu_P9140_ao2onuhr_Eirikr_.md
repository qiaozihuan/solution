[博客](https://ntsc.flowus.cn)

本题有助于我们完全了解同余最短路。

对于总容量很大的完全背包问题，我们通常会使用同余最短路。并且我们会发现，最后的最优方案一定是某个性价比最高的物品重复很多次，然后剩下一些物品在一个小范围内。

并且我们考虑同余最短路（就考虑例题 #1（[前情回顾](https://ntsc-yrx.github.io/oi-beats/site/%E5%9B%BE%E8%AE%BA/%E6%9C%80%E7%9F%AD%E8%B7%AF/%E5%90%8C%E4%BD%99%E6%9C%80%E7%9F%AD%E8%B7%AF/)）的），我们发现最后答案的组成也是某个很小的 $by+cz$，再加上很大的 $ax$ 组成的。

因此我们的 $x$ 要选什么就很显然啦，就是性价比最高的那个。下面我们就令 $x$ 为性价比最高的物品的编号



那么接下来怎么做呢？我们怎么样取确定一条边的边权，还有，怎么样统计答案？

这里我们先回到背包问题的基本做法上，dp。

定义 $f_i$ 为选择物品的体积为i时的最大价值。那么我们就有：

$$f_i=\max(f_{i-kv_j}+kc_j)$$

但是我们不太可能取枚举 $k$ 又要枚举 $j$，因此我们直接考虑从体积为 $j$ 到体积为 $i$ 的最优价值差。即我们写成以下形式：

$$f_i=\max(f_j+w(i-j))$$

我们发现，只要体积是 $v_x$ 的整数倍，我们就使用一个 $x$ 替代。于是有：

$$f_i=\max(f_j+\lfloor\frac{(i-j)}{v_x}\rfloor\times c_x+f_{(i-j)\bmod v_x})$$

然后呢？

如果放在同余最短路上，那么我们所有的下标都对 $v_x$ 取模，那么 $f$ 值会越滚越大，并且没有人知道它滚了几圈！

但是如果我们不知道它滚了几圈，我们怎么样确定最后我们需要多少个 $x$ 才可以凑到询问的 $V$ 呢？

因此我们需要改进以下我们的 dp。将 $f$ 的定义修改为选体积为 $i$（在模 $v_x$ 意义下）的物品，其与最优选法的最小差值。这里的最优选法自然就是只选 $x$ 物品。当然这个差值有正有负，因为 $x$ 可能选不满体积 $i$。

不过我们不管这些。只要我们求出了 $f$，那么答案就很简单了。对于询问 $V$，除去凑数的一大堆 $x$，剩下的就是 $V\bmod v_x$，那么差值就是 $f_{V\bmod v_x}$。加上只选 $x$ 的最优选法的价值 $\lfloor\frac{V}{v_x}\rfloor\times c_x$ 就是答案。



$$f_i=\max(f_{(i+v_j)\bmod v_x}+\lfloor\frac{i+v_j}{v_x}\rfloor\times c_x)$$

考虑跑最短路（当然这里应该是最长路）就相当于从一个状态加上一些权值变成下一个状态，那么按照上面的转移建图即可。

这里丢一个带 SLF 优化的代码。

```C++
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define itn int
#define mp make_pair
#define pb push_back
#define pii pair<int,int>
#define pf first 
#define ps second
#define cdbg(x) cerr<<#x<<" = "<<x<<'\n';
#define rd read()
inline int read(){
	int x;
	cin>>x;
	return x;
}

const int N=2e6+5;
const int INF=1e18;
const int MOD=998244353;


/*

策略

同余最短路解决完全背包问题，这是一个典型的题目

但是本题除了要求恰好意外，还要要求价值最大。
先考虑贪心，发现对于最优解的很大一部分容量，都是在取性价比最高的物品。这是我们写同余最短路的一个很重要的限制：
我们的模数旧应该是取的次数异常多的数字

然后呢？我们每条路的长度应该是多少？
根据要求，应该是使得我们求出的f_i为k%mod=i中性价比最高的
但是注意这里的性价比和mod有关，因为如果我们取的越少，那么我们的mod就可以取得越多

*/

list<int> q;
int d[N];
bitset<N> vis;
struct edge{
	int v,w;
};
vector<edge> e[N];

void add(int a,int b,int c){
	// cerr<<a<<' '<<b<<' '<<c<<endl; 
	e[a].pb({b,c});
}

void spfa(){
	memset(d,-0x3f3f,sizeof d);
	d[0]=0;
	q.push_back(0);
	while(q.size()){
		int x=q.front();
		q.pop_front();
		vis[x]=0;
		for(auto v:e[x]){
			if(d[v.v]<d[x]+v.w){//最长路
				d[v.v]=d[x]+v.w;
				if(!vis[v.v]){
					if(d[v.v]>d[q.front()])
						q.push_front(v.v);
					else q.push_back(v.v);
					vis[v.v]=1;
				}
			}
		}
	}
}

int mid=1,v[N],c[N];

void solve(){
	int n=rd;
	int q=rd;
	for(int i=1;i<=n;i++){
		v[i]=rd;
		c[i]=rd;
		if(v[mid]*c[i]>v[i]*c[mid])mid=i;
	}
	cdbg("OK");


	for(int i=1;i<=n;i++){
		if(i==mid)continue;

		for(itn j=0;j<v[mid];j++){
			add(j,(j+v[i])%v[mid],c[i]-(j+v[i])/v[mid]*c[mid]);
			// add(j,(j+v[i])%v[mid],c[j]-((j+v[i])%v[mid]+v[j])/v[mid]*c[mid]);
		}
	}



	spfa();
	cdbg(v[mid]);
	while(q--){
		int V=rd;
		int res=V/v[mid]*c[mid]+d[V%v[mid]];
		if(res<0)res=-1;
		cout<<res<<endl;
	}
}
signed  main(){
	int T=1;
	while(T--){

		solve();
		// if(T)puts("");
	}
	return 0;
}
```
