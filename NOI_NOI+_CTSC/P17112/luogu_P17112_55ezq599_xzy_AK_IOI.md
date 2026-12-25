数论太困难了 qwq。。


#### 思路分析

考虑全局怎么做，发现其形如 $\gcd(x\times b_i + a_i)$ 的形式，每次询问 $x \leftarrow x+1$，考虑将答案化为与 $x$ 不怎么相关的形式，即到最后一步在去算 $x$，发现 $\gcd(k_1\times x+a_1,k_2\times x+a_2)$ 可以用辗转相除法计算，具体地：


$$\gcd(k_1\times x+a_1,k_2\times x+a_2)=\gcd(k_2\times x+a_2,k_1\bmod k_2 \times x+(a_1-\lfloor \frac{k_1}{k_2} \rfloor\times a_2))$$


如此循环直至 $k_2=0$，将其化为 $\gcd(k\times x+a,c)$ 的形式，而同理 $\gcd(\gcd(k_1\times x+a_1,c_1),\gcd(k_2 \times x +a_2,c_2))$ 也可以化为 $\gcd(k \times x+a)$ 的形式，将式子拆开，则其等于 $\gcd(k_1\times x+a_1,k_2 \times x +a_2,c_1,c_2)$，将前面一项化为 $\gcd(k\times x+a,c)$ 的形式后与后面两项合并。


这样我们就可以求出 $1\sim n$ 的通解形式然后对于每一个 $x$ 直接代入即可。

考虑区间修改区间查询怎么做，发现其具有结合律，考虑线段树，具体地，对线段树上每一个点，设 $f(x)=\gcd(k \times x+a,c)$，代表当这个点的操作数量达到 $x$ 时的答案，但由于可能左右儿子的当前的 $x$
 不同导致无法维护，于是考虑将 $x$ 的贡献偏移到 $c$ 中，具体地，当 $x \leftarrow x+1$ 时，$c\leftarrow c+k$ 即可，维护懒标记记录有几个 $x$ 的增量未下传，这样求答案时代入 $x=0$ 即可。


#### 完整代码

```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=1e6+10;
const int M=31;
const int inf=1e18;
const int mod=1e9+7;
struct node{
	int l,r;
	int tag;
	int k,a,c;//gcd(kx+a,c)
}tr[N<<2];
struct T{
	int k,a,c;
};
int n,q,l,r,op,t;
int a[N],b[N];
int gcd(int a,int b){
	return b==0?a:gcd(b,a%b);
}
T gcd2(int k1,int a1,int k2,int a2){
//	cout<<k1<<' '<<a1<<' '<<k2<<' '<<a2<<'\n';
	if (!k2){
		return {k1,a1,a2}; 
	}
	else{
		return gcd2(k2,a2,k1%k2,a1-(k1/k2)*a2);
	}
}
void addtag(int p,int d){
	tr[p].a+=d*tr[p].k;
	tr[p].tag+=d;
}
void pushdown(int p){
	addtag(ls(p),tr[p].tag);
	addtag(rs(p),tr[p].tag);
	tr[p].tag=0;
}
T merge(T x,T y){
	T t=gcd2(x.k,x.a,y.k,y.a);
	t.c=gcd(t.c,gcd(x.c,y.c));
	return t;
}
void pushup(int p){
	int k1=tr[ls(p)].k,k2=tr[rs(p)].k;
	int a1=tr[ls(p)].a,a2=tr[rs(p)].a;
	int c1=tr[ls(p)].c,c2=tr[rs(p)].c;
	T t=gcd2(k1,a1,k2,a2);
	t.c=gcd(t.c,gcd(c1,c2));
	tr[p].k=t.k;
	tr[p].a=t.a;
	tr[p].c=t.c;
}
void build(int l,int r,int p){
	tr[p].l=l;tr[p].r=r;
	tr[p].k=tr[p].a=tr[p].c=0;
	tr[p].tag=0;
	if (l==r){
		tr[p].k=b[l];
		tr[p].a=a[l];
		tr[p].c=0;
		return;
	}
	int mid=(l+r)>>1;
	build(l,mid,ls(p));
	build(mid+1,r,rs(p));
	pushup(p);
}
void update(int p,int l,int r){
//	cout<<p<<' '<<l<<' '<<r<<'\n';
	if (l<=tr[p].l && tr[p].r<=r){
		addtag(p,1);
		return;
	}
	pushdown(p);
	int mid=(tr[p].l+tr[p].r)>>1;
	if (l<=mid) update(ls(p),l,r);
	if (mid+1<=r) update(rs(p),l,r);
	pushup(p);
}
T query(int p,int l,int r){
//	cout<<p<<' '<<l<<' '<<r<<'\n';
	if (l<=tr[p].l && tr[p].r<=r){
		return {tr[p].k,tr[p].a,tr[p].c};
	}
	pushdown(p);
	int mid=(tr[p].l+tr[p].r)>>1;
	if (l<=mid && mid+1<=r) return merge(query(ls(p),l,r),query(rs(p),l,r));
	else if (l<=mid) return query(ls(p),l,r);
	else return query(rs(p),l,r);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>t;
	while (t--){
		cin>>n>>q;
		F(i,1,n) cin>>a[i];
		F(i,1,n) cin>>b[i];
		build(1,n,1);
		while (q--){
			cin>>op>>l>>r;
			if (op==1){
				update(1,l,r);
			}
			else{
				T t=query(1,l,r);
				cout<<labs(gcd(t.a,t.c))<<'\n';
			}
		}
	}
	return 0;
}
```
