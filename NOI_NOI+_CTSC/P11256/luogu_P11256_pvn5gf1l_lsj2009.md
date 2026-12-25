## Description

给定置换 $P$，求多少个置换 $Q$ 满足 $Q^k=P$。

$1\le n\le 3000$，$1\le k\le 10^6$，$10$ 组数据。

## Solution

**闲话：**

笑飞了哥们，这个题本来一模一样的（好吧可能模数不一样，然后没用多测/xk）是我准备出一个公开赛的题，后来被 [P4709](https://www.luogu.com.cn/problem/P4709) 爆了，结果没想到又在这里见到了/kx

下面来复制一下我当时写的题解：

排列问题，非常套路地考虑**置换环**。

先考虑对排列 $\{p_n\}$ 建图，连边 $i\to p_i$，则会得到若干个环。

则 $f^k(u)$ 相当于是节点 $u$ 往后走 $k$ 步到的节点。

我们对于 $\{q_n\}$ 建图，得到一个新图，则有一个结论是：

- 对于原图上的一个长为 $m$ 的环，恰好对应**新图上 $\gcd(k,m)$ 个长为 $\frac{m}{\gcd(k,m)}$ 的环**。

- 证明：其实挺显然（挺典）的，但是还是写一下。

> 我们假装从 $u$ 向后走 $k$ 步走到的是 $(u+k)\bmod{m}$（对于原来的环重标号），则再次回到 $u$ 就对应了一个环。
> 
> 假设我们走了 $p$ 步后重新回到了点 $u$，则有 $u+pk\equiv u\pmod{m}$，也就是 $pk\equiv 0\pmod{m}$，满足条件的最小的 $p$ 显然是 $\frac{m}{\gcd(k,m)}$。
> 
> 所以新图上一个环长为 $\frac{m}{\gcd(k,m)}$，而每个环除了标号之外完全一样，所以原图上一个环会被分裂成新图上 $k$ 个长为 $\frac{m}{\gcd(k,m)}$ 的环。
>
> 当然有一个问题是，中间会不会走到已经走过的点（但不是点 $u$），然后构成一个 $\rho$ 形？
>
> 一个不太严谨的解释是，假设那个点是 $v$，显然**从 $v$ 开始走得到的连通块在形状上和从 $u$ 开始走得到的连通块完全相等**，这与『从 $u$ 开始走遇到的第一个重复点是点 $v(v\ne u)$』矛盾了。

然后知道了这个结论后继续考虑。

我们原本是已知原图分析新图的性质，现在考虑**从新图来倒推原图**。

我们发现，原图上一个环会分割成新图上若干个**大小相等**的环，这是一个非常强的性质。

我们先建出 $\{q_n\}$ 的图，掏出其所有长度相等的环，**现在不长度不同的环之间互相独立了，我们只需要对于长度相同的环放在一起计算，最后再把方案数求积即可**。

假设现在有 $m$ 个长为 $len$ 的环，则我们考虑**拿 $p$ 个环去合并成原图上的一个大环**。

考虑这个 $p$ 需要满足什么条件。

容易得到的是满足条件的 $p$ 的充要条件是 $\gcd(p\cdot len,k)=p$，必要性显然，充分性考虑构造性证明，是容易的。

我们考虑枚举这个 $p$，设一个 dp 状态是 $f_{i,j}$ 表示考虑 $p\le i$ 且已经合并了 $j$ 个环的方案总数，容易得到 dp 方程：

$$
f_{i,j}=
\begin{cases}
 \sum\limits_{d=0}^{\lfloor \frac{j}{i}\rfloor} f_{i-1,j-id}\cdot {m-j+id\choose id}\cdot \frac{(id)!}{(i!)^dd!}\cdot g_{len,i}^d & \gcd(i\cdot len,k)= i\\
  f_{i-1,j} & \text{otherwise}
\end{cases}
$$

其中 $g_{i,j}$ 表示将 $j$ 个新图上长为 $i$ 的环合并成原图上一个长为 $i\cdot j$ 的环方案总数。

这个 dp 方程的系数含义依次是，我们**先掏出 $i\cdot k$ 个环，然后把每个环分配成 $k$ 组，每组 $i$ 个环，组之间不区分环的顺序，组与组之间不区分顺序**，再将每个组内分别合并。

那么接下来的问题就是考虑如何计算 $g_{i,j}$。

我们考虑把所有环重标号，然后把一个环 split 开来变成一条链，则其他环要依次与这个链合并，**对于其他环我们依次选择一个点，钦定他的值**，则剩下点的值都唯一确定。

所以 $g_{i,j}=1\times \prod\limits_{k=1}^{j-1} (ij-ik)=i^{j-1}(j-1)!$。

或者还有一种清晰的理解方式是：不妨手摸一下环分裂的过程，**你会发现一个新环的两个点在原环中间有 $j-1$ 个点的空隙，我们接下来就是对于剩下的 $j-1$ 个环各选出一个打头的点插入进去，而插入顺序又有影响，所以得到了这个系数。**

然后分析复杂度，对于一个 $i$ 能进行转移当且仅当 $\gcd(i\cdot len,k)=i\Leftrightarrow \gcd(len,\frac{k}{i})=1$，则 $i$ 是 $k$ 的因数且 $\gcd(len,k)|i$。

我们考虑构造极限数据：**所有环长为 $1$**，则此时后面那个条件可以忽略，且 $cnt=n$。

而转移一次的复杂度为 $\Theta(\frac{n^2}{i})$，则总复杂度为 $\sum\limits_{d\mid k} \frac{n^2}{d}=n^2\frac{(\textbf{1}*\textbf{id})_k}{k}=n^2\frac{\sigma(k)}{k}$。

其中 $*$ 表示迪利克雷卷积，而 $\sigma(k)$ 是 $\Theta(k\log{\log{k}})$ 级别的，故复杂度为 $\Theta(Tn^2\log{\log{k}})$。

## Code
 
```cpp
#include<bits/stdc++.h>
//#pragma GCC optimize(3,"Ofast","inline")
//#define int long long
#define ll long long
#define i128 __int128
#define ull unsigned long long
#define ld long double
#define PII pair<int,int>
#define INF 0x3f3f3f3f
#define INFLL 0x3f3f3f3f3f3f3f3f
#define chkmax(a,b) a=max(a,b)
#define chkmin(a,b) a=min(a,b)
#define rep(k,l,r) for(int k=l;k<=r;++k)
#define per(k,r,l) for(int k=r;k>=l;--k)
#define cl(f,x) memset(f,x,sizeof(f))
using namespace std;
void file_IO() {
	freopen("permutation.in","r",stdin);
	freopen("permutation.out","w",stdout);
}
bool M1;
const int N=1e4+5,MOD=998244353;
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
	friend mint & operator ++ (mint& a) {
		return a+=1;
	}
	friend mint & operator -- (mint& a) {
		return a-=1;
	}
};
#define mint mint<MOD>
mint jc[N],inv_jc[N],f[2][N];
void init(int n=1e4) {
	jc[0]=1;
	rep(i,1,n)
		jc[i]=jc[i-1]*i;
	inv_jc[n]=~jc[n];
	per(i,n-1,0)
		inv_jc[i]=inv_jc[i+1]*(i+1);
}
mint C(int n,int m) {
	if(n<m)
		return 0;
	return jc[n]*inv_jc[n-m]*inv_jc[m];
}
int to[N],cnt[N],n,k;
bool used[N];
int dfs(int x) {
	if(used[x])
		return 0;
	used[x]=true;
	return dfs(to[x])+1;
}
void solve() {
	scanf("%d%d",&n,&k);
	rep(i,1,n) {
		used[i]=false;
		cnt[i]=0;
	}
	rep(i,1,n)
		scanf("%d",&to[i]);
	rep(i,1,n) {
		if(!used[i]) {
			int val=dfs(i);
			++cnt[val];
		}
	}
	mint res=1;
	rep(len,1,n) {
		int m=cnt[len];
		rep(i,0,1) {
			rep(j,0,m)
				f[i][j]=0;
		}
		int p=0;
		f[p][0]=1;
		rep(i,1,m) {
			if(__gcd(i*len,k)!=i)
				continue;
			p^=1;
			rep(j,0,m)
				f[p][j]=0;
			mint tmp=(mint(len)^(i-1))*jc[i-1];
			rep(k,0,m/i) {
				mint val=jc[i*k]*(tmp^k)/((jc[i]^k)*jc[k]);
				rep(j,i*k,m)
					f[p][j]+=f[p^1][j-i*k]*C(m-j+i*k,i*k)*val;
			}
		}
		res*=f[p][m];
	}
	printf("%d\n",res.x);
}
bool M2;
signed main() {
//	file_IO();
	int testcase=1;
	init();
	scanf("%d",&testcase);
	while(testcase--)
		solve();
	cerr<<"used time = "<<1000*clock()/CLOCKS_PER_SEC<<"ms\n";
	cerr<<"used memory = "<<(&M1-&M2)/1024/1024<<"MB\n";
	return 0;
}

```
