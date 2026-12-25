这题有亿点点难。

在大佬写的题解的指引下，我写了树上启发式合并。

~~不许食用淀粉质~~。

当时条淀粉质调了很久，留下了很大的心理阴影。

刚好听说此算法很~~暴力，好写~~，于是正好~~练练手~~。

这边会讲解一些误区与细节。

## 大概思路 

设 $dp_{i,j}$ 为在 $i$ 的子树中，钱数为 $j$，选择一个点就必选父亲的最大喜爱度。

答案为 $\max dp_{i,m}$。

能~~感性理解~~简单证明这能覆盖所有方案。

那就设 $1$ 为根。

### 一，树上启发式合并

先讲树上启发式合并，就是有些计算需要子树的信息的。

那么我们可以保留最大子树的信息。

其他子树暴力求，可以做到 $O(n\log n)$。

证明同重链剖分。

### 二，树上多重背包优化 

普通的树上多重背包需要分配 $i$ 的子树的钱，与在那些钱里分配给 $i$ 儿子的子树的钱。

时间复杂度 $O(m^2)$。

总共 $O(nm^2)$，直接爆炸。

我们尝试将以上的合并操作变为~~树上启发式合并能解决的~~插入操作。

对于每个所有子树，将它们的 dfs 序跑出来，好解决一点（树化序列）。

设那个点为 $x$。

因为必选父亲，所以考虑沿着 dfs 序倒着枚举。

设 $f_{i,j}$ 为在 $x$ 子树内，一个 dfs 序为 $i$ 的点，到 $x$ 子树内 dfs 序最大的点，分配 $j$ 块钱的总价值。

首先，必选父亲，所以先尝试从其他子树转移。

于是首先对于 $0\le k \le m$，$f_{i,k}=f_{i+size_i,k}$。

$size_i$ 为那个点的子树大小。

如果 $i+size_i$ 或者 $i+1$ 超过了 $x$ 的子树，那么将 $f_{i+size_i}$ 或者 $f_{i+1}$ 全设为 $0$，每次 dp 完清空就可以实现了。

怎么解决必选父亲的问题，那我们让父亲必须选不就行了。（废话）

首先，dfs 序为 $i$ 的与 $i+1$ 的要么是父子，要么是子树结尾与开头。

如果是父子，那么我们不像普通的背包。

我们让父亲如果不选，就不继承 $f_{i+1,j}$ 的遗产。

那就是枚举每种多重背包的策略 $1\le p\le d_k$，去直接从 $f_{i+1,j}$ 转移，而不枚举 $0$。

这样不就好了吗，不选，你儿子的贡献就没了，满足。

对于第二类情况，相当于继承了那个子树呗。

啊，那这不就是正确的吗？

最后，在背包中加入 $x$，从 dfs 序最小的点（一个为 $x$ 的儿子）按原方法转移过来。

这样最后转移到的 $f$ 数组就是 $dp_x$ 这个一维数组的答案。

于是，玩一手单调队列优化，时间复杂度 $O(n^2m)$。（怎么感觉有点像从 EK 优化到 Dinic）

### 三，对二进制优化证伪

先放一放继续~~用树上启发式合并~~优化的念头。

这里有需要注意的点，**不能用二进制优化**。

首先来证明一个东西，二进制优化的拆分，只会计算到那几个拆分数的贡献。

很好证，每个拆分数是直接从上一个 dp 数组转移，而没有继承。

所以不能形成和的匹配，直接没掉。

这就使得贡献没有**可合并性**。

~~你看莫队都能不删除了，要不来一个多重背包不合并吧~~。

如果要使这完成和的匹配这一步，其实也可以，但感觉实现起来很麻烦，还不如直接用单调队列。

### 四，树上启发式合并优化

终于来了，我们想一下，$x$ 的最后一个子树的 $f$ 数组是等于它的 $dp$ 数组的。

哦，我的~~上帝~~天哪！

我们让最后一个子树枚举到重儿子。

那么就可以直接在算 $f$ 数组时排掉枚举重儿子的子树的时间。

那时间复杂度 $O(nm\log n)$。

代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
int head[510],to[1010],nxt[1010],tot;
inline void add(int u,int v){
	to[++tot]=v;
	nxt[tot]=head[u];
	head[u]=tot;
}
int w[510],v[510],d[510];
int siz[510],son[510];
void dfs(int x,int fa){
	siz[x]=1;
	for(int i=head[x];i;i=nxt[i]){
		if(to[i]==fa) continue;
		dfs(to[i],x);
		siz[x]+=siz[to[i]];
		if(siz[son[x]]<siz[to[i]]) son[x]=to[i];
	}
}
int dp[510][4010],f[510][4010],dfn[510],idx;
int e[510],q[4010];
void DP(int l,int r){
	int head,tail;
	for(int i=0;i<=m;i++) f[r+1][i]=dp[e[r+1]][i];//r+1 就是重儿子
	for(int i=r;i>=l;i--){
		int x=e[i];
		for(int j=0;j<=m;j++) f[i][j]=f[i+siz[x]][j];//继承子树 
		int num=d[x];
//		for(int j=1;j<=num;j++) for(int k=m;k>=w[x]*j;k--) f[i][k]=max(f[i][k],f[i+1][k-w[x]*j]+v[x]*j);//暴力
		for(int j=0;j<w[x];j++){//单调队列优化，不多说 
			head=1,tail=0;
			for(int k=j;k<=m;k+=w[x]){
				if(head<=tail && q[head]<k-w[x]*d[x]) head++;
				if(head<=tail) f[i][k]=max(f[i][k],f[i+1][q[head]]+(k-q[head])/w[x]*v[x]);
				while(head<=tail && f[i+1][k]>=f[i+1][q[tail]]+(k-q[tail])/w[x]*v[x]) tail--;
				q[++tail]=k;
			} 
		}
	}
	int i=l-1;//l-1 就是 x 
	int x=e[l-1];
	int num=d[x];//转移 
//	for(int j=1;j<=num;j++) for(int k=m;k>=w[x]*j;k--) f[i][k]=max(f[i][k],f[i+1][k-w[x]*j]+v[x]*j);
	for(int j=0;j<w[x];j++){
		head=1,tail=0;
		for(int k=j;k<=m;k+=w[x]){
			if(head<=tail && q[head]<k-w[x]*d[x]) head++;
			if(head<=tail) f[i][k]=max(f[i][k],f[i+1][q[head]]+(k-q[head])/w[x]*v[x]);
			while(head<=tail && f[i+1][k]>=f[i+1][q[tail]]+(k-q[tail])/w[x]*v[x]) tail--;
			q[++tail]=k;
		} 
	}
	for(int i=0;i<=m;i++) dp[x][i]=f[l-1][i];//统计回来 
}
int ans;
void dfs2(int x,int fa){
	dfn[x]=++idx,e[idx]=x;//计算 dfs 序，与 dfs 序所对应的编号 
	for(int i=head[x];i;i=nxt[i]){//枚举所有轻儿子并计算 
		if(to[i]==fa || to[i]==son[x]) continue;
		dfs2(to[i],x);
	}
	if(son[x]){//不是叶子节点，有重儿子
		dfs2(son[x],x);
		DP(dfn[x]+1,dfn[son[x]]-1);//转移非重儿子的子树内的所有点  
	}
	else for(int i=0;i<=m;++i) dp[x][i]=(i/w[x]<=d[x] ? i/w[x]*v[x] : d[x]*v[x]);//否则计算叶子节点的贡献（简单）
	ans=max(ans,dp[x][m]);//统计答案
}
void solve(){
	ans=0,idx=0;//多测不清空，爆零两行泪 
	memset(head,0,sizeof head);
	memset(to,0,sizeof to);
	memset(nxt,0,sizeof nxt);
	memset(dp,0,sizeof dp);
	memset(f,0,sizeof f);
	memset(son,0,sizeof son);
	tot=0;
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>v[i];
	for(int i=1;i<=n;i++) cin>>w[i];
	for(int i=1;i<=n;i++) cin>>d[i];
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		add(u,v),add(v,u);
	}
	dfs(1,0);//处理子树大小，重儿子等基本信息 
	dfs2(1,0);//开始 dp
	cout<<ans<<"\n";
}
int main() {
	int t;
	cin>>t;
	while(t--) solve();
	return 0;
} 
//1
//5 10
//1 2 3 4 5
//1 3 2 5 4
//5 4 3 2 1
//1 2
//1 3
//2 4
//2 5
```
~~能不用淀粉质，就不用淀粉质，从我做起~~。

## 附录 

### 单调队列优化多重背包

[模板](https://www.luogu.com.cn/problem/P1776)。

虽然此题可以用二进制优化，但是用单调队列也做一下。

首先，先看朴素 01 背包。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
int v[100010],w[100010],d[100010];
int dp[100010],f[100010],q[100010],head,tail;
int main() {
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>v[i]>>w[i]>>d[i];
	for(int i=1;i<=n;i++){
	    for(int j=m;j>=w[i];j--)
	        for(int k=0;k<=d[i] && k*w[i]<=j;k++) dp[j]=max(dp[j],dp[j-k*w[i]]+k*v[i]);
	}
	cout<<dp[m];
	return 0;
}
```
发现，对于每个 $j$ 取模 $w_i$ 的余数相同的数才能转移。

而这又变成一个单调队列优化 dp 的板子题了。

注意单调队列优化 dp 需要从小枚举到大。

所以需要辅助数组。
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
int v[100010],w[100010],d[100010];
int dp[100010],f[100010],q[100010],head,tail;
int main() {
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>v[i]>>w[i]>>d[i];
	for(int i=1;i<=n;i++){
		for(int i=0;i<=m;i++) f[i]=dp[i];//记录到辅助数组里 
		for(int j=0;j<w[i];j++){
			head=1,tail=0;
			for(int k=j;k<=m;k+=w[i]){
				if(head<=tail && q[head]<k-w[i]*d[i]) head++;//滑窗模板 
				if(head<=tail) dp[k]=max(dp[k],f[q[head]]+(k-q[head])/w[i]*v[i]);
				while(head<=tail && f[k]>=f[q[tail]]+(k-q[tail])/w[i]*v[i]) tail--;
				q[++tail]=k;
			} 
		}
	}
	cout<<dp[m];
	return 0;
}
```
因为单调队列优化 dp 除法太多了，所以跑不过二进制优化。

再次贴出二进制优化。
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
int dp[int(4e4)+10];
int v[110],w[110],num[110];
int main() {
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		cin>>v[i]>>w[i]>>num[i];
	for(int i=1;i<=n;i++){
		int d=num[i];
		for(int j=1;j<=d;j<<=1){
			for(int k=m;k>=w[i]*j;k--)
				dp[k]=max(dp[k],dp[k-w[i]*j]+v[i]*j);
			d-=j;
		}
		for(int k=m;k>=w[i]*d;k--)
			dp[k]=max(dp[k],dp[k-w[i]*d]+v[i]*d);
	}
	cout<<dp[m];
	return 0;
}
```

还有一个问题，就是此题中的单调队列优化与上题有什么区别。

区别就是一个记录了原来的 dp 值，一个没有。

这样在没有转移的时候值就为 $0$，才满足题意。

恭喜你，成功完全搞懂了此题。
