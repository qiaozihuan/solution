## [逝世传送门](https://www.luogu.com.cn/problem/P4323)

前置知识：输入输出，树上哈希

### 题意
$B$ 树为 $A$ 树打乱编号后,加上一个点,现在要你求出那个多加的点（即减掉 $B$ 树的个点后，$A$ 树与 $B$ 树**同构**）。
### 思路
先考虑暴力算法：枚举要删掉的点 $i$，每次删点后 $O(n ^ 2)$ 比较两树，时间复杂度 $O(n ^ 3)$，这显然会 TLE。 ~~于是我们选择换道题写~~。于是我们选择优化，我们先算出两树的 hash 值，因为节点的编号被打乱，所以我们还要求出以每个节点为根的 hash 值并用 set 维护，以 $O(\log n)$ 的复杂度比较两树，时间复杂度 $O(n \log n)$。
### 代码

```cpp

#include<bits/stdc++.h>
#define ull unsigned long long
using namespace std;
const int MAXN=1e5+10,MAXP=2e6+12;
int n;
int father[MAXN],siz[MAXN],In[MAXN];
int p[MAXP];
bool Isprime[MAXP];
ull dp[MAXN],g[MAXN];
vector<int>vec[MAXN];
set<ull>st;
void Euler_sieve(int x){
	memset(Isprime,true,sizeof(Isprime));
	p[0]=0;
	for(int i=2;i<=x;i++){
		if(Isprime[i]) p[++p[0]]=i;
		for(int j=1;j<=p[0] && i*p[j]<=x;j++){
			Isprime[i*p[j]]=0;
			if(i%p[j]==0) break;
		}
	}
}
void dfs_hash(int u,int fa){
	siz[u]=1;
	dp[u]=1;
	for(int i=0;i<vec[u].size();i++){
		int v=vec[u][i];
		if(v==fa) continue;
		dfs_hash(v,u);
		dp[u]+=dp[v]*p[siz[v]];//计算hash值
		siz[u]+=siz[v];//统计子树大小
	}
}
//换根DP
void dfs_g(int u,int fa,ull fv){
	g[u]=dp[u]+p[n-siz[u]]*fv;
	for(int i=0;i<vec[u].size();i++){
		int v=vec[u][i];
		if(v==fa) continue;
		ull tmp=g[u]-dp[v]*p[siz[v]];
		dfs_g(v,u,tmp);
	}
}
void init(){
	for(int i=1;i<=n;i++){
		st.insert(g[i]);
		vec[i].clear();
	}
	memset(dp,0,sizeof(dp));
	memset(g,0,sizeof(g));
	memset(siz,0,sizeof(siz));
}
int main(){
	Euler_sieve(1299710);
	scanf("%d",&n);
	for(int i=1,x,y;i<n;i++){
		scanf("%d%d",&x,&y);
		vec[x].push_back(y);
		vec[y].push_back(x);
	} 
	dfs_hash(1,0);
	dfs_g(1,0,0);
	init();
	n++;
	for(int i=1,x,y;i<n;i++){
		scanf("%d%d",&x,&y);
		vec[x].push_back(y);
		vec[y].push_back(x);
		In[x]++;In[y]++;
	} 
	dfs_hash(1,0);
	dfs_g(1,0,0);
	for(int i=1;i<=n;i++){
		if(In[i]==1){
			ull res=g[vec[i][0]]-(ull)2;
			if(st.find(res)!=st.end()){
				printf("%d\n",i);
				return 0;
			}
		}
	} 

	return 0;
}

```
