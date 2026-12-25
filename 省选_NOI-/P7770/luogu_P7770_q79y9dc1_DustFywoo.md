### 思路

首先应该发现绝对值是一个非常难以直接处理的函数，于是我们应该考虑将 $x$ 进行分类讨论，由此来观察性质。

不妨设 $f_{x,i}$ 为当丑值为 $x$ 时，$|x-a_{i}|\times |x-a_{i+1}|$ 的表达式。

不难发现以下两种情况：

- 当 $x\le \min(a_{i},a_{i+1})$ 或 $\max(a_{i},a_{i+1})\le x$ 时，$\displaystyle f_{x,i}=x^{2}-(a_{i}+a_{i+1})\times x+ a_{i}\times a_{i+1}$

- 当 $\min(a_{i},a_{i+1})\le x\le \max(a_{i},a_{i+1})$ 时，$\displaystyle f_{x,i}=-x^{2}+(a_{i}+a_{i+1})\times x-a_{i}\times a_{i+1}$

容易看到，两者互为相反数。

这又有什么用呢？

如果原序列是一个递增的序列的话，我们不妨设当前 $a_{i-1}\le x\le a_{i}$，那么此时的 $f_{x}$ 就是一个这样的序列：它的前面一直到 $f_{x,i-2}$ 以及从 $f_{x,i}$ 到后面的形式都是一样的，只有 $f_{x,i-1}$ 与它们的形式是互为相反数的。

然后我们将 $x$ 变大一点，让 $a_{i}\le x\le a_{i+1}$，然后观察发现，此时的 $f_{x}$ 就是这样的序列：它的前面一直到 $f_{x,i-1}$ 以及从 $f_{x,i+1}$ 到后面的形式都是一样的，只有 $f_{x,i}$ 与它们的形式是互为相反数的。

看看两者前后对比，你发现了什么？

没错，当 $x$ 的大小恰好超过原先的区间，到达了下一个区间后，它所对应的 $f_{x}$ 序列只有两个地方发生了改变，就是 $f_{x,i-1}$ 和 $f_{x,i}$，并且它们都是只有正负号发生了变化。

所以，不妨将原序列从小到大排序后的序列称为 $b$ 序列。

我们可以开 $n$ 棵线段树，其中第 $i(1\le i\le n-1)$ 棵线段树表示当丑值 $x$ 满足 $b_{i}\le x\le b_{i+1}$ 时它对应的 $f_{x}$ 序列。

更具体的，第 $i$ 棵线段树的区间 $[l,r]$ 记录的是从 $l$ 到 $r+1$ 的 $f_{x}$ 值（主要是为了防止叶子节点存不了东西），这里记录二次项系数、一次项系数和常数就可以了。

第 $0$ 棵线段树则表示 $x\le b_{1}$，即小于所有数。

当然，这样的空间是 $\Theta(n^{2})$ 的，考虑优化。

由上面的分析可以得到，第 $i$ 棵线段树对应的 $f_{x}$ 其实可以几乎完全照抄第 $i-1$ 棵的，只有两个地方需要考虑改变它们的正负号，这启示我们使用可持久化线段树。

那么其实就解决了，查询的时候二分 $x$ 所属的线段树即可。

记得管理空间，防止溢出和越界。

### Code

```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define FOR(i,a,b) for(int i=(int)(a);i<=(int)(b);i++)
#define V vector
#define pb push_back
const int N=3e5+10;
const int mod=1e9+7;
struct node{
	int ls,rs;
	ll a,b,c;//二次项，一次项，常数 
}a[N*50];
int tot=0,root[N];
#define mid ((l+r)>>1)
void push_up(int x){
	a[x].a=(0ll+a[a[x].ls].a+a[a[x].rs].a)%mod;
	a[x].b=(0ll+a[a[x].ls].b+a[a[x].rs].b)%mod;
	a[x].c=(0ll+a[a[x].ls].c+a[a[x].rs].c)%mod;
}
int val[N];
void build(int &x,int l,int r){
	x=++tot;
	if(l==r){
		a[x].a=1ll;
		a[x].b=((0ll-val[l]-val[l+1])%mod+mod)%mod;
		a[x].c=1ll*val[l]*val[l+1]%mod;
		return;
	}
	build(a[x].ls,l,mid);
	build(a[x].rs,mid+1,r);
	push_up(x);
}
void update(int &x,int last,int l,int r,int pos){
	x=++tot;a[x]=a[last];
	if(l==r){
		a[x].a=(mod-a[x].a)%mod;
		a[x].b=(mod-a[x].b)%mod;
		a[x].c=(mod-a[x].c)%mod;
		return;
	}
	if(pos<=mid) update(a[x].ls,a[last].ls,l,mid,pos);
	else update(a[x].rs,a[last].rs,mid+1,r,pos);
	push_up(x);
}
node query(int x,int l,int r,int L,int R){
	if(l>=L&&r<=R) return a[x];
	if(R<=mid) return query(a[x].ls,l,mid,L,R);
	if(L>mid) return query(a[x].rs,mid+1,r,L,R);
	node ans,al=query(a[x].ls,l,mid,L,R),ar=query(a[x].rs,mid+1,r,L,R);
	ans.a=((0ll+al.a+ar.a)%mod+mod)%mod;
	ans.b=((0ll+al.b+ar.b)%mod+mod)%mod;
	ans.c=((0ll+al.c+ar.c)%mod+mod)%mod;
	return ans;
}
struct LLS{
	int val,id;
	friend bool operator <(const LLS &l,const LLS &r){
		return l.val<r.val;
	}
}b[N];
int num[N];
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);
	int n,m;cin>>n>>m;
	FOR(i,1,n){
		cin>>val[i];
		b[i]={val[i],i};
	}
	sort(b+1,b+1+n);
	build(root[0],1,n-1);
	FOR(i,1,n){
		num[i]=b[i].val;
		root[i]=root[i-1];
		if(b[i].id>1) update(root[i],root[i],1,n-1,b[i].id-1);
		if(b[i].id<n) update(root[i],root[i],1,n-1,b[i].id);
	}
	int lastans=0;
	while(m--){
		int l,r,x;cin>>x>>l>>r;
		x^=lastans;l^=lastans;r^=lastans;
		x=(x%mod+mod)%mod;
		int idx=upper_bound(num+1,num+1+n,x)-num-1;
		node lls=query(root[idx],1,n-1,l,r-1);
		int pow2=1ll*x*x%mod*lls.a%mod;
		pow2=(pow2+mod)%mod;
		int pow1=1ll*x*lls.b%mod;
		pow1=(pow1+mod)%mod;
		int pow0=lls.c%mod;
		pow0=(lls.c+mod)%mod;
		lastans=((pow2+pow1)%mod+pow0)%mod;
		cout<<lastans<<"\n";
	}
	return 0;
}
```
