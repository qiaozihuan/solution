## [P6803	\[CEOI2020\] 星际迷航](https://www.luogu.com.cn/problem/P6803)

来自 [动态规划题单](https://www.cnblogs.com/FloatingLife/p/18396056)。

当 $D=0$ 时，我们思考怎么求出舰长是否必胜：\
因为我们只能从 $1$ 出发，所以如果我们以 $1$ 为根，我们肯定只能一直往下走。\
所以可以树形 DP，设 $p_i$ 表示 $i$ 点是否为先手必胜点 (下面简称为必胜点，必败点同理)。\
根据 SG 函数的相关知识 $p_i=mex_{j \in son(i)}$。\
最后就是看 $p_1$ 是否为 `true`。

当 $D=1$ 时：\
我们需要把第二棵树的一个点 $y$ 接到第一棵树的一个点 $x$ 下，所以如果我们选择走 $(x,y)$ 这条星门，那么走到第二棵树后就是以 $y$ 为根了，所以我们还需要求出以每一个点为根时，$p$ 数组的情况，我们先假设我们做 $n$ 次树形 DP $O(n^2)$ 地来求。\
下面将以 $p_{rt,i}$ 表示以 $rt$ 为根时，$i$ 是否为必胜点 (只有一棵树，即 $D=0$)。\
还是考虑树形 DP，设 $g_i$ 表示在 $D=1$ 时，以 $1$ 为根，将第二棵树的一个点 $y$ 拉过来当做 $i$ 子树内一个点的儿子，使 $i$ 成为必胜点（$i$ 可以原来就是必胜点）的方案数。\
首先如果 $y$ 是一个必胜点，即 $p_{y,y}=true$，那么把它接过来没有任何影响，所以我们在 $dp$ 状态中认为 $y$ 是一个必败点。(这里 $y$ 假设给定，即计算方案数时不需要考虑 $y$ 到底是第二棵树的哪个点)。\
下面除了 $y$ 节点，节点均指在原树中的 (即第一棵树)。

1. 如果 $i$ 原来有 $\ge 2$ 个子节点 $j$ 是必败点：\
   那么把 $y$ 接过来不会有任何影响，因为 $y$ 至多改变一个儿子的状态，$g_i=size_i$。
2. 如果 $i$ 原来有 $1$ 个儿子 $j$ 是必败点：\
   (1) 那么我要么不把 $y$ 接在 $j$ 的子树里，让他还是必败点，方案数 $=size_i-size_j$。\
   (2) 要么把 $y$ 接在 $j$ 的子树里，但是要使 $j$ 还是必败点，方案数 $=size_j-g_j$。\
   综上 $g_i=size_i-g_j$。
3. 如果 $i$ 原来一个儿子都不是必败点：\
   那么我要使得让他的一个儿子变成必败点，$g_i=1 + \sum (size_j - g_j) = size_i - \sum g_j$（最开始 $+1$ 是因为可以直接接在 $i$ 下面）。

如果设 $s_1$ 表示 $p_{y,y}=true$ 的 $y$ 的数量，$s_0$ 表示 $p_{y,y}=false$ 的 $y$ 的数量，那么有：\
$ans = n\times s_1 \times p_{1,1} + g_1\times s_0$。\
意思是，如果以 $1$ 为根时，$1$ 点是必胜点（即 $p_{1,1}=true$），那么第二棵树里 $s_1$ 中的点可以随便连，否则不能连。而 $s_0$ 中的点只能连在可以使 $1$ 点成为必胜点的那 $g_1$ 个点中。

**再次提醒**：$p_{rt,i},s_0,s_1$ 这些量都只是针对原树而言，并没有其他树连进来；$g$ 只考虑的是 $D=1$ 的情况。\
时间复杂度 $O(n^2)$。

在下面的讨论中由于我们只用到了每一个 $p_{rt,rt}$，所以将以 $p_{rt}$ 代替 $p_{rt,rt}$。

当 $D>1$ 时：\
直觉告诉我们肯定是从后往前 DP，设 $f_{i,0}$ 表示遍历到第 $i$ 棵树，从第 $i$ 棵树中选出一个必败点连向第 $i-1$ 棵树（**具体连第 $i-1$ 棵树的哪个点未定**）的方案数。\
$f_{i,1}$ 则是选出一个必胜点连向第 $i-1$ 棵树。\
由于我们每一次仅仅只需要挑出一个必胜点或必败点，这意味着我们需要求出以每一个 $x$ 为根时，$g_x$ 的值，因此下面的讨论将以 $g_x$ 表示以 $x$ 为根时，$g_x$ 的值，而不是以 $1$ 为根。\
我们还是先暴力地做 $n$ 次树形 DP 来得到这个东西。

1. 如果第 $i+1$ 棵树向第 $i$ 棵树连进来的是必胜点，那么相当于没有连，所以从第 $i$ 棵树选出一个必败点的方案为 $s_0$，选出一个必胜点的方案为 $s_1$，所以：\
   $f_{i+1,1}\times n\times s_0 \to f_{i,0}$\
   $f_{i+1,1}\times n\times s_1 \to f_{i,1}$\
   因为我们的 dp 状态里规定了：**具体连第 $i-1$ 棵树的哪个点未定**，所以第 $i+1$ 棵树先随便连一个点，再从那 $s_0/s_1$ 个点中选出一个点连向 $i-1$。
2. 如果第 $i+1$ 棵树向第 $i$ 棵树连进来的是必败点，那让一个点 $x$ 成为必胜点的方案有 $g_x$ 种，成为必败点的方案有 $n-g_x$ 种，所以：\
   $f_{i+1,0}\times \sum g_x \to f_{i,1}$\
   $f_{i+1,0}\times \sum (n-g_{x}) \to f_{i,0}$

综上，得到转移方程：\
$f_{i,0}=f_{i+1,1}\times n\times s_0 + f_{i+1,0}\times \sum(n-g_x)$\
$f_{i,1}=f_{i+1,1}\times n\times s_1 + f_{i+1,0}\times \sum g_x$\
容易预处理出，$sum_1=\sum g_x,sum_0=\sum (n-g_x) = n^2 - sum_1$，所以转移是 $O(1)$ 的。\
边界：$f_{D,0}=s_0,f_{D,1}=s_1$。\
答案：$ans = n \times f_{1,1}\times p_1 + f_{1,0}\times g_1$。\
时间复杂度 $O(n^2+D)$。

设计完状态就是一些关于优化的套路了，我们来看要优化什么：

1. 求 $p_x$。
2. 求 $g_x$。
3. 求 $f_{i,0/1}$。

$1,2$ 直接换根 DP：\
设 $up_i$ 表示以 $fa_i$ 为根时，去掉 $i$ 这棵子树，$p_{fa_i}$ 的值。\
$h_i$ 表示以 $fa_i$ 为根时，去掉 $i$ 这棵子树，$g_{fa_i}$ 的值。\
那么就可以用 $i$ 号节点儿子的 $p$ 和 $up_i$ 更新 $p_i$，儿子的 $g_i$ 和 $h_i$ 更新 $g_i$，更新方法类似。\
那怎么求 $up$ 和 $h$ 呢？\
会发现 $up_i$ 只需要用 $up_{fa_i}$ 和 $p_u$ ( $u$ 是除了 $i$ 以外 $fa_i$ 的儿子) 类似更新。\
$h_i$ 只需要用 $h_{fa_i}$ 和 $g_u$ ( $u$ 是除了 $i$ 以外 $fa_i$ 的儿子) 类似更新即可。

再来看 $3$ 的转移：\
$f_{i,0}=f_{i+1,1}\times n\times s_0 + f_{i+1,0}\times sum_0$。\
$f_{i,1}=f_{i+1,1}\times n\times s_1 + f_{i+1,0}\times sum_1$。\
这就非常的矩阵快速幂，因为只跟上一层的状态和 $n,s_0,sum_0,s_1,sum_1$ 有关。\
转移矩阵就不写了，手推即可。

DP 好题！点赞。

时间复杂度：$O(n + \log D)$。

## code

```
#include<bits/stdc++.h>
#define int long long 
using namespace std;
const int N=1e5+5,mod=1e9+7;
inline int read(){
    int w = 1, s = 0;
    char c = getchar();
    for (; c < '0' || c > '9'; w *= (c == '-') ? -1 : 1, c = getchar());
    for (; c >= '0' && c <= '9'; s = 10 * s + (c - '0'), c = getchar());
    return s * w;
}
int n,D;
int tot,head[N],to[N<<1],Next[N<<1]; 
void add(int u,int v){
	to[++tot]=v,Next[tot]=head[u],head[u]=tot;
}

int Size[N],fa[N],p[N],g[N]; 
vector<int> son[N];
vector<int> V[N];   //V[u] 保存满足 v 是 u 的儿子，且 p[v]=0 的 v
int Sumg[N];  //保存儿子的 g 的和 
void dfs1(int u,int Fa){
	fa[u]=Fa;
	Size[u]=1;
	p[u]=0;
	int cnt=0,failson=0,sumg=0;
	for(int i=head[u];i;i=Next[i]){
		int v=to[i];
		if(v==fa[u]) continue;
		son[u].push_back(v);
		dfs1(v,u);
		Size[u]+=Size[v];
		if(p[v]==0) p[u]=1,cnt++,failson=v,V[u].push_back(v);
		(sumg+=g[v])%=mod;
	}
	Sumg[u]=sumg;
	if(cnt>=2) g[u]=Size[u];
	else if(cnt==1) g[u]=(Size[u]-g[failson]+mod)%mod;
	else g[u]=(Size[u]-sumg+mod)%mod;
}

int up[N],h[N];
void dfs2(int u){//在计算 up 和 h 时不能每一次都遍历兄弟，不然碰到菊花就假了 
	if(fa[u]){
		up[u]=0;
		int cnt=0,failson_g=0,sumg=0;
		cnt=V[fa[u]].size();
		for(int v:V[fa[u]])   //这里遍历兄弟至多只遍历2个 
			if(v!=u){
				failson_g=g[v];
				break;
			} 
		sumg=(Sumg[fa[u]]-g[u]+mod)%mod;
		if(p[u]==0) cnt--;
		
		if(fa[fa[u]]){
			if(up[fa[u]]==0) cnt++,failson_g=h[fa[u]];
			(sumg+=h[fa[u]])%=mod;
		}
		
		if(cnt) up[u]=1;
		if(cnt>=2) h[u]=n-Size[u];  //注意此时整棵树的大小要减去 Size[u] 
		else if(cnt==1) h[u]=(n-Size[u]-failson_g+mod+mod)%mod;
		else h[u]=(n-Size[u]-sumg+mod+mod)%mod;		
	}
	
	for(int i=head[u];i;i=Next[i]){
		int v=to[i];
		if(v==fa[u]) continue;
		dfs2(v);
	}
} 

int s0,s1,sum0,sum1;
void dfs3(int u){   //更新 p 和 g 
	p[u]=0;
	int cnt=0,failson_g=0,sumg=0;
	for(int v:son[u]){
		if(p[v]==0) p[u]=1,cnt++,failson_g=g[v];
		(sumg+=g[v])%=mod;
	}
	if(fa[u]){
		if(up[u]==0) p[u]=1,cnt++,failson_g=h[u];
		(sumg+=h[u])%=mod;
	}
	if(cnt>=2) g[u]=n;
	else if(cnt==1) g[u]=(n-failson_g+mod)%mod;
	else g[u]=(n-sumg+mod)%mod;
	
	if(p[u]==0) s0++;
	else s1++;
	(sum1+=g[u])%=mod,(sum0+=(n-g[u]+mod)%mod)%=mod;

	for(int i=head[u];i;i=Next[i]){
		int v=to[i];
		if(v==fa[u]) continue;
		dfs3(v);
	}
}

struct Matrix{
	int a[2][2];
	int n,m;
	void Init(){
		memset(a,0,sizeof a);
	}
}F,A;
Matrix operator * (const Matrix &A,const Matrix &B){
	Matrix C;
	C.Init();
	C.n=A.n,C.m=B.m;
	for(int k=0;k<=A.m;k++){
		for(int i=0;i<=C.n;i++){
			for(int j=0;j<=C.m;j++){
				(C.a[i][j]+=A.a[i][k]*B.a[k][j]%mod)%=mod;
			}
		}
	}
	return C;
}
Matrix Quick_power(Matrix A,int b){
	Matrix Ans;
	Ans.n=1,Ans.m=1;
	for(int i=0;i<=Ans.n;i++){    //单位矩阵 
		for(int j=0;j<=Ans.m;j++){
			if(i==j) Ans.a[i][j]=1;
			else Ans.a[i][j]=0;
		}
	}
	while(b){
		if(b&1) Ans=Ans*A;
		b>>=1,A=A*A;
	} 
	return Ans;
}
signed main(){
//	freopen("ball.in","r",stdin);
//	freopen("ball.out","w",stdout);
	n=read(),D=read();
	for(int i=1;i<n;i++){
		int u=read(),v=read();
		add(u,v),add(v,u);
	}
    
    dfs1(1,0);
    dfs2(1);
    dfs3(1);
    
    F.n=0,F.m=1;
    F.a[0][0]=s0,F.a[0][1]=s1;
    A.n=1,A.m=1;
    A.a[0][0]=sum0;
    A.a[0][1]=sum1;
    A.a[1][0]=s0*n%mod;
    A.a[1][1]=s1*n%mod;
    F=F*Quick_power(A,D-1);
    
	printf("%lld\n", (F.a[0][1]*n%mod*p[1]+F.a[0][0]*g[1]%mod)%mod );
	return 0;
}
```
