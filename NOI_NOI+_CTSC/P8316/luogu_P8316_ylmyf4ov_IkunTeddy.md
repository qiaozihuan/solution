# 题目分析

首先，这是一个第 $k$ 大问题，又因为这个 $k$ 较小，所以我们优先考虑 k 路归并。

现在就该考虑，该记录什么进行归并。所以我们就该考虑答案的后效性，这样才能记录出所有答案进行 k 路归并。

通过阅读题目，我们可以很容易的得出答案有且只有两个后效性：

1. 最大素因子
2. 素因子个数

因为素因子是 $O(\log{N})$ 级别，而最大素因子最大为 $397$，所以我们可以考虑将所有后效性记录下来。

所以，我们设 $prime_i$ 为满足题目条件的第 $i$ 小的素数，$f_{i,j}$ 表示最大素因子为 $prime_i$ 且素因子个数为 $j$ 的满足条件的**元素集合**，$P$ 为所有满足题目素数的个数，这里 $P=78$。

这个集合明显可以递推，朴素方程也很简单。

$f_{i,j}= \bigcup\limits_{p=1}^{i-1} \bigcup\limits_{q=1}^{j-1} \{x \times {prime_{i}}^{j-q}\mid x \in f_{p,q} \}$。

我们就需要找一个数据结构支持：

1. 找最大，次大（k 路归并时要用到）。

2. 全局乘（递推时要用）。

3. 快速合并（递推时要用）。

第一个条件明显需要用到堆来维护，而第二个条件直接打懒标记，第三个条件考虑可并堆，而我们又要查询任意集合的值，所以需要保留任意版本，所以我们只能选择**可持久化左偏树**。

现在就是分析时间与空间了。总时间复杂度是 $O({\log{N}}^3 \times P^2)$，这是能就接受的。总空间复杂度也是 $O({\log{N}}^3 \times P^2)$。很明显不能接受，原因是因为合并次数太多了，所以我们考虑优化转移方程的枚举次数。

我们可以发现，其实没有必要枚举枚举 $q$ 这一维，所以考虑优化掉，然后我们可以得到：

$f_{i,j}=\bigcup\limits_{p=1}^{i}\{x \times prime_{i}\mid x \in f_{p,j-1} \}$。

这样，时间复杂度是 $O({\log{N}}^2 \times P^2)$，空间复杂度也是 $O({\log{N}}^2 \times P^2)$。这也开不下，继续优化。

这个方程显然是个前缀集合并，所以我们设 $g_{i,j}=\bigcup\limits_{p=1}^{i}f_{p,j}$。那么就可以得到：

$f_{i,j}=\{x \times prime_{i}\mid x \in g_{i,j-1} \}$。

这样，时间复杂度是 $O({\log{N}}^2 \times P)$，空间复杂度是 $O({\log{N}}^2 \times P)$。

哇，终于优化完了！

接下来就是基础的 k 路归并了。

总时间复杂度 $O({\log{N}}^2 \times P+k\log{N})$。

# Code

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int maxn=2e5+10;
const int Log=40+10;
const int P=80+10;
ll n;
int k;
int cnt=78,prime[P]={0,2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97,101,103,107,109,113,127,131,137,139,149,151,157,163,167,173,179,181,191,193,197,199,211,223,227,229,233,239,241,251,257,263,269,271,277,281,283,293,307,311,313,317,331,337,347,349,353,359,367,373,379,383,389,397};
int vis[P][Log];
int f[P][Log]; //最大质因子为prime[i]的集合，质因子数为j(在这里只用记录这棵左偏树的根)
int g[P][Log]; //前缀f[1~i][j];
// 
struct node{
	int ls,rs;
	ll val;
	int dist;
	ll tag;
}tree[6000000+10];
int nodecnt;
int newnode(ll val){
	int v=++nodecnt;
	tree[v].ls=tree[v].rs=0;
	tree[v].val=val;
	tree[v].dist=1;
	tree[v].tag=1;
	return v;
}
int copynode(int p){
	int v=++nodecnt;
	tree[v]=tree[p];
	return v;
}
int mul(int v,ll k){
	if(!v)return 0;
	v=copynode(v);
	tree[v].tag*=k;
	tree[v].val*=k;
	return v;
}
void pushdown(int v){
	if(tree[v].tag==1)return ;
	tree[v].ls=mul(tree[v].ls,tree[v].tag);
	tree[v].rs=mul(tree[v].rs,tree[v].tag);
	tree[v].tag=1;
}
int merge(int x,int y){
	if(!x||!y)return x|y;
	if(tree[y].val>tree[x].val)swap(x,y);
	x=copynode(x);
	pushdown(x);
	tree[x].rs=merge(tree[x].rs,y);
	if(tree[tree[x].ls].dist<tree[tree[x].rs].dist)swap(tree[x].ls,tree[x].rs);
	tree[x].dist=tree[tree[x].rs].dist+1;
	return x;
}
//
struct Queue{
	ll val;
	int p;
	bool operator < (const Queue &it)const{
		return val<it.val;
	}
};
priority_queue<Queue>que;
signed main(){
	cin>>n>>k;
	for(int i=1;i<=cnt;i++){
		ll s=1;
		for(int j=1;;j++){
			if(n/s<prime[i]){break ;}
			vis[i][j]=1;
			s=s*prime[i];
		}
	}
	for(int i=1;i<=cnt;i++){
		int rt=newnode(prime[i]);
		f[i][1]=rt;
		g[i][1]=merge(g[i-1][1],f[i][1]);
	}
	for(int j=1;j<=37;j++){
		for(int i=1;vis[i][j];i++){
			int rt=mul(g[i][j-1],prime[i]);
			f[i][j]=merge(f[i][j],rt);
			g[i][j]=merge(g[i-1][j],f[i][j]);
			que.push({tree[f[i][j]].val,f[i][j]});
		}
	}
	while(k--){
		Queue x=que.top();
		que.pop();
		if(!k){
			cout<<x.val<<'\n';
			break ;
		}
		pushdown(x.p);
		if(tree[x.p].ls) que.push({tree[tree[x.p].ls].val,tree[x.p].ls});
		if(tree[x.p].rs)que.push({tree[tree[x.p].rs].val,tree[x.p].rs});
	}
	
	return 0;
}
```
