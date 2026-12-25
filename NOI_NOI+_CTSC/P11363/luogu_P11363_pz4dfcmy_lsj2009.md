## Problem

较复杂，详见原题。

## Solution

**闲话：**

考场上写出了本题 $\mathcal{O}(n+k^2)$ 的做法，然而因为一些细节并没有调出来，最后估计只能过 $k=1$，$k=2$ 不一定能拿几分，，，

看起来像是在题解区中 **唯一和 dp 无关的做法**！并且 **代码非常简洁**！（去除码头和 Modint，仅有 **不到 1.8KB**！）

### Part 1：$k=1$

手摸一下可以发现 **在原树上所有和一个点 $u$ 有关的边 $(u,v_1),(u,v_2),\cdots,(u,v_k)$ 在新树上恰好是一条链** $(u,v_{p_1})\to (u,v_{p_2})\to \cdots \to(u,v_{p_k})$。

考虑以一条边 $(x,y)$ 开始 dfs 会有什么限制。我们考虑先 cut 掉这条边，然后分别拿出两棵分别以 $x,y$ 为根的树，这样子边就有方向。

我们发现其实对于边遍历顺序的唯一约束就是对于形如 $x\to y\to z$，得要求 $(x,y)$ 必须在 $(y,z)$ 之前。进一步考虑 $x\to y\to \{z_1,z_2,\cdots,z_k\}$ 就是要求 **$(x,y)$ 必须是这 $k+1$ 个点组成的链上的第一个点**，而剩下 $k$ 个点就可以任意排列。

注意到对于 $k=1$，每个点恰好会受到一个这样子的约束，那么答案就是 $t=\prod\limits_{i=1}^n (deg_u-1)!$，其中 $deg_u$ 是 $u$ 的度数。

### Part 2：$\mathcal{O}(n+k^2)$

考虑 $k>1$。我们定义符合第 $i$ 个条件的树组成的集合是 $T_i$，则答案就是

$$
\left|\bigcup_{i=1}^{k} T_i\right| 
$$

容斥：

$$
\begin{aligned}
& \left|\bigcup_{i=1}^{k} T_i\right|\\
= & \sum\limits_{S\subseteq\{1,2,\cdots,k\}} (-1)^{|S|-1}\left|\bigcap_{i\in S} T_i\right|\\
= & kt-\sum\limits_{S\subseteq\{1,2,\cdots,k\},|S|>1} (-1)^{|S|}\left|\bigcap_{i\in S} T_i\right|\\
\end{aligned}
$$

考虑如何计算若干个约束的交集大小。我们不妨先只考虑 $|T|=2$ 的情况，我们发现似乎再根据前面“某条边必须是一个链上的第一条边”这个约束必然无解！但这显然是错的。

**关键在于其实链不是有向的，而是无向的**，也就是这个“某条边”不一定是打头的，也可以是结尾的（只需要是一个端点即可）！

根据这个观察，我们 **发现 $S$ 在树上必须位于一条链上**（否则考虑分叉的那个点，至少会有三条边对他产生约束，一条链怎么可能有三个端点呢？？？）

设树上极小的覆盖 $S$ 的链为 $\operatorname{path}(S)$（如果不存在说明 $S$ 对答案贡献就是 $0$），**注意这里的链是开的**，也就是其实他是不含两个端点的，因为这两个端点其实是只受到了一条边的约束，而在 $\operatorname{path}(S)$ 的点收到了两个约束。

也就是：

$$
\begin{aligned}
& \left|\bigcup_{i=1}^{k} T_i\right|\\
= & kt-\sum\limits_{S\subseteq\{1,2,\cdots,k\},|S|>1} (-1)^{|S|}\left|\bigcap_{i\in S} T_i\right|\\
= & kt-\sum\limits_{S\subseteq\{1,2,\cdots,k\},|S|>1} (-1)^{|S|}\left(t\prod\limits_{i\in \operatorname{path}(S)} \left(\frac{deg_i-2}{deg_i-1}\right)\right)
\end{aligned}
$$

**注意到 $\operatorname{path}(S)$ 其实之和链上两个端点对应的边有关**，剩下的点选不选值都是一样的，记为 $(u_1,v_1),(u_2,v_2)$，在 $\operatorname{path}(S)$ 上的关键边集合设为 $\operatorname{key}(S)$，则答案即为：

$$
\begin{aligned}
& \left|\bigcup_{i=1}^{k} T_i\right|\\
= & kt-\sum\limits_{S\subseteq\{1,2,\cdots,k\},|S|>1} (-1)^{|S|}\left(t\prod\limits_{i\in \operatorname{path}(S)} \left(\frac{deg_i-2}{deg_i-1}\right)\right)\\
= & kt-\sum\limits_{1\le i<j\le k}(-1)^2\left(t\prod\limits_{i\in \operatorname{path}(e_i\to e_j)} \left(\frac{deg_i-2}{deg_i-1}\right)\right)\left(\sum\limits_{S\subseteq\operatorname{key}(e_i\to e_j)}(-1)^{|S|}\right)\\
= & kt-\sum\limits_{\substack{1\le i<j\le k\\\operatorname{key}(e_i\to e_j)=\emptyset}}\left(t\prod\limits_{i\in \operatorname{path}(e_i\to e_j)} \left(\frac{deg_i-2}{deg_i-1}\right)\right)\\
\end{aligned}
$$

最后两行用到了 $\sum\limits_{T\subseteq S} (-1)^{|T|}=[S=\emptyset]$。

里面那个 $\prod$ 以及判断 $\operatorname{key}(e_i\to e_j)=\emptyset$ 可以树上前缀和算。

这样子我们已经拥有了一个 $\mathcal{O}(n+k^2)$ 的做法（忽略了求 lca 和逆元的复杂度）。

[code link](https://www.luogu.com.cn/record/192168168)。

### Part 3：$\mathcal{O}(n+k)$

先继续来分析上面那个做法的具体细节。

**需要注意的是，由于边点转换带来的影响，下面很多文字描述是并不准确，只是说个大概，详细的还请看代码。**

对于树上前缀和，记：
- $f_u=\prod\limits_{x\in (1\to u)} (deg_u-1)!$。
- $g_u=\prod\limits_{x\in (1\to u)} \max(deg_u-2,0)!$。**注意这里为啥要对 $0$ 取 $\max$，因为根节点的 $deg$ 可能是 $1$**，我们做树上前缀和的时候如果判断成 $0$ 就爆了！！！场上就是因为这个没调出来！！！

考察满足 $\operatorname{key}(u\to v)=\emptyset$ 的点对 $(u,v)$ 对答案贡献的形式（记 $\operatorname{lca}(u,v)=x$）：

$$
t\times \frac{f_x\times f_{fa_x}}{f_u\times f_v}\times \frac{g_u\times g_v}{g_x\times g_{fa_x}}
$$

前面那部分是把原来路径上 $(deg_u-1)!$ 扣掉，后面是把 $(deg_u-2)!$ 加上。

整理成：

$$
t\times \frac{f_x\times f_{fa_x}}{g_x\times g_{fa_x}}\times \frac{g_u}{f_u}\times \frac{g_v}{f_v}
$$

套路地，我们考虑钦定 $x$ 来计算贡献。不妨记录 $h_u=\sum\limits_{\substack{(v,w)\text{is key}\\\operatorname{key}(v\to u)=\emptyset}} \frac{f_v}{g_v}$，这其实是在做一个 **子树和**，每次汇总上来是简单的。

则 $\operatorname{lca}(u,v)=x$ 的贡献就是（记 $x$ 儿子集合为 $p_1,p_2,\cdots p_m$）：

$$
\frac{f_x\times f_{fa_x}}{g_x\times g_{fa_x}}\sum\limits_{i=1}^m h_{p_i}\sum\limits_{j=i+1}^m h_{p_j}
$$

后面那两个 $\sum$ 的计算就非常简单了。当然还需要特殊处理 $(x,u)$ 这种点对的情况，详见代码。

总复杂度 $\mathcal{O}(n+k)$（忽略求逆元复杂度）。

## Code

```cpp
#include<bits/stdc++.h>
// #define int long long
// #pragma GCC optimize(3,"Ofast","inline")
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define ll long long
#define bint __int128
#define ull unsigned long long
#define uint unsigned int
#define ld double
#define PII pair<int,int>
#define chkmax(a,b) a=max(a,b)
#define chkmin(a,b) a=min(a,b)
#define rep(k,l,r) for(int k=l;k<=r;++k)
#define per(k,r,l) for(int k=r;k>=l;--k)
#define cl(f,x) memset(f,x,sizeof(f))
#define pcnt(x) __builtin_popcount(x)
#define lg(x) (31-__builtin_clz(x))
using namespace std;
void file_IO() {
    freopen("traverse.in","r",stdin);
    freopen("traverse.out","w",stdout);
}
bool M1;
const int INF=0x3f3f3f3f;
const ll INFLL=0x3f3f3f3f3f3f3f3f;
const ld eps=1e-9;
template<int p>
struct mint {
	int x;
	mint() {
		x=0;
	}
	mint(int _x) {
		x=_x;
	}
	friend mint operator + (mint a,mint b) {
		return a.x+b.x>=p? a.x+b.x-p:a.x+b.x;
	}
	friend mint operator - (mint a,mint b)  {
		return a.x<b.x? a.x-b.x+p:a.x-b.x;
	}
	friend mint operator * (mint a,mint b) {
		return 1ll*a.x*b.x%p;
	}
	friend mint operator ^ (mint a,ll b) {
		mint res=1,base=a;
		while(b) {
			if(b&1)
				res*=base;
			base*=base; b>>=1;
		}
		return res;
	}
	friend mint operator ~ (mint a) {
		return a^(p-2);
	}
	friend mint operator / (mint a,mint b) {
		return a*(~b);
	}
	friend mint & operator += (mint& a,mint b) {
		return a=a+b;
	}
	friend mint & operator -= (mint& a,mint b) {
		return a=a-b;
	}
	friend mint & operator *= (mint& a,mint b) {
		return a=a*b;
	}
	friend mint & operator /= (mint& a,mint b) {
		return a=a/b;
	}
	friend mint operator ++ (mint& a) {
		return a+=1;
	}
	friend mint operator -- (mint& a) {
		return a-=1;
	}
};
const int MOD=1e9+7;
#define mint mint<MOD>
const int N=1e5+5;
int head[N],deg[N],len;
struct node {
    int to,w,nxt;
}; node edge[N<<1];
void add_edge(int u,int v,int w) {
    edge[++len]={v,w,head[u]}; head[u]=len;
    ++deg[v];
}
mint pre1[N],pre2[N],ipre1[N],ipre2[N],tot,jc[N],res;
void init(int n=1e5) {
    jc[0]=1;
    rep(i,1,n)
        jc[i]=jc[i-1]*i;
}
bool used[N];
int pre3[N],a[N],b[N],c[N],n,k,pa[N];
void dfs(int u,int fa) {
    pa[u]=fa;
    pre1[u]=pre1[fa]*jc[deg[u]-1];
    pre2[u]=pre2[fa]*(deg[u]>1? jc[deg[u]-2]:1);
    for(int i=head[u];i;i=edge[i].nxt) {
        int v=edge[i].to,w=edge[i].w;
        if(v!=fa) {
            pre3[v]=pre3[u]+(int)used[w];
            dfs(v,u);
        }
    }
}
mint f[N],g[N];
void dfs1(int u) {
    f[u]=g[u]=0;
    for(int i=head[u];i;i=edge[i].nxt) {
        int v=edge[i].to,w=edge[i].w;
        if(v!=pa[u]) {
            dfs1(v);
            if(used[w]) {
                res-=tot*f[v]*pre1[u]*ipre2[u];
                g[v]=pre2[u]*ipre1[u];
            } else
                g[v]=f[v];
            f[u]+=g[v];
        }
    }
    mint t=f[u];
    for(int i=head[u];i;i=edge[i].nxt) {
        int v=edge[i].to;
        if(v!=pa[u]) {
            t-=g[v];
            res-=tot*t*g[v]*pre1[u]*pre1[pa[u]]*ipre2[u]*ipre2[pa[u]];
        }
    }
}
void solve() {
    scanf("%d%d",&n,&k);
    rep(i,1,n) {
        head[i]=deg[i]=0;
        used[i]=false;
    }
    len=0;
    rep(i,1,n-1) {
        scanf("%d%d",&a[i],&b[i]);
        add_edge(a[i],b[i],i);
        add_edge(b[i],a[i],i);
    }
    rep(i,1,k) {
        scanf("%d",&c[i]);
        used[c[i]]=true;
    }
    pre1[0]=pre2[0]=1;
    dfs(1,0);
    rep(i,0,n) {
        ipre1[i]=~pre1[i];
        ipre2[i]=~pre2[i];
    }
    tot=1;
    rep(i,1,n)
        tot*=jc[deg[i]-1];
    res=k*tot;
    dfs1(1);
    printf("%d\n",res.x);
}
bool M2;
// g++ traverse.cpp -std=c++14 -Wall -O2 -o traverse
signed main() {
    file_IO();
    int _,testcase=1;
    init();
    scanf("%d%d",&_,&testcase);
    while(testcase--)
        solve();
    debug("used time = %dms\n",(signed)(1000*clock()/CLOCKS_PER_SEC));
    debug("used memory = %dMB\n",(signed)((&M1-&M2)/1024/1024));
    return 0;
}
```
