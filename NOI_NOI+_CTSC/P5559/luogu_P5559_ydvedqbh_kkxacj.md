#### 思路

~~本来有一个很天真的记录轻儿子做法，不过严格包含接下来讲的做法用到的东西所以就不讲了。~~

先随便选一个点作为根。

假设当前询问的链是 $x,y$，LCA 是 $z$，那么显然 $z$ 子树外的点必然到 $z$，我们将链上的点染黑，对于每个链上的点 $u$，其儿子不是黑色的点的子树上的点到 $u$ 最优。

总所周知，两点间距离公式可转化为 $dep_x+dep_y-2 \times dep_z$，根据 LCA 的性质，**有且仅有 LCA 到根**会是 $x,y$ 共同的祖先。

这启示我们本质上 $dep_z$ 是两条链的交集，所以树链剖分加线段树维护就好了，具体的就是链加和链求和，假设每次询问就一个点，那么答案就是 $dep_x\times sum+S-2 \times Q_x$，其中 $sum$ 是总个数，$S$ 是总深度和，$Q_x$ 是询问 $x$ 到 $1$ 的链的和。

考虑一般情况，相信聪明人已经发现，如果有一对 $i$ 到 $j$，$j$ 是 $i$ 祖先，那么显然贡献是 $dep_i-dep_j$。

所以一个点 $i$ 到链 $x,y$ 其实就是 $i$ 到 $z$ 的距离减去与链 $x,y$ 的交集，不妨同时加上 $dep_z$，这样本质上就是链查询了。

所以到此已经结束，只是注意这里的区间加只是表示整个区间覆盖次数加，还需要乘上该段的实际大小。

答案就是 $dep_z\times sum+S-Q_x-Q_y$。

#### 闲话

上诉树链剖分加线段树实现复杂度其实是 $\operatorname{O}\left((n+m)\log^2n\right)$ 的，有个什么上古科技全局平衡二叉树可以做到一只 $\log$，但是作者太菜了不会，可以看看[这篇](https://www.luogu.com.cn/article/ef36ensd)，或者从远古论文论文入手[QTREE解法的一些研究](https://www.doc88.com/p-7448793832055.html)。

**code**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ls lt[p]
#define rs rt[p]
#define mid ((L+R)>>1)
#define getchar() (p1 == p2 && (p2 = (p1 = buf1) + fread(buf1, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
char buf1[1 << 23], *p1 = buf1, *p2 = buf1, ubuf[1 << 23], *u = ubuf;
namespace IO
{
	template<typename T>
	void read(T &_x){_x=0;int _f=1;char ch=getchar();while(!isdigit(ch)) _f=(ch=='-'?-1:_f),ch=getchar();while(isdigit(ch)) _x=_x*10+(ch^48),ch=getchar();_x*=_f;}
	template<typename T,typename... Args>
	void read(T &_x,Args&...others){Read(_x);Read(others...);}
	const int BUF=20000000;char buf[BUF],to,stk[32];int plen;
	#define pc(x) buf[plen++]=x
	#define flush(); fwrite(buf,1,plen,stdout),plen=0;
	template<typename T>inline void print(T x){if(!x){pc(48);return;}if(x<0) x=-x,pc('-');for(;x;x/=10) stk[++to]=48+x%10;while(to) pc(stk[to--]);}
}
using namespace IO;
const int N = 2e5+10;
int n,q,T,op,x,y,z,head[N],cnt,o1;
int siz[N],son[N],dep[N],a[N],v[N],fa[N],id[N],dfn[N],col[N],en[N],cnt1,o,lca,cnt2;
ll sum,S,Dep[N];
int root[N],lt[N<<2],rt[N<<2];
struct w
{
	int to,nxt,z;
}b[N<<1];
struct w1
{
	ll ad,len,sum;
}c[N<<2];
inline void add(int x,int y,int z)
{
	b[++cnt].nxt = head[x];
	b[cnt].to = y,b[cnt].z = z;
	head[x] = cnt;
}
void dfs(int x,int y)
{
	siz[x] = 1,fa[x] = y,dep[x] = dep[y]+1;
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
		{
			Dep[b[i].to] = Dep[x]+b[i].z,a[b[i].to] = b[i].z,dfs(b[i].to,x),siz[x] += siz[b[i].to];
			if(siz[b[i].to] > siz[son[x]]) son[x] = b[i].to;
		}
}
void dfs1(int x,int y,int z)
{
	dfn[x] = ++cnt1,id[cnt1] = x,col[x] = z,en[z] = cnt1;
	if(!son[x]) return;
	dfs1(son[x],x,z);
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y && b[i].to != son[x])
			dfs1(b[i].to,x,b[i].to);
}
inline void push_up(int p)
{
	c[ls].ad += c[p].ad,c[rs].ad += c[p].ad;
	c[ls].sum += c[ls].len*c[p].ad,c[rs].sum += c[rs].len*c[p].ad;
	c[p].ad = 0;
}
void build(int &p,int L,int R)
{ 
	p = ++cnt2;
	if(L == R)
	{
		c[p].len = a[id[L]];
		return;
	}
	build(lt[p],L,mid),build(rt[p],mid+1,R);
	c[p].len = c[ls].len+c[rs].len;
}
void change(int p,int l,int r,int k,int L,int R)
{
	if(l <= L && R <= r)
	{
		c[p].ad += k,c[p].sum += c[p].len*k;
		return;
	}
	if(c[p].ad != 0) push_up(p);
	if(l <= mid) change(ls,l,r,k,L,mid);
	if(mid < r) change(rs,l,r,k,mid+1,R);
	c[p].sum = c[ls].sum+c[rs].sum;
}
ll query(int p,int l,int r,int L,int R)
{
	if(l <= L && R <= r) return c[p].sum;
	ll ans = 0;
	if(c[p].ad != 0) push_up(p);
	if(l <= mid) ans = query(ls,l,r,L,mid);
	if(mid < r) ans += query(rs,l,r,mid+1,R);
	return ans;
}
inline void Cg(int x,int y){ while(x) o1 = col[x],change(root[o1],dfn[o1],dfn[x],y,dfn[o1],en[o1]),x = fa[o1]; }
inline int Lca(int x,int y)
{
	while(col[x] != col[y])
	{
		if(dep[col[x]] < dep[col[y]]) swap(x,y);
		x = fa[col[x]];
	}
	if(dfn[x] < dfn[y]) return x;
	return y;
}
inline ll Q(int x)
{
	ll ans = 0;
	while(x) o1 = col[x],ans += query(root[o1],dfn[o1],dfn[x],dfn[o1],en[o1]),x = fa[o1];
	return ans;
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n),read(q),read(T);
	for(int i = 1;i < n;i++) read(x),read(y),read(z),add(x,y,z),add(y,x,z);
	for(int i = 1;i <= n;i++) read(v[i]);
	dfs(1,0),dfs1(1,0,1);
	for(int i = 1;i <= n;i++)
		if(col[i] == i) build(root[i],dfn[i],en[i]);
	for(int i = 1;i <= n;i++)
		if(v[i]) Cg(i,1),sum += Dep[i],S++;
	while(q--)
	{
		read(op);
		if(op == 1)
		{
			read(x);
			if(v[x] == 0) Cg(x,1),sum += Dep[x],S++;
			else Cg(x,-1),sum -= Dep[x],S--;
			v[x] = !v[x];
		}
		else
		{
			read(x),read(y),lca = Lca(x,y);
			print(sum-(Q(x)+Q(y))+Dep[lca]*S),pc('\n');
		}
	}
	flush();
	return 0;
}
```
