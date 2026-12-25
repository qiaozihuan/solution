省选前巩固一下整体二分。

我们猜一下结论：每次分考场分数为前 $k-1$ 大的各分一个考场，剩下分到第 $k$ 个考场。我们可以整体二分维护带修区间前 $k-1$ 大和（设区间前 $k-1$ 大和为 $t$，区间和为 $s$），每次的答案为 $\frac{t+\frac{s-t}{r-l+2-k}}{k}$。写一写发现这个结论是对的。

考虑证明：

钦定 $n$ 个数分别为 $x_1,x_2,x_3,...,x_n$，则最终的答案可以写成 $\sum_{i=1}^np_ix_i$ 的形式。

我们有：

> 1. $\frac{1}{k(n+1-k)}\le p_i\le\frac{1}{k}$。

证明：我们让单独第 $i$ 个人在一个考场，此时 $p_i$ 取最大值 $\frac{1}{k}$。由于我们最多让 $k-1$ 个人单独在一个考场，所以一个考场最多只能有 $n-k+1$ 个人，即占比最小为 $\frac{1}{k(n+1-k)}$。

> 2. $\sum_{i=1}^np_i=1$。

证明：对于第 $j$ 个考场，假设有 $c_j$ 个人，则这个考场的 $p_i=\frac{1}{c_jk}$，这个考场 $p_i$ 之和为 $\frac{1}{k}$。$k$ 个考场的 $p_i$ 之和为 $1$，即 $\sum_{i=1}^np_i=1$。

根据性质 $2$，我们可以把 $p_i$ 看做 $x_i$ 在结果中的占比。为了让结果最大，我们一定要让大数占比大。再根据性质 $1$，我们最多只能让前 $k-1$ 大的数占 $\frac{1}{k}$，则其他数占比为 $\frac{1}{k(n+1-k)}$，显然可以构造出。

代码（已通过 U390630 中的数据）：

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=1e6+5;
struct node{int id,l,r,k;long long sum,ans;}ask[N],as[N],q1[N];
struct node2{int x,id;}st[N];int top;
int a[N],ca[N],n,m,asktop,qid;
double ans[N];
template<typename S>class lowbit_tree{
	private:S a[N];
	public :inline S&operator[](int pos){return a[pos];}
	public :inline void add(int x,S v){while(x<=n)a[x]+=v,x+=x&(-x);}
	public :inline S query(int x){S s=0;while(x)s+=a[x],x^=x&(-x);return s;}
	public :inline void clear(){for(int i=n;i;a[i--]=0);}
};
lowbit_tree<int>t;
lowbit_tree<long long>s;
inline void solve(int l,int r,int L,int R){
	if(L>R)return;
	if(l==r){
		for(int i=L;i<=R;++i)if(ask[i].id)
		ans[ask[i].id]=(ask[i].ans+(ask[i].sum-ask[i].ans)*1.0/
		(ask[i].r-ask[i].l+2-as[ask[i].id].k))/as[ask[i].id].k;
		return;
	}
	int mid=(l+r)>>1,top1=L-1,top2=R+1;
	for(int i=L;i<=R;++i){
		if(ask[i].id){
			int x=t.query(ask[i].r)-t.query(ask[i].l-1);
			(ask[i].k<=x)?(q1[++top1]=ask[i]):(ask[i].k-=x,
			ask[i].ans+=s.query(ask[i].r)-s.query(ask[i].l-1),q1[--top2]=ask[i]);
		}else if(ask[i].sum<=mid)t.add(ask[i].l,ask[i].r),
		s.add(ask[i].l,ask[i].k),q1[++top1]=ask[i];
		else q1[--top2]=ask[i];
	}
	__builtin_memcpy(ask+L,q1+L,sizeof(node)*(R-L+1));
	reverse(ask+top1+1,ask+R+1);
	for(int i=L;i<=top1;++i)if(!ask[i].id)
	t.add(ask[i].l,-ask[i].r),s.add(ask[i].l,-ask[i].k);
	solve(l,mid,L,top1),solve(mid+1,r,top1+1,R);
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;++i)cin>>a[i],s[i]=ca[i]=a[i],st[++top]=node2{ca[i],i};
	for(int i=1;i<=n;++i)(i+(i&-i)<=n)?(s[i+(i&-i)]+=s[i]):1;cin>>m;
	for(int i=1;i<=m;++i){
		cin>>as[i].id;
		if(as[i].id==1)cin>>as[i].l>>as[i].r,s.add(as[i].l,-ca[as[i].l]+as[i].r),
		ca[as[i].l]=as[i].r,st[++top]=node2{ca[as[i].l],i+n};
		else cin>>as[i].l>>as[i].r>>as[i].k,as[i].sum=s.query(as[i].r)-s.query(as[i].l-1);
	}sort(st+1,st+top+1,[](node2&x,node2&y){return x.x>y.x;});
	for(int i=1;i<=top;++i)(st[i].id<=n)?(ca[st[i].id]=i):(as[st[i].id-n].sum=i);
	for(int i=1;i<=n;++i)ask[++asktop]=node{0,i,1,a[i],ca[i],0};
	for(int i=1;i<=m;++i){
		if(as[i].id==2)ask[++asktop]=node{i,as[i].l,as[i].r,as[i].k,as[i].sum,0};
		else ask[++asktop]=node{0,as[i].l,-1,-a[as[i].l],ca[as[i].l],0},
		ask[++asktop]=node{0,as[i].l,1,a[as[i].l]=as[i].r,ca[as[i].l]=as[i].sum,0};
	}
	s.clear(),t.clear();
	solve(1,top,1,asktop);
	for(int i=1;i<=m;++i)if(as[i].id==2)cout<<fixed<<setprecision(3)<<ans[i]<<'\n';
	return 0;
}
```
