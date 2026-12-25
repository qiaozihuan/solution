给一个简易的 $O(\frac{n^3}{w})$ 的做法。

首先建出费用流模型，左部点是 $\binom{n}{2}$ 个可选择的点，右部点有 $n$ 个，分别代表房间 $(i,i)$。所有边流量为 $1$，源点向左部点连的边费用为 $a_{i,j}$，其余边费用都为 $0$。左部点向右部点的连边是一个区间。

考虑从大到小尝试加入每个数，直接从这个数对应的左部点开始 dfs，跑出一条增广路来，这个过程可以使用 bitset 优化，由于交错树大小为 $O(n)$，那么单次增广就是 $O(\frac{n^2}{w})$ 的。

直接做是 $O(\frac{n^4}{w})$ 的，考虑优化。注意到只会有 $O(n)$ 次 dfs 增广成功，在一次增广成功之后，如果一个右部点 $u$ 被访问了，并且在本次的 dfs 中增广失败，那么他在后面的数的 dfs 中都不用被考虑（必定会增广失败），直到下一个数被增广成功，这个点 $u$ 才需要再次被考虑。这样两次增广成功之间的 dfs 均摊复杂度 $O(\frac{n^2}{w})$。那么总复杂度就是 $O(\frac{n^3}{w})$。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=2e3+5;
bitset<N> now,all,A[N],B[N],ok,tt,vis;
int l[N*N],r[N*N],n,ma[N];ll ss;
int dfs(int u){
	bitset<N> tmp=B[r[u]]&A[l[u]-1];
	tt=tmp&ok;
	if(tt.count()){
		int v=tt._Find_first();
		ok[v]=0;ma[v]=u;return true;
	}
	while((tt=(now&tmp)).count()){
		int v=tt._Find_first();
		now[v]=0;
		if(dfs(ma[v])){
			ma[v]=u;
			return true;
		}
		vis[v]=0;
	}
	return false;
}
void solve(int N, vector<vector<int>> a,long long& ss, vector<int>& t){
	n=N;ss=0;
    for(int i=1;i<=n;i++)all[i]=1;
    for(int i=1;i<=n;i++)
    for(int j=1;j<=i;j++){
    	int x=a[i-1][j-1];
    	l[x]=j,r[x]=i;
	}
	for(int i=1;i<=n;i++)A[0][i]=1,ok[i]=1;
	for(int i=1;i<=n;i++){
		A[i]=A[i-1],A[i][i]=0;
		B[i]=B[i-1],B[i][i]=1;
	}
	int cnt=0;
	for(int i=n*(n+1)/2;i;i--){
		now=vis;
		if(dfs(i))ss+=i,vis=all;
		if(cnt==n)break;
	}
	for(int i=1;i<=n;i++)
	t.emplace_back(ma[i]);
}
```
