这个题好玩诶。

拆答案柿子。由于 $a_i$ 是奇数然后模数又是二的幂次，令 $c_i=\frac{a_i-1}{2}$，即 $a_i=2c_i+1$。为了方便写区间，我们令 $A=[l,r]\cap \mathbb Z$。

以下记 $P(S,A,x)=(S\subseteq A)\land(|S|=x)$。

$$\begin{aligned}\prod_{i\in A} (2c_i+1)&=\sum_{S\subseteq A}\prod_{i\in S} 2c_i\\&=\sum_{S\subseteq A}2^{|S|}\prod_{i\in S} c_i\\&=\sum_{x=0}^{|A|}\sum_{P(S,A,x)}2^{x}\prod_{i\in S} c_i\\&=\sum_{x=0}^{|A|}2^x\sum_{P(S,A,x)}\prod_{i \in S}c_i\end{aligned}$$

令 $f(A,x)=\sum\limits_{P(S,A,x)}\prod\limits_{i\in S}c_i$，得到

$$\begin{aligned}&=\sum_{x=0}^{|A|} 2^xf(A,x)\end{aligned}$$

然后你会发现这个 $2^x$ 项在 $x\ge 20$ 的时候同余于 $0$，且 $f(A,x)$ 在 $x\gt|A|$ 时也为 $0$。所以推出

$$\begin{aligned}&=\sum_{x=0}^{19} 2^xf(A,x)\end{aligned}$$

考虑如何在区间 $A$ 上维护 $f(A,x)$。先考虑相邻段合并。设 $B\cup C=A$ 且 $B\cap C=\varnothing$。

$$\begin{aligned}f(A,x)&=\sum_{P(S,A,x)}\prod_{i\in S}c_i\\&=\sum_{j=0}^x\sum_{P(S,B,j)}\sum_{P(T,C,x-j)}\prod_{i\in S\cup T}c_i\\&=\sum_{j=0}^x(\sum_{P(S,B,j)}\prod_{i\in S}c_i)(\sum_{P(T,C,x-j)}\prod_{i\in T}c_i)\\&=\sum_{j=0}^xf(B,j)f(C,x-j)\end{aligned}$$

然后再考虑整区间加 $b$ 对 $f(A,x)$ 的影响。

$$\begin{aligned}f_{b}(A,x)&=\sum_{P(S,A,x)}\prod_{i\in S}(c_i+b)\\&=\sum_{P(S,A,x)}\sum_{T\subseteq S}b^{|S|-|T|}\prod_{i\in T}c_i\\&=\sum_{j=0}^x \sum_{P(S,A,x)}\sum_{P(T,S,j)} b^{x-j}\prod_{i\in T} c_i\\&=\sum_{j=0}^x \sum_{P(T,A,j)}(\sum_{P(S,A-T,x-j)} 1) b^{x-j}\prod_{i\in T} c_i\\&=\sum_{j=0}^x \binom{|A|-j}{x-j}b^{x-j}\sum_{P(T,A,j)}\prod_{i\in T} c_i\\&=\sum_{j=0}^x \binom{|A|-j}{x-j}b^{x-j}f(A,j)\end{aligned}$$

然后我们就可以拿到线段树上来做了！对每个节点维护 $f(A,x)$，$x\in [0,19]\cap \mathbb Z$，合并信息和应用标记都是 $\mathcal O(\log^2 M)$ 的，其中 $M$ 为 $2^{20}$。复杂度是 $\mathcal O(n \log^2 M\log n)$。写的时候大概率常数大的过不了，可以尝试将标记在下传和向上合并时再应用到节点上。组合数的阶乘在 $2^{20}$ 下不一定有逆元，但是可以用卢卡斯定理把每行前二十项跑出来。

:::info[P10045]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define rep(i,a,b) for(int i=a;i<=b;i++)
#define ir(i,a,b) for(int i=b;i>=a;i--)
#define db double
#define ld long double
#define YES cout<<"YES\n"
#define Yes cout<<"Yes\n"
#define NO cout<<"NO\n"
#define No cout<<"No\n"
#define re return
#define len(str) (str.length())
#define inr(L,R,l,r) (l<=L and R<=r)
#define ofr(L,R,l,r) (L>r or l>R)
#define lowbit(x) (x&(-x))
#define tn2 tuple<node*,node*>
#define tn3 tuple<node*,node*,node*>
#define mt make_tuple
#define np nullptr
#define ioo cin.tie(0)->sync_with_stdio(0);cout.tie(0)->sync_with_stdio(0);
#define popc __builtin_popcount
using namespace std;
const int maxn=4e5+114,P=1048576,M=1048575;
int C[maxn][20];
int a[maxn],n,q;int g[20],p[20];
struct Node
{
	int w[20],lzy,len,delta;
	Node()
	{
		rep(i,0,19) w[i]=0;
		delta=lzy=len=0;
	}
	inline void maketag(int b)
	{
		lzy=(lzy+b)&M;
		delta=(delta+b)&M;
	}
	inline void apply()
	{
		if(!delta) re;
		p[0]=1;rep(i,1,19) p[i]=(1ll*p[i-1]*delta)&M; 
		ir(i,0,19)
		{
			g[i]=0;
			rep(j,0,i)
			{
				if(len>=j) g[i]=(g[i]+((((1ll*p[i-j]*C[len-j][i-j])&M)*w[j])&M))&M;
			}
		}
		rep(i,0,19) w[i]=g[i];
		delta=0;
	}
} t[maxn<<2];
inline Node pushup(Node a,Node b)
{
	Node c;
	a.apply();
	b.apply();
	rep(i,0,19) rep(j,0,i) c.w[i]=(c.w[i]+((1ll*a.w[j]*b.w[i-j])&M))&M;
	c.len=a.len+b.len;
	re c;
}
inline void build(int u,int L,int R)
{
	if(L==R)
	{
		t[u].w[0]=1; 
		t[u].w[1]=a[L];
		t[u].len=1;
	}else{
		int M=L+R>>1;
		build(2*u,L,M);
		build(2*u+1,M+1,R);
		t[u]=pushup(t[2*u],t[2*u+1]);
	}
}
void pushdown(int u)
{
	if(!t[u].lzy) re; 
	if(t[u].len==1) re;
	t[2*u].maketag(t[u].lzy);
	t[2*u+1].maketag(t[u].lzy);
	t[u].lzy=0;
}
inline void update(int u,int L,int R,int l,int r,int x)
{
	if(inr(L,R,l,r)) t[u].maketag(x);
	else
	{
		int M=L+R>>1;
		pushdown(u);
		if(l<=M) update(2*u,L,M,l,r,x);
		if(r>M) update(2*u+1,M+1,R,l,r,x);
		t[u]=pushup(t[2*u],t[2*u+1]);
	}
}
inline Node query(int u,int L,int R,int l,int r)
{
	if(inr(L,R,l,r)) 
	{
		t[u].apply();
		re t[u];
	}
	else{
		int M=L+R>>1;
		pushdown(u);
		if(inr(M,M+1,l,r)) re pushup(query(2*u,L,M,l,r),query(2*u+1,M+1,R,l,r));
		if(l<=M) re query(2*u,L,M,l,r);
		re query(2*u+1,M+1,R,l,r);
	}
}
int main()
{
	ioo;
	cin>>n>>q;
	rep(i,1,n)
	{
		cin>>a[i];
		a[i]=(a[i]-1)>>1;
	}
	build(1,1,n);
	C[0][0]=1; 
	rep(i,1,n)
	{
		C[i][0]=1;
		rep(j,1,19) C[i][j]=(C[i-1][j-1]+C[i-1][j])&M;
	}
	Node res;int o,l,r,x;
	rep(i,1,q)
	{
		cin>>o>>l>>r;
		if(o==1)
		{
			cin>>x;
			if(x==0) continue; 
			update(1,1,n,l,r,x>>1);
		}else{
			int ans=0;res=query(1,1,n,l,r);
			rep(j,0,19) ans=(1ll*ans+(((1ll<<j)*res.w[j])&M))&M;
			cout<<ans<<'\n';
		}
	}
}
```
:::
