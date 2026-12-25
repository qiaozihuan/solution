[QOJ 上可以评测](https://vjudge.net/problem/QOJ-1139)

通信题好玩！
## Solution
无根树不好想，钦定 $0$ 为根转化成有根树。

从 $s$ 出发要么走向父亲，要么走向某个儿子。需要通过标签判断 $t$ 是否在某个儿子的子树内。

容易想到，记录每个点 $u$ 对应的 $\mathrm{dfn}$ 区间 $[l_u,r_u]$ 就能把子树关系转成区间包含关系。我们直接把 $[l_u,r_u]$ 存进编号，比如存 $l_u\times 1000+r_u$。

但是这样会有不少冗余。事实上只需要知道 $l_u$ 和所有儿子的 $r$，或者反之，就能确定子树结构。考虑交错存储，奇数层存 $l$，偶数层存 $r$。

不过还有一个问题：对于奇数层的点 $u$，$r_{fa_u}$ 等于最后一个儿子的 $r$，导致分不清这两个点。为何偶数层没有这个问题呢？因为 $l_{fa_u}=\mathrm{dfn}_{fa_u}$，不会等于第一个儿子的 $l$。

这启发我们让所有偶数层的点 $u$ 满足 $r_u=\mathrm{dfn}_u$。也就是**奇数层前序 dfs，偶数层后序 dfs**。
## Code
```cpp
#include "stations.h"
#include <bits/stdc++.h>
#define rep(i,a,b) for(int i(a);i<b;++i)
#define rept(i,a,b) for(int i(a);i<=b;++i)
#define eb emplace_back
using namespace std;
constexpr int N=1e3+5;
vector<int> g[N],res;
int d[N],cnt;
void dfs(int u,int pre){  // 奇数层前序，偶数层后序
	if(d[u]&1) res[u]=cnt++;
	for(int v:g[u]) if(v^pre) d[v]=d[u]+1,dfs(v,u);
	if(~d[u]&1) res[u]=cnt++;
}
vector<int> label(int n,int k,vector<int> u,vector<int> v){
	res.resize(n),cnt=0;
	rep(i,0,n) g[i].clear(),d[i]=0;
	rep(i,0,u.size()) g[u[i]].eb(v[i]),g[v[i]].eb(u[i]);
	dfs(0,0);
	return res;
}
int find_next_station(int s,int t,vector<int> c){
	if(c[0]>s){
		sort(c.begin(),c.end());
		int fa=c.back(),lst=s+1;
		c.pop_back();
		for(int x:c){
			if(lst<=t&&t<=x) return x;
			lst=x+1;
		}
		return fa;
	}else{
		sort(c.begin(),c.end(),greater<int>());
		int fa=c.back(),lst=s-1;
		c.pop_back();
		for(int x:c){
			if(x<=t&&t<=lst) return x;
			lst=x-1;
		}
		return fa;
	}
}
```
