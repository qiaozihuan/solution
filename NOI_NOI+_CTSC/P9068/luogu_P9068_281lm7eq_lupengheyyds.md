设 $x_i$ 表示 $i$ 在序列中的第一个位置，$y_i$ 表示 $i$ 在序列中的最后一个位置。那么一个本质不同逆序对可以表示为 $i<j\land y_i>x_j$。

还要考虑修改，一次修改操作只会改变 $O(1)$ 个元素的值，但这使得每个元素有的“生效时间”。

设 $(i,x_i,y_i,t_i,t'_i)$ 表示一个生效时间为 $[t_i,t']$ 的元素 $(i,x_i,y_i)$ 这太复杂了，考虑将他拆开。首先贡献在 $[t_i,t'_i]$ 可以改为两个后缀加减，然后把 $(x,y)$ 也拆开。

设 $(i,v_i,t,c=0/1,f=-1/1)$ ，表示一个对 $[t,q]$ 的时间加上 $f$ 的贡献的元素，当 $c=0$ 时，表示 $x_i=v_i$，否则表示 $y_i=v_i$。

两个元素之间产生贡献可以写作：

$$
\left\{\begin{aligned}
&i<j\\
&v_i>v_j\\
&c_i>c_j\\
\end{aligned}\right.
$$

然后对 $[\max(t_i,t_j),q]$ 加上 $f_if_j$。

拆 $\max$，在较大出更新答案即可，维护 $f$ 的和 +CDQ 就可以做了。

复杂度 $\mathcal O(n\log^2 n)$。

一些代码细节：

1. 如果最开始排序时按照颜色，难以避免贡献到自己的情况。
   
   所以最开始按照 $v$ 排序，把颜色放在树状数组或内部顺序，都是可以处理的。

2. $v$ 相同的时候，应该把 $c=1$ 的排在前面，以便更新。

## 代码：
```cpp
#include<bits/stdc++.h>
#define io ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
#define file(s) freopen(s".in","r",stdin),freopen(s".out","w",stdout)
//#define int long long 卡空间
#define double long double
#define lop(i,a,b) for(int i=a;i<=b;i++)
#define pol(i,a,b) for(int i=a;i>=b;i--)
#define mset(a,v) memset(a,v,sizeof a)
#define mcpy(a,b) memcpy(a,b,sizeof b)
#define myas(x) if(!(x))exit(1);
#define umap unordered_map
#define pb push_back
#define pc(x) __builtin_popcountll(x)
#define fi first
#define se second
using namespace std;
typedef unsigned long long ull;
typedef pair<int,int> pa;
typedef vector<int> vi;
#define DEBUG 
#ifndef DEBUG
#define cerr none
ofstream none("nul");
#endif
const int NN=1e5+5;
int n,q;
int x[NN],y[NN],a[NN];
struct Node{
	int i,v,t,c,f;
	bool operator<(const Node&b)const{
		if(v!=b.v)return v>b.v;
		return c>b.c;
	}
}ele[NN*10];int cnt;
set<int> s[NN];
inline void Erase(int col,int t){
	if(x[col]&&y[col]){
		ele[++cnt]={col,x[col],t,0,-1};
		ele[++cnt]={col,y[col],t,1,-1};	
		x[col]=y[col]=0;
	}
	return;
}
inline void Insert(int col,int t){
	if(s[col].empty())return;
	x[col]=*s[col].begin();
	y[col]=*s[col].rbegin();
	ele[++cnt]={col,x[col],t,0,1};
	ele[++cnt]={col,y[col],t,1,1};
}
struct BIT{
	int bitr[NN];
	inline void Add(int x,int v){
		x++;
		for(;x<=n+1;x+=x&-x)bitr[x]+=v;
		return;
	}
	inline int Ask(int x){
		x++;
		int sum=0;
		for(;x;x-=x&-x)sum+=bitr[x];
		return sum;
	}
	inline int Sum(int l,int r){
		l++,r++;
		int ans=0;
		l--;
		while(r>l){
			ans+=bitr[r];
			r-=r&-r;
		}
		while(r<l){
			ans-=bitr[l];
			l-=l&-l;
		}
		return ans;
	}
}T;
long long cf[NN];
void CDQ(int l,int r){//一开始按照v倒序排序 
	if(l==r)return;
	int mid=l+r>>1;
	CDQ(l,mid),CDQ(mid+1,r);
	//已经按照t升序排列 
	int R=l;
	lop(i,mid+1,r){
		for(;R<=mid&&ele[R].t<=ele[i].t;R++)
			if(ele[R].c)T.Add(ele[R].i,ele[R].f);
		if(!ele[i].c)cf[ele[i].t]+=ele[i].f*T.Ask(ele[i].i-1);
	}
	lop(i,l,R-1)if(ele[i].c)T.Add(ele[i].i,-ele[i].f);
	R=mid+1;
	lop(i,l,mid){
		for(;R<=r&&ele[R].t<ele[i].t;R++)
			if(!ele[R].c)T.Add(ele[R].i,ele[R].f);
		if(ele[i].c)cf[ele[i].t]+=ele[i].f*(T.Sum(ele[i].i+1,n));
	}
	lop(i,mid+1,R-1)if(!ele[i].c)T.Add(ele[i].i,-ele[i].f);
	inplace_merge(ele+l,ele+mid+1,ele+r+1,[&](Node a,Node b){return a.t<b.t;});//inplace_back需要一倍的额外空间 
	return; 
}
signed main(){
	io;cin>>n;
	lop(i,1,n){
		cin>>a[i];
		s[a[i]].insert(i);
	}
	lop(i,1,n)Insert(i,0);
	cin>>q;
	lop(i,1,q){
		int p,v;cin>>p>>v;
		if(a[p]==v)continue;
		Erase(a[p],i);
		s[a[p]].erase(p);
		Insert(a[p],i);
		a[p]=v;
		Erase(v,i);
		s[v].insert(p);
		Insert(v,i);
	}
	sort(ele+1,ele+1+cnt);
	CDQ(1,cnt);
	lop(i,1,q)cf[i]+=cf[i-1];
	lop(i,0,q)cout<<cf[i]<<"\n";
	return 0;
}
```
