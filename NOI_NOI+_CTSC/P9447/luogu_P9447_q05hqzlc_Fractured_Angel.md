这题好难。

考虑倒序处理，将每座桥按 $d$ 降序处理。

先算出没有桥时的答案。然后设 $f_i$ 为处于线 $i$，经过目前已经处理的所有桥，到达 $s$ 的答案。

最开始我们没有桥，所以初始状态就是圆环上距离。考虑倒序处理一座桥 $(u,v)$，由于碰到桥必须过去，$u$ 上的蜘蛛去 $v$，$v$ 上的蜘蛛去 $u$，相当于将方案换成另一边的，所以过桥实际上是交换答案。

考虑迭代处理交换答案的影响。过桥后，还可以添加一些新的桥。假设当前在 $i$，枚举要走到 $j$ 并换成 $j$ 的方案，可以写成 $f_i= \min_j (f_j+d(i,j))$。

这有个性质：由于相邻的线可以直接建桥到达，所以相邻的 $f$ 相差不会超过 $1$。定义 $dif_i=f_{(i+1) \bmod n}-f_i$，则 $dif_i \in \{-1,0,1\}$。所以只需要讨论这三种情况。

讨论相邻的 $u,v$，$dif_u=0$ 时，$f_u=f_v$，交换了还是一样，不用管。

$dif_u=1$ 时，$f_u+1=f_v$。交换前是这样：

$$
{u} \quad v \\

 x \quad x+1 
$$

交换后：

$$
  {u} \quad v  \\

x+1 \quad  x
$$

这样就是 $f_u$ 尝试增加 $1$，$f_v$ 尝试减少 $1$。然后再迭代计算。

这样可能导致相邻点的 $dif$ 超过 $1$，从而会影响相邻点的 $f$。举个例子，这是一个连续的 $dif=1$ 的子段：

$$
v \quad v+1 \quad v+2 \quad \cdots \quad \\

x+1 \quad x+2 \quad x+3 \quad \cdots \quad
$$

现在 $f_v$ 减少了 $1$：

$$
v \quad v+1 \quad v+2 \quad \cdots \quad \\

x \quad x+1 \quad x+2\quad \cdots \quad
$$

可以发现，$-1$ 沿着 $dif=1$ 的连续斜坡扩散。那么什么时候停止呢？当某个 $dif$ 不为 $1$ 时不会导致相邻点的 $dif$ 超过 $1$，也就不会扩散。所以我们沿着顺时针找到第一条 $dif \neq 1$ 的桥就行了。环形加用脚维护，找桥用 `set` 维护即可。

那么 $f_u$ 什么时候会升高呢？当 $dif_{u-1 \bmod n}=1$ 时，升高了就会导致相邻差超过 $1$，可以再建一座桥，从而不会升高。所以 $f_u$ 升高当且仅当 $dif_{u-1 \bmod n} \neq 1$。

$dif_i=-1$ 的情况是对称的，维护方式差不多，就不细讲了。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define fr for
// #define int long long
#define lglg long long
using namespace std;

inline int read(){
	int x=0,f=0;char ch=getchar();
	while(ch<'0'||ch>'9'){f|=ch=='-';ch=getchar();}
	while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
	return f?-x:x;
}
const int N=5e5+7;

#define pii pair<int,int>
#define fi first
#define se second
#define mp make_pair
int n,m,s;
namespace fwt{
	int tr[N];
	#define lb(x) (x&(-x))
	void add(int x,int k){x++;
		while(x<N){
			tr[x]+=k;x+=lb(x);
		} 
	}
	void add(int l,int r,int k){
		add(l,k);add(r+1,-k);
	}
	int qry(int x){
		int res=0;x++; 
		fr(;x;x-=lb(x))res+=tr[x];
		return res;
	}
	void addcycle(int l,int r,int k){
		if(l<=r)add(l,r,k);
		else{
			add(l,n-1,k);
			add(0,r,k);
		}
	}
}
int dif[N],g[N];
set<int>s1,s2;
__inline void upd(int x,int k){
	if(dif[x]!=1)s1.erase(x);
	if(dif[x]!=-1)s2.erase(x);
	dif[x]=k;
	if(dif[x]!=1)s1.insert(x);
	if(dif[x]!=-1)s2.insert(x);
}

struct node{
	int id,d,t;
}a[N];

inline bool cmp(node _,node __){
	return (_.d>__.d);
}

pii cand[N];int len;

__inline void addedge(int x,int k){
	fr(int i=1;i<=len;i++){
		if(cand[i].fi==x)return void(cand[i].se+=k);
	}
	cand[++len]=mp(x,k);
}

signed main(){
//	freopen("4.in","r",stdin);
//	freopen("11.out","w",stdout);
	n=read(),m=read(),s=read()-1;
	fr(int i=1;i<=m;i++){
		a[i].d=read();
		a[i].t=read()-1;
	}
	sort(a+1,a+1+m,cmp);
	fr(int i=0;i<n;i++){
		g[i]=min(abs(i-s),n-(abs(i-s)));
		fwt::add(i,i,g[i]);
	}
	fr(int i=0;i<n;i++){
		dif[i]=g[(i+1)%n]-g[i];
		if(dif[i]!=1)s1.insert(i);
		if(dif[i]!=-1)s2.insert(i);
	}
	fr(int i=1;i<=m;i++){
		int u=a[i].t,v=(u+1)%n;
		if(dif[u]==0)continue;len=0;
		switch(dif[u]){
			case 1:{
				auto it=s1.lower_bound(v);
				if(it==s1.end()){
					it=s1.begin();
				}
				int r=*it;
				int ad=(dif[(u-1+n)%n]!=1);
				fwt::addcycle(v,r,-1);
				addedge(u,-1);
				addedge(r,1);
				if(ad){
					fwt::addcycle(u,u,1);
					addedge(u,-1);
					addedge((u-1+n)%n,1);
				}
				break;
			}
			case -1:{
				auto it=s2.lower_bound(u);
				if(it==s2.begin()){
					it=--s2.end();
				}
				else it--;
				int p=*it;
				int l=(p+1)%n;
				
				int ad=(dif[v]!=-1);
				fwt::addcycle(l,u,-1);
				addedge(u,1);
				addedge(p,-1);
				if(ad){
					fwt::addcycle(v,v,1);
					addedge(u,1);
					addedge(v,-1);
				}
				break;
			}
		}
		fr(int i=1;i<=len;i++){
			int e=cand[i].fi,d=cand[i].se;
			if(d)upd(e,dif[e]+d);
		}
	}
	fr(int i=0;i<n;i++){
		printf("%d\n",fwt::qry(i));
	}
	return 0;
}/*
7 5 6
2 1
4 3
6 3
8 7
10 5

4 4 2
1 1
2 2
3 3
4 4

*/
```

:::
