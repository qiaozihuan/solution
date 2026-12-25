[题目传送门](https://www.luogu.com.cn/problem/P11220)

CSP 考前三天写篇题解攒攒 rp。

---
以下的“路径”均指简单路径。
## 铺垫
这段内容为我如何想到用圆方树的，想到圆方树的可以跳过。

读题，发现操作 $1$ $2$、$3$ $4$ 互逆，所以整道题可视作一个有 $n+1$ 个无向连通图。（操作 $1$ $2$ 所连的边构成了一颗树）

那么原题中“完美的”序列就是图上的一条简单路径。

对于题目中这一条：
> 存在至少一个”完美的”序列 $c$，使得十进制下有 $c_1=z$。同时，对于上述**任意的** $b$，均有**恰好**一对 $(i, j)$，满足 $1 \le i \le |b|$，$1 \le j \le |c|$，使得 $b_i = c_j$。

不妨钦定 $j=|c|$，即这个相同的数就是 $c$ 最后一个数。可以证明这样统计师不重不漏的。

于是问题就转化成了：
> 对于图上的每个点 $i$，满足以下条件的三元组 $(x,y,z)$ 的个数：
>> $x\ne y$，且对于所有 $x$ $y$ 之间经过 $z$ 的路径，不存在 $i$ $z$ 之间的路径，与这条路径有除了 $z$ 以外的公共点。

于是考虑圆方树。

## 思路
将图转成圆方树之后，问题变为：
> 对于树上的每个圆点 $i$，满足以下条件的三元组 $(x,y,z)$ 的个数：
>> $x\ne y$，$x$ $y$ 之间的路径经过 $z$，且这条路径与 $i$ $z$ 之间的路径不存在除了 $z$ 以外的公共点。

那么对于每个 $i(i\in [0,n])$，在求解其答案时，先将其置为根，枚举 $z$ ，可以发现此时满足情况的 $(x,y)$ 的充要条件是 $x$、$y$ 分别位于 $z$ 的不同子树或者其中有一个点就是 $z$。

求 $(x,y)$ 的数量可以在遍历时顺带求出，于是我们有了 $O(N^2)$ 做法。

降低复杂度的话，因为对于每个 $z$，如果其子树的形态不变的话，它的贡献是不变的，所以可以换根。

## AC code
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace cs{
	#define LL long long
	const int N=3e5;
	int n,w;
	vector<int>v[N+5],bf[2*N+5];
	int dfn[N+5],low[N+5],cnt,bcc;
	stack<int>st;
	void tarjan(int rt,int prt){
		int y;
		dfn[rt]=low[rt]=++cnt;
		st.push(rt);
		for(auto u:v[rt]){
			if(!dfn[u]){
				tarjan(u,rt);
				if(low[u]>=dfn[rt]){
					bcc++;
					do{
						y=st.top();
						st.pop();
						bf[y].push_back(bcc+n);
						bf[bcc+n].push_back(y);
					}while(y!=u);
					bf[rt].push_back(bcc+n);
					bf[bcc+n].push_back(rt);
				}
				else low[rt]=min(low[rt],low[u]);
			}
			else if(u!=prt)low[rt]=min(low[rt],dfn[u]);
		}
	}
	LL ans[2*N+5],real_ans[2*N+5],nowans;
	int siz[2*N+5];
	void dfs(int rt,int prt){
		if(rt<=n)siz[rt]=1;
		else siz[rt]=0;
		for(auto u:bf[rt]){
			if(u==prt)continue;
			dfs(u,rt);
			ans[rt]+=siz[rt]*1ll*siz[u];
			siz[rt]+=siz[u];
		}
		if(rt<=n)nowans+=ans[rt];
	}
	void DP(int rt,int prt){
		real_ans[rt]=nowans;
		int osiz=siz[rt],uosiz;
		LL oans=ans[rt],uoans;
		if(rt<=n)nowans-=oans;
		for(auto u:bf[rt]){
			if(u==prt)continue;
			uosiz=siz[u];
			uoans=ans[u];
			if(u<=n)nowans-=uoans;
			siz[rt]=n+1-siz[u];
			ans[rt]=oans-siz[rt]*1ll*siz[u];
			ans[u]+=siz[u]*1ll*(n+1-siz[u]);
			siz[u]=n+1;
			if(rt<=n)nowans+=ans[rt];
			else nowans+=ans[u];
			DP(u,rt);
			if(rt<=n)nowans-=ans[rt];
			else nowans-=ans[u];
			siz[u]=uosiz;
			ans[u]=uoans;
			if(u<=n)nowans+=uoans;
		}
		if(rt<=n)nowans+=oans;
		siz[rt]=osiz;ans[rt]=oans;
	}
	int main(){
		ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
		cin>>n>>w;
		int x,y,f;
		for(int i=0;i<=w;i++){
			v[i].push_back(i/3);
			v[i/3].push_back(i);
			x=i%3;
			if(x!=0){
				f=1;
				y=i/3;
				while(y){
					y/=3;
					f*=3;
				}
				y=i/3+x*f;
				if(y<=n){
					v[i].push_back(y);
					v[y].push_back(i);
				}
			}
		}
		for(int i=w+1;i<=n;i++){
			v[i].push_back(i/3);
			v[i/3].push_back(i);
		}
		tarjan(0,-1);
		dfs(0,-1);
		DP(0,-1);
		for(int i=0;i<=n;i++){
			cout<<real_ans[i]*2<<"\n";
		}
		return 0;
	}
}
int main(){
	cs::main();
	return 0;
}
```
