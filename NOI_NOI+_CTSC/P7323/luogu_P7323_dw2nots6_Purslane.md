# Solution

WC 2024 RP++！

如果我们有 $u \to v$ 的合法括号序列，那么 $v \to u$ 也必定存在一个合法的括号序列。（交换性）显然 $u \to u$ 有合法的括号序列。（自反性）。如果 $u \to v$ 有合法的括号序列，$v \to w$ 有合法的括号序列，则 $u \to w$ 也有合法的括号序列，比如直接拼在一块。（传递性）

因此，存在 $u \to v$ 的合法括号序列可以看做一种等价关系，最终必定是很多等价类合并出来的结构（可以看做缩点之后的结果）。

如何判断目前所有等价类都是极大的呢？如果存在两个等价类可以合并，必定存在三个等价类 $A,B,C$，使得 $A \to B$ 中（准确来说，是集合 $\{(u,v,w)|u \in A,v\in B,(u,v,w) \in E\}$ 中）有左括号 $id$，$B \to C$ 中有右括号 $id$。换句话说，$B$ 往两个不同的等价类 $A$ 和 $C$ 同时连了右括号 $id$。

考虑对于每个等价类，用 $S_i$ 维护这个等价类往外连接的所有边（而且全是右括号）以及向内连接的所有边（全是左括号），并且按照边的类型为第一关键字，另一端的等价类的某一个代表元（不过一个等价类的代表元并不需处处相等）为第二关键字排序。

考虑用一个队列维护当前所有待合并的等价类。并且考虑如何实现一次合并操作。

将集合 $S$ 与 $T$ 合并的时候，我们使用启发式合并把它们向外的集合合并了。比较容易发现，我们对于一个等价类，对于每种括号的种类只需要记录一个相连的等价类（**可以是他自己。**）

考虑到这样只会最多进行 $O(m)$ 次合并操作（绝大多数可以通过发现这两个集合已经合并过了而跳过），所以复杂度为 $O(n \log^2 n)$。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=3e5+10;
int n,m,k,sze[MAXN],fa[MAXN];
struct Node {int op,to;};
bool operator <(Node A,Node B) {
	if(A.op!=B.op) return A.op<B.op;
	return A.to<B.to;	
}
int find(int u) {return (fa[u]==u)?u:(fa[u]=find(fa[u]));}
set<Node> tw[MAXN];
queue<pair<int,int>> mg;
void insert_w(int u,int v,int w) {
	auto it=tw[u].lower_bound({w,0});
	if(it!=tw[u].end()&&(it->op==w)) mg.push({v,it->to});
	else tw[u].insert({w,v});
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m>>k;
	ffor(i,1,n) fa[i]=i;
	ffor(i,1,m) {int u,v,w;cin>>u>>v>>w,insert_w(v,u,w);}
	while(!mg.empty()) {
		int u=mg.front().first,v=mg.front().second; mg.pop();
		if(find(u)==find(v)) continue ;
		u=find(u),v=find(v);
		if(tw[u].size()<tw[v].size()) swap(u,v);
		fa[v]=u;
		for(auto pr:tw[v]) {
			int op=pr.op,to=pr.to;
			auto it=tw[u].lower_bound({op,0});
			if(it!=tw[u].end()&&it->op==op) {if(find(it->to)!=find(to)) mg.push({it->to,to});}
			else tw[u].insert({op,to});
		}
		tw[v].clear();
	}
	ffor(i,1,n) sze[find(i)]++;
	long long ans=0;
	ffor(i,1,n) ans+=1ll*sze[i]*(sze[i]-1)/2;
	cout<<ans;
	return 0;
}
```
