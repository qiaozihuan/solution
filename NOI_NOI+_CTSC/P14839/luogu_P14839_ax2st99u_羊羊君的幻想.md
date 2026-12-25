### 前言
* 本题思路来源与官方题解；
* 修正了官方题解的**些许**错误；
* 语言尽量简洁、清晰；
* 欢迎纠错；
* 题解很长，但内容都很好理解，仔细读完后你一定会理解的，加油！

### 题解

**注：下文的「花费」统统表示 $C$ 集合的大小。**

第一步，判无解，很简单，略过。

第二步，肯定对 $C$ 集合进行 dp。

考虑到 $A \cap B$ 中的元素比较特殊，所以只考虑 $A \cap B$ 中的元素。

我们先把 $A \cap B$ 中的元素提取出来，从小到大按编号 $1\sim k$ 排列起来，不妨设为 $p_1,p_2,...,p_k$。

不难发现，$p_1=0$，$p_k=L$。

设 $f_i$ 表示按 $1\sim k$ 的顺序考虑，目前 $C$ 中包含 $p_i$ 的最小花费，容易得到这样一个很经典的 dp 转移方程：

$$
\begin{aligned}
f_i=\min_{1\leq j< i}\{ f_j +w(j,i)\}
\end{aligned}
$$

其中，$w(j,i)$ 表示 $A$、$B$ 集合分别由 $p_j$ 走到 $p_i$ 的最小步数之和。

考虑怎么暴力计算 $w(j,i)$，贪心即可。对于每个 $j$，让它每次尽可能跳到**可到达的**最大的数上，这一定会得到最优的步数。

容易发现，可以 $\mathcal{O}(n^2)$ 预处理出来 $w(j,i)$，于是上述 dp 式子可以 $\mathcal{O}(n^2)$ 实现转移。

第三步，暴力拆解式子。

这个 dp 式子太经典了，对于一些简单的价值函数 $w(j,i)$，我们学过各种方法去优化它们。

但是本题中的价值函数的性质太差了，我们没办法，只能大力拆解 $w(j,i)$，以谋求一些性质，得到：

$$
  w(j,i)=d_A(j,i)+d_B(j,i)-1
$$

设 $d_A(j,i)$ 表示在 $A$ 中由 $p_j$ 到 $p_i$ 的最小步数，$d_B$ 同理。

减 $1$ 是因为 $p_i$ 在 $C$ 中只需出现一次，但我们在 $d_A$ 与 $d_B$ 中算了两遍。

这样依旧没有什么性质，我们需要接着发扬人类智慧，我们拿 $d_A$ 举例，$d_B$ 同理。

对于 $A$ 中的每个数 $i$，找出它最大的可以跳到的点 $nxt_i$，并连一条 $nxt_i\to i$ 的单向边，容易发现这会形成一个以 $L$ 为根的外向树 $T$。

而节点的深度 $dep_i$ 就代表了 $i$ 跳到 $L$ 的最小步数。

**下文默认使用 $i$ 指代 $p_i$**，$j$ **同理**。

在计算 $d_A(j,i)$ 时，显然 $j$ 的深度更大，我们先让 $j$ 向上跳到 $dep_i+1$ 的位置，设该位置的数为 $v$，由于深度不同必然有  $v < i$。

考虑 $v$ 能否跳到 $i$，设 $u$ 表示 $v$ 再向上跳到的值，如果 $i\leq u$，那很明显 $v$ 可以一步跳到 $i$，因为 $i$ 太小被 $u$ 创飞了，$u$ 能从 $v$ 跳到，$i$ 也能从 $v$ 跳到，此时 $d_A(j,i)=dep_j-dep_i$。

::::info[提示]
$j\to u$ 的最小步数等于 $dep_j-dep_u$，这是简单的，因为 $u$ 在 $j\to L$ 的最优路径上。

而又因为，$dep_i=dep_u$，并且 $v$ 可以一步抵达 $i$，则 $j\to i$ 的最小步数就等于 $dep_j-dep_i$。
::::

如果 $i > u$，那 $v$ 无论如何也不能一步抵达 $i$ 了，否则 $u\to v$ 这条边就不会存在了，因为 $u$ 必定会被 $i$ 创飞，这样，我们需要 $v\to u \to i$ 多走一步，$d_A(j,i)=dep_j-dep_i+1$。

那么，得出这个结论：$d_A(j,i)$ 与 $dep_A(j) - dep_A(i)$ 只有 $0$ 或 $1$ 的差量，设这个差量为 $\varepsilon_A(j,i) \in \{0,1\}$。

第四步，经过上述分析，我们得到了一个新的方程：
$$
\begin{aligned}
f_i=\min_{1\leq j< i}\{ f_j +dep_A(j) - dep_A(i)+\varepsilon_A(j,i) +dep_B(j) - dep_B(i)+\varepsilon_B(j,i)-1\}
\end{aligned}
$$

将与  $i$ 有关的挪到左边，得到：

$$
\begin{aligned}
f_i + dep_A(i)+  dep_B(i)=\min_{1\leq j< i}\{ f_j +dep_A(j)+dep_B(j)+\varepsilon_A(j,i) +\varepsilon_B(j,i)-1\}
\end{aligned}
$$

设 $g_i=f_i + dep_A(i)+  dep_B(i)$，有：

$$
\begin{aligned}
g_i=\min_{1\leq j< i}\{ g_j+\varepsilon_A(j,i) +\varepsilon_B(j,i)-1\}
\end{aligned}
$$

容易发现 $g_k=f_k$，所以 $g_k$ 就等于最终的最小花费，只要求出 $g_k$ 就行。

初始值 $g_1=1+dep_A(1)+dep_B(1)$，原因简单不做赘述。

那么到底怎么优化这个转移？

对于每次转移 $j\to i$，发现我们只会把 $g_{j}-1$、$g_j$、$g_{j}+1$ 三者之一贡献给 $g_i$，因为 $\varepsilon_A(j,i) +\varepsilon_B(j,i)-1 \in \{-1,0,1\}$。

不难发现 $g_i$ 也只会取到 $mn-1$、$mn$、$mn+1$ 三者之一。
 
诶？这么一来，似乎**最优决策点**（不了解这个定义请你复习 dp 优化）只跟所有 $g_j$ 的最小值 $mn$ 有关啊。

这太对了....吗？

::::info[提示]
如果所有的 $g_j =mn$ 对 $g_i$ 的贡献**全部**取到 $mn+1$，但假如存在一个决策点 $g_k= mn+1$，它的贡献可以取到 $g_k-1=mn$，那么这是明显更优的，所以我们不仅要考虑所有 $g_j=mn$ 的决策点，也要考虑 $g_j=mn+1$ 的决策点。
::::

那么我们现在先拎出所有 $g_j=mn$ 的 $j$，并放在一起。再拎出所有 $g_j=mn+1$ 的 $j$ 放在一起，最优决策点一定从这两堆数里选出来。

上文已经提到，$g_i$ 只可能是 $mn-1$、$mn$、$mn+1$。

那就可以分情况讨论啦：

- 若 $g_i=mn-1$，则必定是在 $g_j=mn$ 的一堆数里**找出**了一个 $j$ 满足 $\varepsilon_A(j,i) +\varepsilon_B(j,i)=0$，仅此一种情况。

- 若 $g_i=mn$，则要么是在 $g_j=mn$ 的一堆数里**找出**了一个 $j$ 满足 $\varepsilon_A(j,i) +\varepsilon_B(j,i)=1$；要么是在 $g_j=mn+1$ 的一堆数里**找出**了一个 $j$ 满足 $\varepsilon_A(j,i) +\varepsilon_B(j,i)=0$。

- 不满足以上情况的统统都是 $g_i=mn+1$。

现在还有一个问题，怎么快速判断所有拎出来的 $j$ 的 $\varepsilon_A(j,i) +\varepsilon_B(j,i)$ 呢？

第五步，分析 $\varepsilon$ 的性质。

其实，我们现在不难发现，求 $\varepsilon(j,i)$ 就是判断 $u$ 大于等于 $i$ 还是小于 $i$，如果是前者，那么 $\varepsilon=0$，反之 $\varepsilon=1$。

$u$ 的定义上文已经说过。

依旧是按照上述的建树原则，我们可以得到 $T_A$ 和 $T_B$ 两棵树，**按照从小到大**遍历儿子的原则，遍历整棵树，得到 $dfn$ 序 $dfn_A$ 与 $dfn_B$。

假设在 $T_A$ 这棵树上，$u$ 大于等于 $i$，那么它一定**不先于 $i$ 遍历到**，得到 $dfn_A(u)\geq dfn_A(i)$。

::::info[提示]
由于 $u\geq i$，所以只要 $i$ 和 $u$ 向上跳相等的距离，最终跳到的值 $i$ 无论如何也无法超过 $u$。

而又因为先遍历较小的儿子的原则，$i$ 一定不晚于 $u$ 被遍历，当然 $i$ 可能和 $u$ 是一个点。
::::

又因为 $dfn_A(j)\geq dfn_A(u)$，传递性得到 $dfn_A(j)\geq dfn_A(i)$。

反之，如果 $u$ 小于 $i$，类似的分析可以得到 $dfn_A(j)< dfn_A(i)$。

那么很简单了，$\varepsilon_A(j,i)=[dfn_A(j)<  dfn_A(i)]$，则 $\varepsilon_B(j,i)$ 也是同理的。

第六步，结束。

其实，我们现在只需要按顺序分别**判断**三种情况能否满足条件即可。

举个例子，怎么判断 $mn-1$ 这个答案可以贡献给 $g_i$ 呢？

其实就是看所有 $g_j=mn$ 的 $j$ 中，是否存在满足 $dfn_A(j)>dfn_A(i)$ 且 $dfn_B(j)>dfn_B(i)$ 即可。

如果找到了，$g_i=mn-1$ 就成了新的最小值，而 $mn$ 成了这个新的最小值加 $1$，并且 $mn+1$ 被踢走了。

当然，判断 $mn$ 是否可行也是同理的，根据 $\varepsilon_A(j,i)+\varepsilon_B(j,i)$ 取值反推即可。

这两种都不行直接 $g_i\gets mn+1$。

我们考虑维护两棵线段树，分别用于存两类拎出来的 $j$，一类是 $g_j=mn$，另一类是 $g_{j}=mn+1$，线段树的下标代表 $dfn_A(j)$，把值存为 $dfn_B(j)$。

举个例子，想要找有没有「满足 $dfn_A(j)>dfn_A(i)$ 且 $dfn_B(j)>dfn_B(i)$」的 $j$，只需要查询 $dfn_A(i)\sim n$ 的最大值是否大于 $dfn_B(i)$ 即可。

其实发现，这就是在对二维偏序进行降维操作。用线段树的下标降掉了 $dfn_A$ 这一维，用取最大值降掉了 $dfn_B$ 这一维。

当然，每扫完一个点 $i$，都要及时更新，具体可以结合代码主函数部分理解。

::::success[Code]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ls id<<1
#define rs id<<1|1
using namespace std;
const int N=1e6+10;
int n,m;
ll a,b,mL,A[N],B[N]; 
int nxta[N],nxtb[N];
int k,idA[N],idB[N];
vector<int> gA[N],gB[N];
int depA[N],depB[N];
int dfnA[N],dfnB[N],cnt;
void dfs(int u,vector<int> g[],int *dep,int *dfn){
	dfn[u]=++cnt;
	sort(g[u].begin(),g[u].end()); 
	for(auto v:g[u]){
		dep[v]=dep[u]+1;
		dfs(v,g,dep,dfn);		
	}
}
void getnxt(int l,ll lim,ll *x,vector<int> *g){
	int R=l;
	for(int i=l-1;i>=1;i--){
		while(x[i]+lim<x[R]) R--;
		g[R].push_back(i);
	}
}


int g[N];
void init(){
	int l=1,r=1;
	while(l!=n+1&&r!=m+1){
		if(A[l]==B[r]){
			idA[++k]=l;
			idB[k]=r;
		}
		if(A[l]<B[r]) l++;
		else r++;
	}
	getnxt(n,a,A,gA);
	getnxt(m,b,B,gB);
}
struct Seg{
	int mx[N<<2];
	void clear(int id,int l,int r){
		if(mx[id]==0) return;
		mx[id]=0;
		
		if(l==r) return;
		int mid=(l+r)>>1;
		
		clear(ls,l,mid);
		clear(rs,mid+1,r);
	}
	void modify(int id,int l,int r,int x,int k){
		if(l==r) {
			mx[id]=k;
			return;
		}
		int mid=(l+r)>>1;
		if(x<=mid) modify(ls,l,mid,x,k);
		else modify(rs,mid+1,r,x,k);
		mx[id]=max(mx[ls],mx[rs]);
	}
	int query(int id,int l,int r,int L,int R){
		if(l>=L&&r<=R) return mx[id];
		int mid=(l+r)>>1;
		int ret=0;
		if(L<=mid) ret=max(ret,query(ls,l,mid,L,R));
		if(R>mid) ret=max(ret,query(rs,mid+1,r,L,R));
		
		return ret; 
	}
}t[2];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>mL>>a>>b;
	for(int i=1;i<=n;i++)cin>>A[i];
	for(int i=1;i<=m;i++) cin>>B[i];
	
	for(int i=1;i<n;i++) if(A[i]+a<A[i+1]) cout<<-1,exit(0);
	for(int i=1;i<m;i++) if(B[i]+b<B[i+1]) cout<<-1,exit(0);
	
	init();

	dfs(n,gA,depA,dfnA);
	cnt=0;
	dfs(m,gB,depB,dfnB);
	g[1]=1+depA[1]+depB[1];
	int mn=g[1];
	bool op=1;
	t[op].modify(1,1,n,dfnA[idA[1]],dfnB[idB[1]]);

	for(int i=2;i<=k;i++){
		//请重点研究这一部分 
		if(t[op].query(1,1,n,dfnA[idA[i]],n)>dfnB[idB[i]]){
			mn--;
			g[i]=mn;
			op^=1;
			t[op].clear(1,1,n);
			t[op].modify(1,1,n,dfnA[idA[i]],dfnB[idB[i]]);		
		}else if(t[op^1].query(1,1,n,dfnA[idA[i]],n)>dfnB[idB[i]]||t[op].mx[1]>dfnB[idB[i]]||t[op].query(1,1,n,dfnA[idA[i]],n)){
			g[i]=mn;
			t[op].modify(1,1,n,dfnA[idA[i]],dfnB[idB[i]]);
		}else{
			g[i]=mn+1;
			t[op^1].modify(1,1,n,dfnA[idA[i]],dfnB[idB[i]]);
		}
	
	}	
	cout<<g[k];
return 0;
}

```
::::
