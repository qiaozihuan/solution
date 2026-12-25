## 分析

首先注意到，对于不在 cache 里的单词 $i$，我们显然只能用 $c_i\times dep_i\times a$ 的代价拼写它；而对于在 cache 中的单词，我们可以钦定必须用 $c_i\times(k_i\times a+b)$ 的代价拼写它，这样不影响答案（如果不使用 $b$ 更优，那么把它移除出 cache 显然不劣）。

于是考虑树上 dp，我们记初始花费 $ans_0=\sum c_i\times dep_i\times a$，考虑对使用 cache 能够节约的花费进行 dp，记 $f_{i,j}$ 表示在 $i$ 的子树中，要求从 $dep=j$ 处就能够提示出子树中字典序最小的串时，子树中最多能够节约的花费。

那么枚举是否把 $i$ 放入 cache 集合，有转移：

$$f_{i,j}\gets\max\{f_{son_{i,k},j}+\sum_{p>k} f_{son_{i,p},dep_{i}+1}\}$$

$$f_{i,j}\gets c_i\times ((dep_i-j)\times a-b)+\sum_p f_{son_{i,p},dep_i+1}$$

（其中注意每个 $f$ 都要与 $0$ 取 $\max$，因为子树内可以没有 cache 集合中的元素。）

考虑优化，我们把 $f_{i,j}$ 看成一个关于 $j$ 的函数 $F_i(j)$，那么第一种转移是令 $F_i(j)$ 对每个 $F_{son_i}(j)+c$ 取 $\max$，其中 $c$ 是常数；第二种转移是令 $F_{i}(j)$ 对一个一次函数取 $\max$。

想到李超线段树，只需支持插入一条直线（第二种转移），给一棵树全局加、合并若干棵树（第二种转移），以及查询某个横坐标处纵坐标 $\max$ （查询），使用支持合并/打全局加 tag 的动态开点李超线段树简单维护即可，时空复杂度都是优秀的 $O(n\log n)$。

## 代码

```cpp
/*
  author: honglan0301
  Sexy_goodier _ xiaoqing
 */
#include <iostream>
#include <cstring>
#include <algorithm>
#include <cstdio>
#include <cctype>
#include <queue>
#include <map>
#include <unordered_map>
#include <cstdlib>
#include <ctime>
#include <vector>
#include <cmath>
#include <random>
#include <set>
#include <bitset>
#include <assert.h>
using namespace std;

// 快读板子

#define mp make_pair
#define pb push_back
#define fi first
#define se second
#define int long long
#define ull unsigned long long
#define mod 998244353
mt19937 rnd(time(0));
mt19937_64 rndl(time(0));

int n,a,b,c[200005],k[200005],u,dep[200005];
vector <int> e[200005];

struct tree1
{
	int ls,rs,num,tagadd;
}tree1[10000005];
int rt[200005],cntd1,k1[20000005],b1[20000005],cntx;

#define ls1(x) tree1[x].ls
#define rs1(x) tree1[x].rs
#define n1(x) tree1[x].num
#define tg(x) tree1[x].tagadd
#define md(x,y) ((x+y)>>1)
#define gety1(u,x) (k1[(u)]*(x)+b1[(u)])

void czad(int k,int p) {tg(p)+=k; cntx++; k1[cntx]=k1[n1(p)]; b1[cntx]=b1[n1(p)]+k; n1(p)=cntx;}
void push_down(int p)
{
	if(tg(p))
	{
		if(ls1(p)) czad(tg(p),ls1(p));
		if(rs1(p)) czad(tg(p),rs1(p)); tg(p)=0;
	}
}
void cz1(int l,int r,int u,int &p)
{
	//cout<<l<<" "<<r<<" "<<p<<" "<<u<<" "<<k1[u]<<" "<<k2endl;
	if(!p) {p=++cntd1; n1(p)=u; return;}
	int mid=md(l,r); if(gety1(u,mid)>gety1(n1(p),mid)) swap(u,n1(p)); push_down(p);
	if(gety1(u,l)>gety1(n1(p),l)) cz1(l,mid,u,ls1(p));
	if(gety1(u,r)>gety1(n1(p),r)) cz1(mid+1,r,u,rs1(p));
}
void merge(int l,int r,int q,int &p)
{
	if(!p||!q) {p+=q; return;}
	int mid=md(l,r); push_down(p); push_down(q);
	merge(l,mid,ls1(q),ls1(p)); merge(mid+1,r,rs1(q),rs1(p));
	cz1(l,r,n1(q),p);
}
int ask1(int l,int r,int x,int p)
{
	if(!p) return -1000000000000000000; if(l==r) return gety1(n1(p),x);
	int mid=md(l,r),nans=gety1(n1(p),x); push_down(p);
	if(mid>=x) nans=max(nans,ask1(l,mid,x,ls1(p))); else nans=max(nans,ask1(mid+1,r,x,rs1(p))); return nans;
}

void dfs(int x,int fat)
{
	vector <int> mx;
	for(auto i:e[x]) dfs(i,x),mx.pb(max(0ll,ask1(0,n,dep[x]+1,rt[i]))); int na=0;
	for(int i=(int)e[x].size()-1;i>=0;i--) 
	{
		czad(na,rt[e[x][i]]),merge(0,n,rt[e[x][i]],rt[x]),na+=mx[i];
	}
	cntx++; k1[cntx]=-a*c[x]; b1[cntx]=a*dep[x]*c[x]-c[x]*b+na; cz1(0,n,cntx,rt[x]);
	//cout<<x<<" "<<na<<" "<<ask1(0,10000000,dep[x],rt[x])<<" "<<k1[cntx]<<" "<<b1[cntx]<<endl;
}//

signed main()
{
	cin>>n>>a>>b;
	for(int i=1;i<=n;i++) {cin>>c[i]>>k[i]; for(int j=1;j<=k[i];j++) cin>>u,dep[u]=dep[i]+1,e[i].pb(u);}
	int ans=0; for(int i=1;i<=n;i++) ans+=dep[i]*c[i]*a; dfs(1,1); 
	ans-=max(0ll,ask1(0,n,0,rt[1]));
	cout<<ans<<endl;
	//cout<<ans<<" "<<ask1(0,10000000,0,rt[1])<<endl;
}//
```
