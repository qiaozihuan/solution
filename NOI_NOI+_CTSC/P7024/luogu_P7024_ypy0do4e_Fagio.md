终于能写人生第一篇题解了。

题目就是求一个 `for` 循环嵌套的运行次数，也就是每个变量满足范围关系的所有可能方案个数。

每个 `for` 语句的区间代表着两个差分约束关系：左起点 -> 自变量；自变量 -> 右起点。

这样就能建出来一个图，发现同一边双内的所有点值都是相同的，所以可以看作一个点。

缩完点后这时的图的点数就是 $k$ 指数，因为他们的变化范围都是在 $[1,n]$ 间的。

那么常数项如何求？

首先注意到 $i\le j\le k$ 和 $i<j<k$ 的三次项的系数一定是相同的，因为有取等的情况都是影响的二次项和一次项。

然后常数项显然是 $\frac{c}{k!}$，$c$ 代表符合要求的排列数量，然后 $c$ 就是小于等于关系变成小于关系后的拓扑排序数量（一个拓扑排序显然是一个符合要求的排列）。

一个 DAG 的拓扑排序数量的求法是状压 DP：

- $dp_s$ 代表点集为 $s$ 时的拓扑排序数量。
- - $dp_{s\cup i}+=dp_s$ 当 $i\notin s$ 且 $i$ 的所有儿子都在 $s$ 中（这样 $i$ 才能确定怎么放）。

以下是 AC 代码：
```c++
#include<bits/stdc++.h>
using namespace std;
#define int long long
int m,dfn[30],low[30],cnt,scc[30],t,son[30],dp[(1<<25)];
vector<int>g[30],o;
stack<int>s;
void tarjan(int u){
	dfn[u]=low[u]=++cnt;
	s.push(u);
	for(auto v:g[u]){
		if(!dfn[v]){
			tarjan(v);
			low[u]=min(low[u],low[v]);
		}else if(!scc[v]){
			low[u]=min(low[u],dfn[v]);
		}
	}
	if(low[u]==dfn[u]){
		t++;
		while(s.size()){
			int x=s.top();
			s.pop();
			scc[x]=t;
			if(x==u)break;
		}
	}
}
int gcd(int a,int b){
	if(b==0){
		return a;
	}
	return gcd(b,a%b);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>m;
	for(int i=1;i<=m;i++){
		string s;cin>>s;
		if(s=="for"){
			cin>>s;
			int c=s[0]-'a'+1;
			cin>>s>>s;
			char l=s[6];
			cin>>s;
			char r=s[0];
			o.push_back(c);
			if(l!='1'){
				g[l-'a'+1].push_back(c);
			}
			if(r!='n'){
				g[c].push_back(r-'a'+1);
			}
		}
	}
	for(auto i:o){
		if(!dfn[i]){
			tarjan(i);
		}
	}
	cout<<t<<" ";
	for(auto u:o){
		for(auto v:g[u]){
			if(scc[u]!=scc[v]){
				son[scc[u]-1]|=(1<<(scc[v]-1));
			}
		}
	}
	dp[0]=1;
	for(int s=0;s<(1ll<<t);s++){
		for(int i=1;i<=t;i++){
			if(s&(1ll<<(i-1)))continue;
			if((s|son[i-1])==s){
				dp[s|(1ll<<(i-1))]+=dp[s];
			}
		}
	}
	int z=dp[(1ll<<t)-1],m=1;
	for(int i=1;i<=t;i++){
		m*=i;
	}
	cout<<z/gcd(z,m)<<"/"<<m/gcd(z,m);
	return 0;
}
```
