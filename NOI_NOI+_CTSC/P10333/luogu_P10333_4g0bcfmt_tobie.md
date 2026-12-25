提供一个李超树合并的做法。

先把字典树建出来。

假如我们知道了哪些字符串被放到 Cache 中，那么能输出这个字符串的位置一定是从对应节点出发一直往根上走的一段路径。

这段路径可能会走着走着被别的 dfs 序更小的点覆盖。显然我们会在被覆盖的前一个点使用 Cache 输出答案。

假设输出的位置为 $u$，这个字符串的实际位置为 $x$，那么如果把 $x$ 放入 Cache，答案将会减少 $C_x\times (A\times(\mathrm{dep}_x-\mathrm{dep}_v)-B)$

于是我们可以得到一个简单的 dp：$dp_{u,x}$ 表示当前在 $u$ 节点，它子树内最小的 Cache 串是 $x$ 时，答案最多会在没有任何 Cache 串的基础上减少多少。注意这里我们暂时不计算 $x$ 的贡献，因为它可能在更上面的祖先节点处才产生贡献。

转移考虑枚举 $x$ 从哪里来：如果 $x$ 在第 $i$ 个子树内，则 $[1,i)$ 内的子树内不能有贡献，$(i,\mathrm{deg}_u]$ 内没有计算的贡献要加上去，至于 $i$ 子树直接继承就好。

所以考虑从大到小“插入”一个子树 $v$，那么 $dp_{v,x}$ 有两种情况：一种是直接贡献到 $dp_{u,x}$，另一种是在 $v$ 处计算 $x$ 的贡献，给 dfs 序更小的 $x'$ 让路。

发现这有点像线段树合并的过程。第一中转移就是线段树合并，而第二种转移类似于一个全局加法，但是我们不知道我们具体需要加什么东西。

回到 $x$ 对 $v$ 的贡献，发现这是一个关于 $dep_v$ 的一次函数，所以可以用李超线段树维护。

事实上李超树上只存了 $O(n)$ 条线段，所以节点个数是 $O(n)$ 的，如果加上空间回收，合并等各种操作的复杂度可以做到 $O(n\log n)$。但是这题的数据范围不大，所以以下代码可能会被卡到 $O(n\log^2 n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+9;
namespace io
{

template<typename T>
void read(T &x){
	// read a __int128 variable
	char c; bool f = 0;
	while(((c = getchar()) < '0' || c > '9') && c != '-');
	if(c == '-'){f = 1; c = getchar();}
	x = c - '0';
	while((c = getchar()) >= '0' && c <= '9')x = x * 10 + c - '0';
	if(f) x = -x;
}
template<typename T>
void write(T x){
	// print a __int128 variable
	if(x < 0){putchar('-'); x = -x;}
	if(x > 9)write(x / 10);
	putchar(x % 10 + '0');
}
void getch(char &x)
{
	char c;
	while(((c = getchar()) < 'a' || c > 'z'));
	x=c;
}

}

using io::read;using io::write;using io::getch;

#define int long long
bool st_;
vector<int> trie[N];
int dep[N];
int n,A,B,c[N];
__int128 ans0=0;

#define lson son[u][0]
#define rson son[u][1]
#define mid ((l+r)>>1)
struct Line{
	int k,b;
	Line(){}
	Line(int k_,int b_){k=k_,b=b_;}
	__int128 f(int x){return (__int128) k*x+b;}
};
Line val[N*20];
int son[N*20][2],tcnt=0;
int tag[N*20];
int rt[N];
void Add(int u,int x)
{
	if(!u) return;
	val[u].b+=x;tag[u]+=x;
}
void pushdown(int u)
{
	if(!tag[u]) return;
	Add(lson,tag[u]);Add(rson,tag[u]);
	tag[u]=0;
}
void Ins(int &u,int l,int r,Line t)
{
	if(!u) return u=++tcnt,val[u]=t,void();
	__int128 al=t.f(l),ar=t.f(r),bl=val[u].f(l),br=val[u].f(r);
	if(al<=bl&&ar<=br) return;
	if(al>=bl&&ar>=br) return val[u]=t,void();
	if(t.f(mid)>val[u].f(mid)) swap(t,val[u]),swap(al,bl),swap(ar,br);
	pushdown(u);
	al>=bl?Ins(lson,l,mid,t):Ins(rson,mid+1,r,t);
}
__int128 Ask(int u,int l,int r,int x)
{
	if(!u) return 0;
	__int128 res=val[u].f(x);
	if(l==r) return max(res,__int128(0));
	pushdown(u);
	if(x<=mid) res=max(res,Ask(lson,l,mid,x));
	else res=max(res,Ask(rson,mid+1,r,x));
	return max(res,__int128(0));
}
int Merge(int u,int v,int l,int r)
{
	if(!u||!v) return u+v;
	if(val[u].f(mid)<val[v].f(mid)) swap(u,v);
	if(l==r) return u;
	pushdown(u);pushdown(v);
	son[u][0]=Merge(son[u][0],son[v][0],l,mid);
	son[u][1]=Merge(son[u][1],son[v][1],mid+1,r);
	Ins(u,l,r,val[v]);
	return u;
}

void dfs(int u)
{
	Ins(rt[u],0,n,Line(-(__int128)A*c[u],(__int128)A*dep[u]*c[u]-B*c[u]));
	for(int i=0,v;i<trie[u].size();i++)
	if(v=trie[u][i])
	{
		dfs(v);
		Add(rt[u],Ask(rt[v],0,n,dep[v]));
		rt[u]=Merge(rt[u],rt[v],0,n);
	}
}
bool ed_;
signed main()
{
	cerr<<(&ed_-&st_)/1048576.0<<"Mib\n";
	read(n);read(A);read(B);
	for(int i=1,x;i<=n;i++)
	{
		scanf("%lld%lld",&c[i],&x);
		for(int j=1,y;j<=x;j++) scanf("%lld",&y),trie[i].push_back(y),dep[y]=dep[i]+1;
	}
	for(int i=1;i<=n;i++) ans0+=(__int128)A*c[i]*dep[i];
	dfs(1);
	write(ans0-Ask(rt[1],0,n,dep[1]));
}
```
