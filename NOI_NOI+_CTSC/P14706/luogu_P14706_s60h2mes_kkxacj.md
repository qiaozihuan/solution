第一眼看错题了，不嘻嘻。

#### 思路

每个点的答案可以理解为是 $dep_i$ 加上充电花的额外花费 $ans_i$，$dep_i$ 表示 $i$ 到 $i$ 的最短路径距离，我们可以先求出 $f_i$ 表示 $i$ 号点到子树内最近的充电站需要花费的代价。

容易发现每个点 $i$ 要么是从祖先充一次电之后走下来，要么是直接从父亲走下来，并且祖先充电的地方一定是它子树内的。

原因也很显然，考虑一个点 $x$ 选择了子树外的地方充电，如果它自己是继承的父亲，那么就不看，也就是说看第一个在子树内充电之后再到子树外充电的，假设是到 $y$ 子树内的，那么对于 $y$ 来讲就是到了多个地方去充电，你注意到一个事情，如果 $f_y$ 就是 $x$ 到 $y$ 路径上的，那么显然我们不会在 $y$ 处看，否则由于 $f_y$ 是最小的，那么如果有其它的可以充电的地方，$f_y$ 一定也可以，那我完全没必要充多次电。

朴素做可以做到 $n^2$，进一步优化也很显然，我们分别求出到点 $i$ 最小的答案和电量，以及最小的在满足能满足电量不小于 $f_i$ 的最小答案，直接可持久化线段树单点加，单点删，区间查询最小值即可，两个点的距离你拆成 $dep_u-dep_v$，然后加入时电量额外加上 $dep_v$，查询时就是一个后缀查，单点删我直接写了个可重集删，反正常数和空间好像都写的有点大，代码仅供参考。

具体实现见代码

**code**
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define mid ((l+r)>>1)
#define getchar() (p1 == p2 && (p2 = (p1 = buf1) + fread(buf1, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
char buf1[1 << 23], *p1 = buf1, *p2 = buf1, ubuf[1 << 23], *u = ubuf;
namespace IO
{
	template<typename T>
	void read(T &_x){_x=0;ll _f=1;char ch=getchar();while(!isdigit(ch)) _f=(ch=='-'?-1:_f),ch=getchar();while(isdigit(ch)) _x=_x*10+(ch^48),ch=getchar();_x*=_f;}
	template<typename T,typename... Args>
	void read(T &_x,Args&...others){Read(_x);Read(others...);}
	const ll BUF=20000000;char buf[BUF],to,stk[32];ll plen;
	#define pc(x) buf[plen++]=x
	#define flush(); fwrite(buf,1,plen,stdout),plen=0;
	template<typename T>inline void print(T x){if(!x){pc(48);return;}if(x<0) x=-x,pc('-');for(;x;x/=10) stk[++to]=48+x%10;while(to) pc(stk[to--]);}
}
using namespace IO;
const ll N = 3e5+10,V = 4e14,inf = -1e16;
ll k,x,y,z,a[N],head[N],cnt,tot,f[N],ans[N],ans1[N],dep[N],tot1;
int n,root;
ll Ans[N],Ans1[N];
map<ll,int>mp;
struct w
{
	int to,nxt;
	ll z;
}b[N<<1];
multiset<ll>v[N];
struct w1
{
	int l,r;
	ll dat,id;//最小答案和对应的下标
}c[N*50];
inline void add(ll x,ll y,ll z)
{
	b[++cnt].nxt = head[x];
	b[cnt].to = y; b[cnt].z = z;
	head[x] = cnt;
}
void change(int &p,ll l,ll r,ll x,ll k)
{
	if(!p) p = ++tot,c[p].dat = k,c[p].id = x;
	if(c[p].dat > k) c[p].dat = k,c[p].id = x;
	if(l == r)
	{
		if(!mp[l]) mp[l] = ++tot1;
		v[mp[l]].insert(k);
		return;
	}
	if(x <= mid) change(c[p].l,l,mid,x,k);
	else change(c[p].r,mid+1,r,x,k);
}
void Del(int p,ll l,ll r,ll x,ll k)
{
	if(l == r)
	{
		v[mp[l]].erase(v[mp[l]].find(k));
		if(!v[mp[l]].size()) c[p].dat = -inf;
		else c[p].dat = *v[mp[l]].begin();
		return;
	}
	if(x <= mid) Del(c[p].l,l,mid,x,k);
	else Del(c[p].r,mid+1,r,x,k);
	if(c[p].l && c[p].r) 
	{
		if(c[c[p].l].dat < c[c[p].r].dat) c[p].dat = c[c[p].l].dat,c[p].id = c[c[p].l].id;
		else c[p].dat = c[c[p].r].dat,c[p].id = c[c[p].r].id;
	}
	else if(c[p].l) c[p].dat = c[c[p].l].dat,c[p].id = c[c[p].l].id;
	else c[p].dat = c[c[p].r].dat,c[p].id = c[c[p].r].id;
}
pair<ll,ll>D;
pair<ll,ll> query(int p,ll l,ll r,ll L,ll R)
{
	if(!p) return make_pair(-inf,-1);
	if(L <= l && r <= R) return make_pair(c[p].dat,c[p].id);
	if(L <= mid && mid < R) return min(query(c[p].l,l,mid,L,R),query(c[p].r,mid+1,r,L,R));
	if(L <= mid) return query(c[p].l,l,mid,L,R);
	return query(c[p].r,mid+1,r,L,R); 
}
void dfs1(int x,int y)
{
	f[x] = -inf; if(a[x] == 1) f[x] = 0;//最小花费 
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
			dep[b[i].to] = dep[x]+b[i].z,dfs1(b[i].to,x),f[x] = min(f[x],f[b[i].to]+b[i].z);
}
void dfs(int x,int y,ll S,ll z)
{
	if(x == 1) ans[1] = k,ans1[1] = 0;
	else
	{
		D = query(root,1,V,S,V);
		Ans[x] = k-f[x],Ans1[x] = query(root,1,V,S+f[x],V).first;
		ans[x] = D.second-S,ans1[x] = D.first;
		if(ans1[x] > ans1[y] && ans[y] >= z) ans1[x] = ans1[y],ans[x] = ans[y]-z;
		if(Ans1[x] > ans1[y] && ans[y] >= z+f[x]) Ans1[x] = ans1[y],Ans[x] = k-f[x];
		//直接继续走
		if(ans1[x] == -inf)
		{
			ans1[x] = -1;
			return;//后面肯定也是就不看了 
		}
	}
	if(Ans1[x] != -inf)	change(root,1,V,S+k-f[x],Ans1[x]+2*f[x]);//电，花费 
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
			dfs(b[i].to,x,S+b[i].z,b[i].z);
	if(Ans1[x] != -inf)	Del(root,1,V,S+k-f[x],Ans1[x]+2*f[x]);//电，花费 
}
bool ed;
signed main()
{
//	freopen("travel.in","r",stdin);
//	freopen("travel.out","w",stdout);
	read(n),read(k);
	for(int i = 1;i < n;i++) read(x),read(y),read(z),add(x,y,z),add(y,x,z); 
	for(int i = 1;i <= n;i++) read(a[i]);
	for(int i = 1;i <= n;i++) ans1[i] = -1;
	dfs1(1,0); dfs(1,0,0,0);
	for(int i = 2;i <= n;i++) 
	{
		if(ans1[i] != -1) ans1[i] += dep[i];
		print(ans1[i]),pc(' ');
	}
	flush();
	return 0;
}
```
