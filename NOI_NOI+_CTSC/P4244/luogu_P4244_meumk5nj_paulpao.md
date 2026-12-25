### Solution
仙人掌的题分为两步走：处理 DFS 树上的以及环上的。

对于树上的直径，我们回顾一下做法。定义 $f_u$ 表示 $u$ 向下延伸的最长路径，对于 $u$ 的子节点 $v$，先更新答案，$ans\gets\max(ans,f_u+f_v+1)$，然后更新自身最长路径，$f_u\gets\max(f_u,f_v+1)$。

仙人掌与树唯一的区别是多了一些环，我们通过 tarjan 算法判断一条边是否在环上，如果不在环上，直接采用树上直径的方法更新，如果在环上，我们采用环形 DP 处理。

由于 DFS 树的结构，一个环必定只有一条返祖边和很多树边，我们把返祖边两端中的“祖先”称为环顶，另一个端点称为环底，显然的，一个环底与一个环顶确定一个环，那么我们可以在 DFS 过程中预处理出以 $u$ 为环顶的每个环底，DFS 后分别处理每个环，转化为环形 DP 问题。

对于环上的处理，我们断环成链，处理每个距离不超过 $\frac{L}{2}$ 的点对（$L$ 为环长度）那么对于这两个点，他们两者的距离为 $(j-i)+a_i+a_j$，这里的下标是我们把所有环上节点重新拿出来弄成一个新的序列以后的下标，$a_i$ 为环上第 $i$ 个点的 $f$，即 $a_i=f_{loop_i}$。

过环的最长路径为：
$$
\max_{i-j\le\frac{L}{2}} ((j-i)+a_i+a_j)
$$
单调队列维护即可。

最后更新一下 $f_{loop_0}=\max_{i} (\min(i,L-i)+f_i)$。即更新环顶的 $f$。
### Code
```cpp
#include<iostream>
#include<vector>
#include<deque>
#include<algorithm>
#include<cstring>
#include<cstdio>
using namespace std;
const int N=50005;
vector<int> r[N],cyc[N];
int n,m;
int ans=0;
int f[N],pr[N];
int dfn[N],low[N],tot=0;
int a[N*2];
void solve(int top,int bot){
	vector<int> ring;
	
	for(int i=bot;i!=top;i=pr[i]){
		ring.push_back(i);
	}
	ring.push_back(top);
	reverse(ring.begin(),ring.end());
	
	int L=ring.size();
	for(int i=0;i<L;i++){
		a[i+L]=a[i]=f[ring[i]];
	}
	int K=L/2;
	deque<int> q;
	for(int i=0;i<2*L;i++){
		while(!q.empty()&&q.front()<i-K){
			q.pop_front();
		}
		if(!q.empty()){
			int j=q.front();
			ans=max(ans,a[i]+i+a[j]-j);
		}
		while(!q.empty()&&(a[q.back()]-q.back())<=(a[i]-i)){
			q.pop_back();
		}
		q.push_back(i);
	} 
	for(int i=1;i<L;i++){
		int d=min(i,L-i);
		f[top]=max(f[top],a[i]+min(i,L-i));
	}
}
void tarjan(int u,int fa){
	//cout<<u<<endl;
	dfn[u]=low[u]=++tot;
	pr[u]=fa;
	for(int i=0;i<r[u].size();i++){
		int v=r[u][i]; 
		if(v==fa) continue;
		if(!dfn[v]){
			tarjan(v,u);
			low[u]=min(low[u],low[v]);
			if(low[v]>dfn[u]){
				ans=max(ans,f[u]+f[v]+1);
				f[u]=max(f[u],f[v]+1);
			}
			
		} 
		else if(dfn[v]<dfn[u]){
			low[u]=min(low[u],dfn[v]);
			cyc[v].push_back(u);
		}
	}
	for(int bo:cyc[u]){
		solve(u,bo);
	}
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int k,fi;
		cin>>k>>fi;
		for(int j=1;j<=k-1;j++){
			int se;
			cin>>se;
			r[se].push_back(fi);
			r[fi].push_back(se);
			fi=se;
		}
	}
	tarjan(1,0);
	cout<<ans<<'\n'; 
	return 0;
} 
```
