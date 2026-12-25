# P9984 [USACO23DEC] A Graph Problem

题意不用多解释。

## 思路

首先先转化一下它的操作，我们认为每条边的权值为输入时的编号，就不难发现它的过程实际上是在进行 Prim 算法。

但是显然直接模拟是 $O(NM)$ 的，不行，需要快速维护增加权值操作。

然而 Prim 算法不太好操作，于是选用 Kurskal 算法实现它的操作。主要是因为 Prim 算法是依据每个点连出的最小权值维护的，很难优化权值增加操作，而 Kurskal 算法有其特有的重构树，然后就可以将操作转移到树上。

接下来考虑什么时候更改，怎样加速更改，显然在一个线段的两端不在同一个连通块时我们更改。

在建出重构树之后，我们需要的点的信息都在叶子节点上，并且不难发现一棵子树与另外一棵子树合并时，都是每颗子树先加上边权，在加上另外一棵子树相连点的权值，有点抽象，画个图。

![](https://cdn.luogu.com.cn/upload/image_hosting/f2nbiwxv.png)

好的，不难发现两棵子树合并时，设边的其中一点为 $v$ 对另外一棵子树每一个叶子节点 $u$ 的贡献就为： 

$$
val[u]=(siz[v]-1)(10 \cdot val[u] + w)+val[v]
$$ 

可以发现无论对两个子树的哪两个连边，其对另外一棵子树的每一个叶子节点的贡献都是一定的。

简单说明一下，因为从一棵子树中的每个点走出该子树时，进入另外一棵子树所走的路径都是一样的，所以贡献是一定的。

子树信息，子树乘，子树加，一个 dfs 序加上线段树不就搞定了吗？

## 代码实现

还是注意细节，先乘后加。

但是聪明的小朋友就会发现 $O(2N \log 2N)$ 加上中间那么多查询，加上线段树大常数，不会 TLE 吗？

![](https://cdn.luogu.com.cn/upload/image_hosting/l79xg0jv.png)

不是，那线段树有什么用，又过不了，别急，至少理论上是正确的，所以，**开始卡常！**

首先面对取模运算，直接变为减法运算。

其次注意空间，不要大量使用 long long，只在需要的地方用即可。

当然 $10^n$ 预处理就好了，不要写快速幂。

少用结构体，函数加 inline，别忘加快读。

最后自然就卡过去了。

![](https://cdn.luogu.com.cn/upload/image_hosting/dz94m1ub.png)

~~喜提最劣解~~

上代码，由于卡过常，所以十分丑陋，将就看吧，实现也不困难。

```cpp
#include<bits/stdc++.h>
#define lson k<<1
#define rson k<<1|1
namespace fast_IO {
#define IOSIZE 5000000
	char ibuf[IOSIZE], obuf[IOSIZE], *p1 = ibuf, *p2 = ibuf, *p3 = obuf;
#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
#define isdigit(ch) (ch>47&&ch<58)
#define isspace(ch) (ch<33)
	template<typename T> inline T read() { T s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s * w; }
	template<typename T> inline bool read(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
	template<typename T> inline void print(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) print(x / 10); putchar(x % 10 + 48); }
	inline bool read(char &s) { while (s = getchar(), isspace(s)); return true; }
	inline bool read(char *s) { char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) *s++ = ch, ch = getchar(); *s = '\000'; return true; }
	inline void print(char x) { putchar(x); }
	inline void print(char *x) { while (*x) putchar(*x++); }
	inline void print(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
	inline bool read(std::string& s) { s = ""; char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) s += ch, ch = getchar(); return true; }
	inline void print(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
	inline bool read(bool &b) { char ch; while(ch=getchar(), isspace(ch)); b=ch^48; return true; }
	inline void print(bool b) { putchar(b+48); }
	template<typename T, typename... T1> inline int read(T& a, T1&... other) { return read(a) + read(other...); }
	template<typename T, typename... T1> inline void print(T a, T1... other) { print(a), print(other...); }
	struct Fast_IO { ~Fast_IO() { fwrite(obuf, p3 - obuf, 1, stdout); } } io;
	template<typename T> Fast_IO& operator >> (Fast_IO &io, T &b) { return read(b), io; }
	template<typename T> Fast_IO& operator << (Fast_IO &io, T b) { return print(b), io; }
#define cout io
#define cin io
#define endl '\n'
} using namespace fast_IO;
#define ll long long
using namespace std;

const int N=4e5+15;
const int mod=1e9+7;

bool fl[N];
int h[N],to[N<<1],ne[N<<1],idx;
int fa[N],cnt;
int lx[N],rx[N],tim;
int siz[N];
ll pre[N];
ll sum[N<<2];
ll ad[N<<2],mul[N<<2];
int n,m,tot;
int uu[N],vv[N];

int mod_add(ll x,ll y)
{
	if(x+y>=mod)
		return x+y-mod;
	return x+y;
}

inline void push_up(int k)
{
	sum[k]=mod_add(sum[lson],sum[rson]);
}

inline void push_down(int k)
{
	if(!mul[k]&&!ad[k])
		return;
	sum[lson]=mod_add(sum[lson]*mul[k]%mod,ad[k]);
	sum[rson]=mod_add(sum[rson]*mul[k]%mod,ad[k]);
	mul[lson]=mul[lson]*mul[k]%mod;
	mul[rson]=mul[rson]*mul[k]%mod;
	ad[lson]=mod_add(ad[lson]*mul[k]%mod,ad[k]);
	ad[rson]=mod_add(ad[rson]*mul[k]%mod,ad[k]);
	mul[k]=1;
	ad[k]=0;
}

inline void update_mul(int k,int l,int r,int ln,int rn,int x)
{
	if(l>=ln&&r<=rn)
	{
		sum[k]=sum[k]*x%mod;
		ad[k]=ad[k]*x%mod;
		mul[k]=mul[k]*x%mod;
		return;
	}
	push_down(k);
	int mid=(l+r)>>1;
	if(rn<=mid)
		update_mul(lson,l,mid,ln,rn,x);
	else if(ln>mid)
		update_mul(rson,mid+1,r,ln,rn,x);
	else 
		update_mul(lson,l,mid,ln,rn,x),update_mul(rson,mid+1,r,ln,rn,x);
	push_up(k);
}

inline void update_add(int k,int l,int r,int ln,int rn,int x)
{
	if(l>=ln&&r<=rn)
	{
		sum[k]=(sum[k]+x)%mod;
		ad[k]=(ad[k]+x)%mod;
		return;
	}
	push_down(k);
	int mid=(l+r)>>1;
	if(rn<=mid)
		update_add(lson,l,mid,ln,rn,x);
	else if(ln>mid)
		update_add(rson,mid+1,r,ln,rn,x);
	else 
		update_add(lson,l,mid,ln,rn,x),update_add(rson,mid+1,r,ln,rn,x);
	push_up(k);
}

inline int query(int k,int l,int r,int x)
{
	if(l==r)
		return sum[k];
	push_down(k);
	int mid=(l+r)>>1;
	if(x<=mid)
		return query(lson,l,mid,x);
	else 
		return query(rson,mid+1,r,x);
}



inline int find(int x)
{
	if(x==fa[x])
		return x;
	return fa[x]=find(fa[x]);
}

inline void add(int u,int v)
{
	to[++idx]=v;
	ne[idx]=h[u];
	h[u]=idx;
}

inline void dfs(int u,int fa)
{
	if(u<=n)
		siz[u]=1;
	lx[u]=++tim;
	for(int i=h[u];i;i=ne[i])
	{
		int v=to[i];
		if(v==fa) continue;
		dfs(v,u);
	}
	rx[u]=tim;
}

signed main()
{
	cin>>n>>m;
	cnt=n;
	pre[0]=1;
	for(int i=1;i<=m;i++)
		cin>>uu[i]>>vv[i];
	for(int i=1;i<N;i++)
		fa[i]=i;
	for(int i=1;i<=n;i++)
		pre[i]=pre[i-1]*10%mod;
	for(int i=1;i<=m;i++)
	{
		int u=uu[i];
		int v=vv[i];
		u=find(u),v=find(v);
		if(u!=v)
		{
			cnt++;
			fa[u]=fa[v]=cnt;
			add(cnt,u);
			add(cnt,v);
		}
		else
			fl[i]=1;
	}
	dfs(cnt,0);
	tot=cnt;
	for(int i=0;i<N;i++)
		fa[i]=i;
	for(int i=0;i<N*4;i++)
		mul[i]=1;
	cnt=n;
	for(int i=1;i<=m;i++)
	{
		int u=uu[i];
		int v=vv[i];
		if(fl[i])
			continue;
		u=find(u),v=find(v);
		if(u!=v)
		{
			cnt++;
			int res1=query(1,1,tot,lx[uu[i]]);
			int res2=query(1,1,tot,lx[vv[i]]);
			update_mul(1,1,tot,lx[cnt],rx[cnt],10);
			update_add(1,1,tot,lx[cnt],rx[cnt],i);
			update_mul(1,1,tot,lx[u],rx[u],pre[siz[v]-1]);
			update_add(1,1,tot,lx[u],rx[u],res2);
			update_mul(1,1,tot,lx[v],rx[v],pre[siz[u]-1]);
			update_add(1,1,tot,lx[v],rx[v],res1);
			fa[u]=fa[v]=cnt;
			siz[cnt]=siz[u]+siz[v];
		}
	}
	for(int i=1;i<=n;i++)
		cout<<query(1,1,tot,lx[i])<<endl;
	return 0;
}
```
