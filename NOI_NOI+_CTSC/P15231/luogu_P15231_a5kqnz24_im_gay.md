感谢团内金钩成员（包括但不限于[这位](https://www.luogu.com.cn/user/370618)、[这位](https://www.luogu.com.cn/user/310142)）给出的启发性思路。

还有这题是 NP-hard 的，欢迎乱搞过的人分享做法。

必经点树是假做法，望周知。

阅读本文后可以做一下[加强版](https://www.luogu.com.cn/problem/U658597)。

---

首先 $\mathcal O((n+m)2^k)$ dp 是好写的。

设 $f_{i,S}$ 表示当前在点 $i$，并且经过了 $S$ 状态的陷阱，是否可达。发现：

> 我们将出现在陷阱中的点叫做**关键点**。
>
> 只要知道了关键点的可达性，我们便可 $\mathcal O(n+m)$ dfs 出全局答案。

这就启发我们建出关键点之间的**虚图**。建图是 $\mathcal O(n+m)$ 的。

这样我们成功把时间复杂度优化到了 $\mathcal O\left(n+m+\dfrac{k^22^k}{w}\right)$，但是这道题卡空间，而该做法空间复杂度比较大，所以会挂一些。deepseek 提供的该做法代码只通过了 35 分。

---

考虑一个理论更优的做法，即**容斥**。

我们每次枚举一个陷阱集合 $S$ 的子集 $S'$，设它包含的关键点集合为 $N_{S'}$。问题转化为求出**有多少条路径，经过了 $N_{S'}$ 中所有点**。

> 一个路径 $T$ 合法当且仅当下式为 $1$：
>
> $$\begin{aligned} \prod\limits_{i=1}^k [p_i(T)] &= \prod\limits_{i=1}^k \left(1-[q_i(T)]\right) \\&= \sum\limits_{S \in [k]} (-1)^{|S|} \prod\limits_{i \in S} [q_i(T)] \end{aligned}$$
>
> 其中 $p_i(T)$ 表示路径 $T$“至多经过 $(x_i,y_i)$ 中一个”，则 $q_i(T)$ 表示路径 $T$“经过 $(x_i,y_i)$ 中两个”。
>
> 我们如果要对合法路径计数，则有
>
> $$\sum_T\prod\limits_{i=1}^k [p_i(T)] = \sum\limits_{S \in [k]} (-1)^{|S|} \sum_T\prod\limits_{i \in S} [q_i(T)] $$
>
> 我们对于每个子集 $S'$ 求出 $\sum\limits_T\prod\limits_{i \in S'} [q_i(T)]$，也就是经过 $N_{S'}$ 中所有点的路径数，再累加贡献即可。

具体实现可以**任意**挑一个 $N_S$ 内点的拓扑序。由于 DAG 的性质，所以如果存在一条路径能经过 $N_{S'}$ 中所有点，那么这些点在**所有可能的拓扑序**中相对顺序唯一。我们把 $N_{S'}$ 按拓扑序排序，将相邻两项的路径数乘起来即可。

求出答案后，我们把路径数乘上容斥系数 $(-1)^{|S|}$，累加到 $N_{S'}$ 拓扑序最后的那个点上即可。

但这个子集 $S'$ 可能不止对拓扑序最后这一个点有贡献，所以在容斥的最后需要 $\mathcal O(k^2)$ 试图转移到其余点。如果放到容斥循环里面复杂度就更高了。

---

这样复杂度是 $\mathcal O(n+m+k^3+k2^k)$。中间 $k^3$ 项源于统计**虚图**上任两点之间路径数。这个（统计路径数）如果在原图上做会退化到 $\mathcal O\left(k(n+m)\right)$。

---

沿用 [CSP-S 2025 T2](https://www.luogu.com.cn/problem/P14362)（其实这道题是在 CSP-S 2025 之前出的/kel）的思路。我们设 $f(S')$ 为枚举“必须经过 $S'$ 中所有点”时的路径数。则可以有

$$f(S) \gets f(S') + \text{cost}(S \setminus S')$$

具体令 $S'$ 为 `S-lowbit(S)` 即可。添加一个陷阱点对怎么处理呢？拆分成插入两个点。

比如，原来的拓扑序是

$$\cdots \to x \to z \to \cdots$$

我们要插入一个点 $y$，若它的拓扑序在 $x,z$ 之间：

$$\cdots \to x \to y \to z \to \cdots$$

我们除以 `f[x][z]` 再乘上 `f[x][y]*f[y][z]` 即可。其中 `f[*][*]` 即为两点间路径数，求解是一个 $\mathcal O(k^3)$ 的 dp 过程。

这样，只需要维护 $N_{S'}$ 的二进制掩码即可做到用位操作 $\mathcal O(1)$ 求前驱、后继。理论时间复杂度 $\mathcal O(n+m+k^3+2^k)$。

---

::::info[关于代码实现]

建虚图的好处就是不用开 `__int128` 或哈希，因为路径很少，卡满也就大概在 $\mathcal O(2^{2k})$。但是我们不能全开 `long long`，不然时间会很爆炸。

位运算部分也很难实现（即 `void upd()` 部分），我的代码采用了循环移位等操作。注意求 `lowbit` 的位数时，可采用 `__builtin_ctzll()` 进行。

建虚图部分采用二进制掩码做到线性，当然你写 $\mathcal O(k(n+m))$ 也没人拦你。

另外这道题注意到卡空间。但是对于我们的做法，可以只存 `lowbit` 相同的 $S'$ 中最后一个。

> 其实不是故意想卡空间的。但是 $\mathcal O(2^k)$ 空间确实开不下。~~另外可以顺便卡掉 bitset~~

容斥的话，除法优化还是要有的。

不好意思卡常，所以开了 1.5s。其实应该开 0.8s 以内的。

:::success[参考实现（即 std）]

最慢点用时 400ms+。

```cpp
#include<bits/stdc++.h>
#include<fcntl.h>
#include<sys/mman.h>
#include<sys/stat.h>
#include<unistd.h>
using namespace std;
typedef unsigned __int128 i128;
typedef unsigned long long ll;

const int N=300005,M=500005,K=27,K2=55;
int n,m,k,k2,tot,Ans,a[M],b[M],deg[N],G[M],x[K],y[K],key[K2],pos[N],d[N],idx[N],tp[N],lw[K2];
bool tag[N],final[N],vec[N];
char*pc;
ll dp[K2],f[K2][K2],kf[K2][K2],g[K2],ans[K2],pw[K2],pre[N],nd[K2];
i128 ml[K2][K2];
vector<int>adj[K2];

static inline int L(ll x){return !x?-1:__builtin_ctzll(x)+1;}
static inline ll hb(ll x){return !x?0:1ll<<(63-__builtin_clzll(x));}
bool cmp(int x,int y){return tp[x]<tp[y];}
static inline ll qp(ll x,ll b){ll R=1;for(;b;b>>=1,x*=x)if(b&1)R*=x;return R;}

void toposort(){
	queue<int>q;
	for(int i=1;i<=n;++i)if(!d[i])q.push(i);
	while(!q.empty()){
		int now=q.front();q.pop();
		idx[++tot]=now,tp[now]=tot;
		for(int i=deg[now];i<deg[now+1];++i)
            if(!(--d[G[i]]))q.push(G[i]);
	}
    sort(key+1,key+k2+1,cmp);
	for(int i=1;i<=k2;++i)pos[ key[i] ]=i;
	for(int kx=1;kx<=tot;++kx){
		int i=idx[kx];
		for(int p=deg[i];p<deg[i+1];++p){
			int v=G[p];
            if(tag[i])pre[v]|=pw[pos[i]-1];
			else pre[v]|=pre[i];
        }
		if(tag[i])for(;pre[i];pre[i]-=pre[i]&-pre[i])
            adj[L(pre[i])].push_back(pos[i]);
	}
	for(int i=1;i<=k2;++i){
		f[i][i]=1;
		for(int v:adj[i])
			for(int j=1;j<=i;++j)
				f[j][v]+=f[j][i];
	}
    for(int i=1;i<=k2;i++)
        for(int j=1;j<=k2;j++)if(f[i][j]>1){
            kf[i][j]=128-__builtin_clzll(f[i][j]-1);
            ml[i][j]=(((i128)1<<kf[i][j]))/f[i][j]+1;
        }
}

static inline void upd(int S){
	int L_S=L(S),L_S1=L(S-(S&-S));
	if(L_S1==-1)L_S1=0;
	int Sx=pos[ x[L_S] ]-1,Sy=pos[ y[L_S] ]-1;
	nd[L_S]=nd[L_S1]|pw[Sx]|pw[Sy];
	dp[L_S]=dp[L_S1];
	if(Sx>Sy)swap(Sx,Sy);
	int su_Sx=L((nd[L_S1]>>Sx)<<Sx),su_Sy=L((nd[L_S1]>>Sy)<<Sy);
	++Sx,++Sy;lw[L_S]=max(lw[L_S1],max(Sx,Sy));
	int pr_Sx=L(hb(nd[L_S1]&(pw[Sx]-1))),pr_Sy=L(hb(nd[L_S1]&(pw[Sy]-1)));
	if(pr_Sx==-1)pr_Sx=1;
	if(pr_Sy==-1)pr_Sy=1;
	if(nd[L_S1]&pw[Sx-1])Sx^=Sy^=Sx^=Sy,pr_Sx^=pr_Sy^=pr_Sx^=pr_Sy,su_Sx^=su_Sy^=su_Sx^=su_Sy;
	if(nd[L_S1]&pw[Sy-1]){
		if(nd[L_S1]&pw[Sx-1])return;
		dp[L_S]*=f[pr_Sx][Sx]*(su_Sx==-1?1:f[Sx][su_Sx]);
		if(su_Sx!=-1&&f[pr_Sx][su_Sx]>1)dp[L_S]=(dp[L_S]*ml[pr_Sx][su_Sx])>>kf[pr_Sx][su_Sx];
		return;
	}
	if(pr_Sx==pr_Sy&&su_Sx==su_Sy){
		dp[L_S]*=f[pr_Sx][Sx]*f[Sx][Sy]*(su_Sy==-1?1:f[Sy][su_Sy]);
		if(su_Sy!=-1&&f[pr_Sx][su_Sy]>1)dp[L_S]=(dp[L_S]*ml[pr_Sx][su_Sy])>>kf[pr_Sx][su_Sy];
	}else{
		dp[L_S]*=f[pr_Sx][Sx]*(su_Sx==-1?1:f[Sx][su_Sx])*f[pr_Sy][Sy]*(su_Sy==-1?1:f[Sy][su_Sy]);
		if(su_Sx!=-1&&f[pr_Sx][su_Sx]>1)dp[L_S]=(dp[L_S]*ml[pr_Sx][su_Sx])>>kf[pr_Sx][su_Sx];
		if(su_Sy!=-1&&f[pr_Sy][su_Sy]>1)dp[L_S]=(dp[L_S]*ml[pr_Sy][su_Sy])>>kf[pr_Sy][su_Sy];
	}
}

void PIE(){
	dp[0]=g[ pos[1] ]=lw[0]=1;
	for(int S=1,tmp;S<(1<<k);++S){
		upd(S);
        tmp=L(S);
		g[ lw[tmp] ]+=(__builtin_parity(S)?-dp[tmp]:dp[tmp]);
    }
	for(int j=1;j<=k2;++j)if(g[j])
		for(int i=1;i<=k2;++i)
			ans[i]+=g[j]*f[j][i];
}

void dfs(int u){
	static int stk[N],top=0;
    stk[++top]=u;
    while(top){
        int u=stk[top--];
        if(vec[u-1])continue;
        vec[u-1]=1;Ans++;
        for(int i=deg[u];i<deg[u+1];++i){
            int v=G[i];
            if(tag[v]&&!ans[pos[v]])continue;
            if(final[v])continue;
            final[v]=1;
            stk[++top]=v;
        }
    }
}

static inline int read(){
	int x=0;char ch=*pc++;
	while(ch<48||ch>57)ch=*pc++;
	while(ch>=48&&ch<=57){
		x=x*10+ch-'0';
		ch=*pc++;
	}
	return x;
}

static inline void write(int x){
	int st[8],top=0;
	while(x>0){
		st[++top]=x%10+'0';
		x/=10;
	}
	for(int i=top;i;--i)putchar(st[i]);
    putchar(32);
}

signed main(){
    struct stat state;
    fstat(0,&state);
    pc=(char*)mmap(NULL,state.st_size,1,2,0,0);
	n=read()+1,m=read(),k=read();
	for(int i=1,u,v;i<=m;++i){
        a[i]=read(),b[i]=read();
    	++deg[++a[i]];++d[++b[i]];
	}
    for(int i=1;i<=n;++i)deg[i+1]+=deg[i];
    for(int i=1;i<=m;++i)G[--deg[a[i]]]=b[i];
	for(int i=1;i<=k;++i){
		x[i]=read(),y[i]=read();
		if(!tag[++x[i]])key[++k2]=x[i];
		if(!tag[++y[i]])key[++k2]=y[i];
		tag[x[i]]=tag[y[i]]=1;
	}
	if(!tag[1])key[++k2]=tag[1]=1;pw[0]=1;
	for(int i=1;i<=k2;++i)pw[i]=pw[i-1]*2;
	toposort();
    PIE(),dfs(1);write(Ans-1);puts("");
	for(int i=1;i<=n;++i)if(vec[i])write(i);
}
```
:::
::::
