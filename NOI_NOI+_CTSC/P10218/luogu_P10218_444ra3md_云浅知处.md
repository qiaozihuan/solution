把 $a$ 排序，显然相同的 $a$ 如果要放到 $S$ 内一定要一起放进去，于是我们可以先把相同的 $a$ 合并起来，顺便排序。下面假定序列 $a$ 严格单调递增。

考虑二分答案 $mid$，注意到 $A\oplus B\le A+B$，因此必有 $a_1+x\ge mid$（否则 $a_1$ 一定不合法）。于是 $x\ge mid-a_1$，进而推出，任何一个数只要放进 $S$ 中，都一定是合法的。

考虑建出 $a$ 的 01Trie，然后在 Trie 上 DP：$f(u)$ 表示 $u$ 子树内的这些 $a$ 所需的最小代价，每次决策 $x$ 的当前位是 $0$ 还是 $1$ 即可。这样做一次复杂度为 $O(nk)$，总复杂度为 $O(nk^2)$。

--------------

考虑 $O(nk)$ 咋做。先不考虑集合 $S$，考虑选一个 $x$ 最大化 $\min a_i\oplus x$。发现可以直接 DP，每次考虑当前位，相当于可以舍弃一边的子树（它们不再对 min 造成约束了），直接走进另一边的子树内接着做。这样复杂度只有一个 $O(nk)$。

那现在考虑有集合 $S$ 了咋办，根据上面的过程我们知道一个数如果放进集合 $S$ 了一定是合法的。由于我们是在贪心地从高到低确定每一位，因此最优一定是让当前位的 min 尽可能大，为此我们可以选一些子树把它们放进 $S$ 中来去除它们对 min 的约束；同时还需要 $x$ 有一个下界。

还是考虑每一位，发现如果当前位上同时有向 $0$ 走的和向 $1$ 走的，那么如果没有集合 $S$，我们这一位上的 min 一定会出现 $0$，然后我们只需要考虑 $0$ 这一侧；但有了集合 $S$ 之后，我们可能的决策就是，把一边的 $a_i$ 全都放进 $S$ 中，然后让另一边的 xor 一下，这一位都变成 $1$，这样就可以把这一位的值变成 $1$。

但我们之前还对 $x$ 有一个下界的约束，发现上面那种情况下如果我们要选一边放进集合 $S$，讨论一下 $x$ 的取值：

- 这一位上 $x$ 取 $1$，也就是我们把 $a_i$ 这一位为 $1$ 的扔进集合 $S$，这一位为 $0$ 的接着考虑，发现这里对 $x$ 没有下界的约束，因为 $a_i$ 这一位如果是 $1$，$x$ 的这一位也是 $1$，那么加起来直接就 win 了。
- 这一位上 $x$ 取 $0$，然后把 $a_i$ 这一位为 $0$ 的扔进集合 $S$，这一位为 $1$ 的接着考虑。那还是考虑 $0$ 那边对他的约束，发现只有最小的一个 $a_i$ 是有用的。我们把这个 $a_i$ 记录下来，接着往下走。

那这个时候走到一个节点 $u$ 的时候，对 min 的约束还额外有一个 $x+a_t$。考虑决策下一位，发现我们必须要能够进一位，也就是说，这里不能出现 $(x+a_t)_i=0$，直到 $a_t,x$ 的这一位都取到 $1$，我们成功进行了一次进位为止。

考虑在 trie 上 DFS，记录 $\text{solve}(u,w,K,c=0/1,d=0/1)$ 表示当前在结点 $u$（也就是说，不在节点 $u$ 内的 $a_j$ 都对 $ans$ 没有约束了），在 $u$ 往前的部分，$x$ 和 $ans$ 都已经确定了的情况下：有一个限制是 ans 对 $x+w$ 取 min，还剩下 $K$ 的体力值可以花费，$c=0/1$ 表示是否钦定后面的位需要传一个进位上来，$d=0/1$ 表示这里面的元素如果放进 $S$，是否已经一定都合法了。现在我们同时确定 $ans$ 和 $x$ 的当前位，原则是尽量把 $ans$ 的当前位定为 $1$。

然后在 Trie 上进行一些史一样的分类讨论就好了，具体可以看代码。时间复杂度 $O(nk)$。

```cpp
#include<bits/stdc++.h>

#define ll long long
#define mk make_pair
#define fi first
#define se second
#define i128 __int128

using namespace std;

const i128 INF=(i128(1)<<122)-1;

void Read(i128 &x){
	// read a __int128 variable
	char c; bool f = 0;
	while(((c = getchar()) < '0' || c > '9') && c != '-');
	if(c == '-'){f = 1; c = getchar();}
	x = c - '0';
	while((c = getchar()) >= '0' && c <= '9')x = x * 10 + c - '0';
	if(f) x = -x;
}
void out(i128 x){
	// print a __int128 variable
	if(x < 0){putchar('-'); x = -x;}
	if(x > 9)out(x / 10);
	putchar(x % 10 + '0');
}

inline int read(){
	int x=0,f=1;char c=getchar();
	for(;(c<'0'||c>'9');c=getchar()){if(c=='-')f=-1;}
	for(;(c>='0'&&c<='9');c=getchar())x=x*10+(c&15);
	return x*f;
}

const int mod=998244353;
int ksm(int x,ll y,int p=mod){
	int ans=1;y%=(p-1);
	for(int i=y;i;i>>=1,x=1ll*x*x%p)if(i&1)ans=1ll*ans*x%p;
	return ans%p;
}
int inv(int x,int p=mod){return ksm(x,p-2,p)%p;}
mt19937 rnd(time(0));
int randint(int l,int r){return rnd()%(r-l+1)+l;}
void add(int &x,int v){x+=v;if(x>=mod)x-=mod;}
void Mod(int &x){if(x>=mod)x-=mod;}
int cmod(int x){if(x>=mod)x-=mod;return x;}

template<typename T>void cmax(T &x,T v){x=max(x,v);}
template<typename T>void cmin(T &x,T v){x=min(x,v);}

const int N=1e5+5;
const int M=2e7+5;
 
int tr[M][2],tot,fa[M],sum[M],dep[M];
bitset<M>Leaf;
int n,m,k,b[N];
i128 a[N],mn[M];

int op(int x,int y){return min(m+1,x+y);}
void clr(){
	for(int i=1;i<=tot;i++)fa[i]=dep[i]=sum[i]=tr[i][0]=tr[i][1]=Leaf[i]=0,mn[i]=INF;
	for(int i=1;i<=n;i++)a[i]=b[i]=0;
}
void ins(i128 x,int val){
	int p=1;
	for(int i=k-1;i>=0;i--){
		sum[p]=op(sum[p],val),cmin(mn[p],x);
		int c=((x>>i)&1);
		if(!tr[p][c]){
			int q=++tot;
			fa[q]=p,dep[q]=i-1,tr[p][c]=q;
		}
		p=tr[p][c];
	}
	sum[p]=op(sum[p],val),Leaf[p]=1,cmin(mn[p],x);
}

#define ls(p) (tr[p][0])
#define rs(p) (tr[p][1])

i128 Pw[200];
i128 dfs(int u,i128 w,int K,int c,int d){
	if(Leaf[u])return c==1?(-INF):((i128)(0));
	if(c==1&&((w&(Pw[dep[u]+1]-1))==0))return (i128)(-1);
	i128 ans=0;
	if(sum[u]<=K){
		i128 cw=(w&(Pw[dep[u]+1]-1));
		cmax(ans,cw-1);
		return ans;
	}
	int pc=((w>>dep[u])&1);
	if(c==0){
		if(ls(u)==0){ // a_i = 1
			i128 res=dfs(rs(u),w,K,(pc==0?1:0),d); // x_i = 0 , ans_i = 1
			if(res!=-INF)cmax(ans,res+Pw[dep[u]]);
			else{
				// x_i = 1 , ans_i = 0
				res=dfs(rs(u),INF,K,0,0);
				cmax(ans,res);
			}
		}
		else if(rs(u)==0){ // a_i = 0 , x_i = 1 , ans_i = 1
			if(pc==1)w=INF;
			i128 res=dfs(ls(u),w,K,0,d);
			if(res!=-INF)cmax(ans,res+Pw[dep[u]]);
		}
		else{
			i128 res=0;
			
			// ans_i = 1
			if(sum[rs(u)]<=K){
				// x_i = 1 , a_i = 0
				res=dfs(ls(u),(pc==1?INF:w),K-sum[rs(u)],0,d);
				if(res!=-INF)cmax(ans,res+Pw[dep[u]]);
			}
			if(sum[ls(u)]<=K){
				// x_i = 0 , a_i = 1
				i128 ww=w;int ppc=((ww>>dep[u])&1);
				if(d==1)cmin(ww,mn[ls(u)]),ppc=((ww>>dep[u])&1);
				res=dfs(rs(u),ww,K-sum[ls(u)],(ppc==0?1:0),d);
				if(res!=-INF)cmax(ans,res+Pw[dep[u]]);
			}
			
			if(ans==0){
				// ans_i = 0
				
				// x_i = 0 , a_i = 0
				if(pc==1)w=INF;
				res=dfs(ls(u),w,K,0,d);
				if(res!=-INF)cmax(ans,res);
				// x_i = 1 , a_i = 1
				res=dfs(rs(u),INF,K,0,0);
				if(res!=-INF)cmax(ans,res);
			}
		}
	}
	else{
		// ans_i = 1 , x_i = 1 , a_i = 0
		if(sum[rs(u)]<=K&&pc==1){
			i128 res=-INF;
			if(ls(u)==0){
				i128 cw=(w&(Pw[dep[u]]-1));
				if(cw==0)res=-INF;
				else res=cw-1;
			}
			else res=dfs(ls(u),w,K-sum[rs(u)],1,d);
			if(res!=-INF)cmax(ans,res+Pw[dep[u]]);
		}
		
		if(ans==0){	
			// ans_i = 0
			if(rs(u)!=0){
				// a_i = 1 , x_i = 1
				i128 res=dfs(rs(u),w,K,(pc==1?0:1),0);
				if(res!=-INF)cmax(ans,res);
			}
			// x_i = 0 , a_i = 0
			if(pc==1){
				if(ls(u)!=0){
					i128 res=dfs(ls(u),w,K,1,0);
					if(res!=-INF)cmax(ans,res);
				}
				else{
					i128 cw=(w&(Pw[dep[u]]-1));
					cmax(ans,cw-1);
				}
			}
			
			if(rs(u)==0){
				i128 cw=(w&(Pw[dep[u]+1]-1));
				cmax(ans,cw-1);
			}
		}
	}
	return ans;
}

i128 pres;
void solve(){
	n=read(),m=read(),k=read();int sm=0;i128 minn=INF;
	
	for(int i=1;i<=n;i++)Read(a[i]),cmin(minn,a[i]);
	for(int i=1;i<=n;i++)b[i]=read(),sm=op(sm,b[i]);
	
	if(sm<=m){out(minn+Pw[k]-1),putchar('\n'),clr();return ;}
	
	tot=1,dep[1]=k-1;
	for(int i=1;i<=n;i++)ins(a[i],b[i]);
	
	i128 res=dfs(1,INF,m,0,1);
	out(res),putchar('\n');
	
	clr();
}

signed main(void){

	Pw[0]=1;for(int i=1;i<=122;i++)Pw[i]=Pw[i-1]+Pw[i-1];
	for(int i=0;i<M;i++)mn[i]=INF;
	int Id=read(),tt=read();while(tt--)solve();

	return 0;
}
```
