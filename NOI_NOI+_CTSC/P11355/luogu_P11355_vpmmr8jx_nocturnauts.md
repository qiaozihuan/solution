实际上这道题有一个不使用整体二分的解决方案。

为了表述方便，我们称一个点为 $(f_i,c_i)$，一个操作为 $(F_i,C_i)$。

考虑我们现在要进行操作使得两个点 $x,y$ 的坐标满足 $x-y=0$。考虑如果我们同时分别选择点 $c_x,c_y$ 进行操作会对 $x-y$ 造成什么影响。根据题意，变换之后新的坐标 $x'=2c_x-x,y'=2c_y-y$ 出现，使得距离出现了 $x'-y'=2(c_x-c_y)-(x-y)$ 这一变化。考虑倒着从 $x-y=0$ 开始推导，因为最开始的距离 $0$ 取相反数不改变其值，因此我们可以对这个式子进行任意的反向。接下来我们就得到了一个事实：本题的解形如 $\sum_{i=1}^{n} \sum_{j=1}^{n} 2(c_i-c_j)x_{i,j} = x-y$ 这样的形式。

这样做，前面的系数是 $O(n^2)$ 个的。考虑如何减少项的数量。我们发现 $c_i-c_j=c_i-c_k+c_k-c_j$，也就是说，如果我们把 $c_i-c_j$ 视为边 $(i,j)$，则若 $(i,j),(j,k)$ 连通则 $(i,k)$ 也是连通的。那么我们只要这个操作图是一个连通图则我们可以凑出所有的操作。

考虑边最少的连通图，也就是生成树。我们希望合理选取生成树的边使得其边权最小。操作 $c_i-c_j$ 的代价是 $|f_i-f_j|$，则我们考虑按照 $f_i$ 把点 $(f_i,c_i)$ 排序，取相邻的点“连边”，这样可以得到边权最小的生成树。

考虑把排序后的 $c_i-c_{i+1}$ 操作记为 $(F_i,C_i)$。也就意味着有 $n-1$ 个操作。并且由于我们的点是按照 $f_i$ 排序的，询问时 $f_i$ 排序后的点的操作在操作序列上也是连续的区间，考虑如何解决区间询问。

对于一个询问 $(A,B,L,R)$，我们考虑先把 $L,R$ 对应的 $L',R'$ 二分查找出来，也就是第一个满足 $f_i \ge L$ 的点的编号和最后一个满足 $f_i \le R$ 的点的编号。如果可用的点的数量小于 $2$，因为 $A \neq B$，就不能进行有效的操作，就是无解的。

接下来记 $V=A-B$，则我们希望构造 $\sum_{i=L'}^{R'-1} 2C_ix_i=V$。根据裴蜀定理，这等价于 $2\gcd(C_{L'},C_{L'+1},\cdots,C_{R'-1})|V$。

当 $V$ 为奇数时，因为 $2$ 并不是 $V$ 的因数，因此是无解的。

反之，我们令 $V'=\frac{V}{2}$，原问题转换为 $\gcd(C_{L'},C_{L'+1},\cdots,C_{R'-1})|V'$。

为了使得方案被构造出来，我们需要找到一些单独的操作，将其合并为一个新的操作 $(F',C')$，使得 $C'$，也就是这些合并的操作的 $C_i$ 最大公因数，是 $V'$ 的因数，并且最小化这些操作的 $F_i$ 的最大值 $F'$。

由于出现了合并信息，我们考虑线段树。考虑线段树上节点的信息如何合并。

为了让费用尽可能小，而不是在原本序列上的子区间内找连续段，我们在合并左右两个子区间的时候先把两个区间的信息 $(F_x,C_x)$ 按照 $F_x$ 排序，而不是在原位置上操作。我们设一个在当前的节点上的操作 $(F_x,C_x)$ 为 $(\max(F_{p_1},F_{p_2},\cdots,F_{p_k}),\gcd(C_{p_1},C_{p_2},\cdots,C_{p_k}))$，也就是组成这个操作的原序列上的操作的代价的最大值，增加值的最大公因数。

我们在把这些操作按照代价 $F$ 排序之后，获得一个增加系数 $C$ 的最小化代价的操作方式就是按照前缀操作了（参考 Kruskal 算法的原理）。如果在和当前元素取最大公因数后前缀的 $C$ 值发生变化，则此时的前缀 $F$ 是达到当前的 $C$ 值在当前节点上所需的最小代价，我们把当前（也就是前缀用当前值更新后的）的 $(F_{0},C_{0})$ 记录在当前的节点里。

那么在区间查询的时候我们也是这样合并的。

下面分析这样操作的话，每个节点存储的“操作”的个数。由于 $C$ 值更新使用的是取最大公因数，因此 $C$ 值一旦更新就至少减半，因此线段树上每个节点的元素数量是 $O(\log A)$ 的，$A$ 表示值域。这样时空都是可以接受的。

具体实现的时候我们直接使用 `vector< pair<int,int> >` 可以同时实现排序和存储。

对于查询完毕之后所得的节点 $Z$，我们取出其中的“操作”，如果操作的 $C$ 值是 $V'$ 的因数，这个操作就是有效的。如果有效操作存在，记录有效操作的最小费用。反之，判定为无解。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
using namespace std;
typedef pair<int,int> pii;
const int N=1e5+10;
const int INF=1e18;
struct node{
	int c,f;
	bool operator<(const node &o)const{return f<o.f;}
}a[N];
int c[N],f[N],C[N],F[N],n,q;
struct SGT{
	vector<pii> vec;//(f,g)
}t[N<<2];
SGT pushup(SGT L,SGT R){
	vector<pii>tmp;tmp.clear();
	for(pii x:L.vec)tmp.push_back(x);
	for(pii x:R.vec)tmp.push_back(x);
	sort(tmp.begin(),tmp.end());
	int F=0,G=0;
	SGT Z;Z.vec.clear();
	for(pii x:tmp){
		F=max(F,x.first);
		int G0=__gcd(G,x.second);
		if(G!=G0)Z.vec.push_back(make_pair(F,G0)),G=G0;
	}
	return Z;
}
void build(int x,int L=1,int R=n-1){
	if(L==R){
		t[x].vec.push_back(make_pair(F[L],C[L]));
		return;
	}
	int mid=(L+R)>>1;
	build(ls(x),L,mid);build(rs(x),mid+1,R);
	t[x]=pushup(t[ls(x)],t[rs(x)]);
}
void CURSOR(int x,int L=1,int R=n-1){
	cout<<"NODE: "<<x<<' '<<L<<' '<<R<<'\n';
	for(pii i:t[x].vec)cout<<"COST: "<<i.first<<" VALUE: "<<i.second<<'\n';
	int mid=(L+R)>>1;
	if(L==R)return;
	CURSOR(ls(x),L,mid);
	CURSOR(rs(x),mid+1,R);
}
SGT qry(int x,int l,int r,int L=1,int R=n-1){
	if(l<=L&&R<=r)return t[x];
	int mid=(L+R)>>1;
	if(l<=mid && mid<r)return pushup(qry(ls(x),l,r,L,mid),qry(rs(x),l,r,mid+1,R));
	else if(l<=mid)return qry(ls(x),l,r,L,mid);
	else return qry(rs(x),l,r,mid+1,R);
}
void solve(){
	int A,B,L,R;cin>>A>>B>>L>>R;
	int V=(A-B);
	if(V&1){
		cout<<-1<<' ';
		return;
	}
	V>>=1;
	L=lower_bound(f+1,f+1+n,L)-f;
	R=upper_bound(f+1,f+1+n,R)-f-1;
	if(L>R){
		if(A==B)cout<<0<<' ';
		else cout<<-1<<' ';
		return;
	}
	if(L==R){
		if(A==B)cout<<0<<' ';
		else cout<<-1<<' ';
		return;
	}
	SGT Z=qry(1,L,R-1);
	int Ans=INF;
	for(pii x:Z.vec){
		if(!x.second)continue;
		if(V%x.second==0)Ans=min(Ans,x.first);
	}
	if(Ans==INF)Ans=-1;
	cout<<Ans<<' ';
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;++i)cin>>a[i].c;
	for(int i=1;i<=n;++i)cin>>a[i].f;
	sort(a+1,a+1+n);
	for(int i=1;i<=n;++i)c[i]=a[i].c,f[i]=a[i].f;
	for(int i=1;i<n;++i){
		C[i]=abs(a[i].c-a[i+1].c);
		F[i]=abs(a[i].f-a[i+1].f);
	}
	build(1);
	while(q--)solve();
	return 0;
}
/*
我们要学会使用类比思维，并仔细研究算法的思考过程和原理。
*/
```

[提交记录](https://www.luogu.com.cn/record/259308010)
