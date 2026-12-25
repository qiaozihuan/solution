> 给定正整数数列 $a_1\sim a_N$。有 $Q$ 个操作：
>
> - `? k`：查询 $\displaystyle \sum_{1\le i\le N-k+1} \max(a_i,a_{i+1},\ldots,a_{i+k-1})$。
> - `+ k`：令 $a_k\gets a_{k}+1$。
>
> $1\le N,Q\le 5\times 10^5,1\le a_i\le 10^9$。

这个题绝对配得上**小清新**三个字。

下面设 $a$ 的上界为定值 $V$，实际实现可以设 $V=2\times 10^9$ 啥的都没问题。

第一步就挺难想到的：考虑拆 $\max\to \sum\limits_{i=1}^V [\max\ge i]\to V-\sum\limits_{1=1 }^V [\max<i]$。

这是因为显然 $\max<i$ 比 $\max\ge i$ 好做。此时：
$$
ans=(N-k+1)V-\sum_{i=1}^{N-k+1}\sum_{x=1}^V [\max(a_i,a_{i+1},\ldots,a_{i+k-1})<x]
$$

---

接下来肯定是拆 $\max$，对于每个 $x$ 考虑，考虑记 $b_i = [a_i \geq x]$。

设 $b$ 中相邻两个 $1$ 的距离分别为 $L_1\sim L_z$，特别的我们钦定 $b_0 = b_{n+1} = 1$。（注意下文 $L$ 均表示 $len$）

那么 $x$ 固定的时候和式就是 $\sum\limits_{i=1}^z \max(L_i - k + 1,0)$​。

维护这东西是经典的，记录 $L_i\le k$ 的个数和此时的 $\sum L_i$，两个树状数组维护即可。

由于只有 $a_k \leftarrow a_k + 1$ 的操作，即使 $\forall x$，每次也仅会改变 $O(1)$ 个 $L$​ 的值，修改是方便的。

---

但是此时有个**十分严重的问题**，你对于所有 $x$，维护初始的 $L$，数量级就至少已经是 $O(n^2)$ 了。

你如果要对值域扫描线降维也不是特别好做。

咋办呢？我们还是观察**支配点对**，合并类似状态。

我们注意到 $b$ 数组中**本质不同**的相邻两个 $1$ 的点对 $(i,j)$ 是 $O(n)$ 级别的。

具体的：对于每个 $a_i$，找到左/右第一个 $>a_i$ 的位置 $l,r$，则只需要考虑所有 $(l,i),(i,r)$ 点对的相邻状态即可。

对于一个点对 $(p,q)$，注意到使得他们为相邻 $1$ 的 $x\in [\min(a_p,a_q),\max(a_{p+1}\sim a_{q-1}))$。

给 $L=r-l+1$ 这个位置贡献 $\max(a_{l+1}\sim a_{r-1})-\min(a_l,a_r)$​ 这么多个即可。

---

修改你就线段树二分找左/右第一个 $\ge a_{k}+1$ 的数，把这个区间贡献删了，在算插入 $k$ 后的 $L$ 的贡献即可。

显然是 $O(1)$ 次的，同时在线段树上也要修改 $a_i\gets a_i+1$，修改后算贡献和初始一样放到树状数组上算。

复杂度 $O((N+Q)\log N)$。

**PS**：支配点对好多都是取和这题一样的 $pre_i$ 和 $suf_i$。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define ls w<<1
#define rs w<<1|1
#define lw l,m,ls
#define rw m+1,r,rs
#define fr(x) freopen(#x".in","r",stdin);freopen(#x".out","w",stdout);
using namespace std;
const int N=5e5+5,V=2e9;
int n,m,a[N],A[N<<2],t,b[N];
struct Bit
{
	LL a[N],b[N];
	inline void add(int w,LL x){
		for(LL y=w*x;w;w&=(w-1)) a[w]+=x,b[w]+=y;
	}
	inline LL ask(int w){
		LL s=0,S=0;
		for(int i=w;i<=n;i+=i&-i) s+=a[i],S+=b[i];
		return S-(w-1)*s;
	}
}B;
void bd(int l=0,int r=n+1,int w=1)
{
	if(l==r) return A[w]=a[l],void();
	int m=(l+r)>>1;bd(lw),bd(rw);
	A[w]=max(A[ls],A[rs]);
}
void upd(int p,int x,int l=0,int r=n+1,int w=1)
{
	if(l==r) return A[w]=x,void();
	int m=(l+r)>>1;p<=m?upd(p,x,lw):upd(p,x,rw);
	A[w]=max(A[ls],A[rs]);
}
int qry(int L,int R,int l=0,int r=n+1,int w=1)
{
	if(L<=l&&r<=R) return A[w];
	int m=(l+r)>>1,s=0;
	if(L<=m) s=max(s,qry(L,R,lw));
	if(m<R) s=max(s,qry(L,R,rw));
	return s;
}
int gl(int p,int x,int l=0,int r=n+1,int w=1)
{
	if(l>p||A[w]<x) return -1;
	if(l==r) return l;int m=(l+r)>>1;
	int t=gl(p,x,rw);return t==-1?gl(p,x,lw):t;
}
int gr(int p,int x,int l=0,int r=n+1,int w=1)
{
	if(r<p||A[w]<x) return -1;
	if(l==r) return l;int m=(l+r)>>1;
	int t=gr(p,x,lw);return t==-1?gr(p,x,rw):t;
}
signed main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];a[0]=a[n+1]=V;bd();
	b[t=1]=0;
	for(int i=1;i<=n+1;i++)
	{
		auto UPD=[&](){
			int l=b[t]+1,r=i-1;
			if(l<=r) B.add(r-l+1,min(a[l-1],a[r+1])-qry(l,r));
		};
		while(t&&a[i]>=a[b[t]]) UPD(),t--;
		if(t) UPD();b[++t]=i;
	}char op;
	for(int k;m--;)
	{
		cin>>op>>k;
		if(op=='?') cout<<(LL)V*(n-k+1)-B.ask(k)<<'\n';
		else
		{
			a[k]++;int L=gl(k,a[k])+1,R=gr(k,a[k])-1;
			upd(k,a[k]);B.add(R-L+1,-1);
			if(L<=k-1) B.add(k-L,1);
			if(k+1<=R) B.add(R-k,1);
		}
	}
	return 0;
}
```
