分析题目中背包的性质，相当于 $\bmod {x^m-1}$ 意义下的多项式乘法，它可以支持 $\mathcal O(m)$ 插入、对位相加减、查询两个背包合并后的一个位置的值，以及 $\mathcal O(m^2)$ 的背包合并。$\mathcal O(m^2)$ 的操作太昂贵，因此不能使用。

由于只能进行一次二区间合并，因此考虑猫树分治，即把询问 $(l_1,r_1,l_2,r_2)$ 挂到猫树的一个节点处，使得该节点的 $mid$ 能把 $[l_1,r_1]$ 和 $[l_2,r_2]$ 分开。

先考虑 $l=r$ 的情况。此时需要知道 $[1,mid]\setminus l$ 和 $[mid+1,n]\setminus r$ 的背包信息。可以考虑缺一分治。

> 缺一分治：
>
> 有时候需要知道一个区间抠掉特定位置的**交换**半群信息并，而由于交换半群没有逆元因此不能直接做减法，同时只能支持插入元素、不能支持两个半群信息直接相加（否则记录前缀和和后缀和即可），这是就需要用到缺一分治。
>
> 假设当前分治区间为 $[l,r]$，记录分治区间外的半群信息并。把 $[mid+1,r]$ 分别插入到这些信息中，递归到 $[l,mid]$；把 $[l,mid]$ 分别插入到这些信息中，递归到 $[mid+1,r]$。设总区间长度为 $n$，只需要插入 $\mathcal O(n\log n)$ 次即可。

因此可以分别维护出 $[1,l)$ 和 $(r,n]$ 的背包，分别对 $[l,mid],[mid+1,r]$ 做一次缺一分治即可分别得出 $[1,mid]$ 和 $[mid+1,r]$ 中抠掉 $[l,mid]$ 或 $[mid+1,r]$ 的一个位置的背包，然后二区间合并求出背包的常数项即可。时间复杂度为 $\mathcal O(nm\log^2 n+qm)$。

当 $l\neq r$ 的情况也是类似的。套路地差分拆成查询 $[1,l],[r,n]$，即一个前缀和一个后缀。可以预处理原序列前缀 $[1,x]$ 中，抠掉 $[1,x]$ 的每一个位置的背包的对位相加，这是简单的。后缀也是同理。假设分治区间是 $[L,R]$，只需把预处理出的 $[1,l)$ 的信息加入 $[l,mid]$ 的元素，再用前缀和求出 $[1,mid]\setminus l',L\le l'\le l$ 的背包的和，两者相加就得到 $[1,mid]\setminus l',1\le l'\le l$ 的背包的和。对于右侧也是一样。此时的时间复杂度依然是 $\mathcal O(nm\log^2 n+qm)$。

:::info[卡常小技巧]
目前，截止到 2025-8-26，下列代码拿到最优解（总用时 $7.35$ 秒）。

1. 用数组代替 vector。
2. 递归传参时使用引用（即 `const note &`）。
3. 取模优化，求和时用 unsigned long long，由于 $(10^9+7)^2<2^{63}$，因此可以通过比较加了两数相乘后的和与原来的和哪个大来判断 unsigned long long 有无越界，而每越界一次相当于记录和的变量凭空减少了 $2^{64}\bmod (10^9+7)$，记录越界次数，最后加回来即可。（参考代码中 `operator &` 部分）。
:::

:::info[代码]
```cpp
const int N=10009,Q=1000099,M=200,moder=1e9+7; const ull $_$=582344008; // 2^64 % moder = $_$
int add(int x,int y) { return x+y>=moder?x+y-moder:x+y; } int Add(int &x,int y) { return x=x+y>=moder?x+y-moder:x+y; }
int sub(int x,int y) { return x<y?x-y+moder:x-y; } int Sub(int &x,int y) { return x=x<y?x-y+moder:x-y; }
int kuai(int a,int b) { ll rey=1,temp=a; for(;b;b>>=1) { if(b&1) rey=rey*temp%moder; temp=temp*temp%moder; } return rey; }
int merge(int &x,int y,int t) { return t==1?Add(x,y):Sub(x,y); }
int n,m,q,ans[Q]={}; pair<int,int> a[N];
struct Ask { short l,r,t; int num; }; vector<Ask> ask[N<<2];
struct note {
	int a[M];
	void clear() { __builtin_memset(a,0,m<<2); }
	friend note operator + (const note &a,const note &b) {
		note c; for(int i=0;i<m;++i) c.a[i]=add(a.a[i],b.a[i]);
		return c; }
	friend note operator - (const note &a,const note &b) {
		note c; for(int i=0;i<m;++i) c.a[i]=sub(a.a[i],b.a[i]);
		return c;  }
	friend note operator * (const note &a,const pair<int,int> &b) {
		if(b.first==-1) return a;
		note c=a; int i;
		for(i=0;i<m;++i)
			Add(c.a[i+b.first>=m?i+b.first-m:i+b.first],a.a[i]),
			Add(c.a[i+b.second>=m?i+b.second-m:i+b.second],a.a[i]);
		return c; }
	friend int operator & (const note &a,const note &b) {
		int i; ull ans=(ull)a.a[0]*b.a[0],o=0,ls;
		for(i=1;i<m;++i)
			ls=ans,ans+=(ull)a.a[i]*b.a[m-i],o+=ans<ls;
		ans=add(ans%moder,o*$_$%moder);
		return ans; }
	void operator += (const note &b) {
		for(int i=0;i<m;++i) Add(a[i],b.a[i]); }
	void operator -= (const note &b) {
		for(int i=0;i<m;++i) Sub(a[i],b.a[i]); }
	void operator *= (const pair<int,int> &b) {
		if(b.first==-1) return ;
		static int _[M]; int i;
		__builtin_memcpy(_,a,m<<2);
		for(i=0;i<m;++i)
			Add(a[i+b.first>=m?i+b.first-m:i+b.first],_[i]),
			Add(a[i+b.second>=m?i+b.second-m:i+b.second],_[i]);
	}
} one,zero,pre[N],suf[N],b[N],s[N];
void insert(int x,int l,int r,const Ask &q) {
	int mid=l+r>>1;
	if(q.l<=mid&&mid<q.r)
		return ask[x].push_back(q),void();
	if(q.r<=mid) insert(x<<1,l,mid,q);
	else insert(x<<1|1,mid+1,r,q);
	return ;
}
void dfs(int l,int r,const note &ex) {
	if(l==r) return b[l]=ex,void();
	int mid=l+r>>1,i; note _=ex;
	for(i=l;i<=mid;++i) _*=a[i];
	dfs(mid+1,r,_);
	for(_=ex,i=mid+1;i<=r;++i) _*=a[i];
	dfs(l,mid,_);
	return ;
}
void solve(int x,int l,int r,const note &L,const note &R) {
	if(l==r) return void();
	int mid=l+r>>1,i;
	note tL=L,tR=R,gL=pre[l-1],gR=suf[r+1];
	for(i=l;i<=mid;++i) tL*=a[i],gL*=a[i];
	for(i=mid+1;i<=r;++i) tR*=a[i],gR*=a[i];
	dfs(l,mid,L),dfs(mid+1,r,R);
	for(s[l]=b[l],i=l+1;i<=mid;++i) s[i]=s[i-1]+b[i];
	for(s[r]=b[r],i=r-1;i>mid;--i) s[i]=s[i+1]+b[i];
	for(auto q:ask[x]) merge(ans[q.num],(gL+s[q.l])&(gR+s[q.r]),q.t);
	solve(x<<1,l,mid,L,tR);
	solve(x<<1|1,mid+1,r,tL,R);
	return ;
}
int mian()
{
	// usefile("ss");
	int i,l1,r1,l2,r2; note tmp;
	read(n,m,q);
	for(i=2;i<=n+1;++i) read(a[i].first,a[i].second);
	a[1]=a[n+2]=make_pair(-1,-1);
	for(i=1;i<=q;++i) {
		read(l1,r1,l2,r2),++l1,++r1,++l2,++r2;
		insert(1,1,n+2,(Ask){r1,l2,1,i});
		insert(1,1,n+2,(Ask){l1-1,l2,-1,i});
		insert(1,1,n+2,(Ask){r1,r2+1,-1,i});
		insert(1,1,n+2,(Ask){l1-1,r2+1,1,i});
	}
	zero.clear(),one.clear(),one.a[0]=1;
	tmp=one,pre[0]=zero;
	for(i=1;i<=n+2;++i) pre[i]=pre[i-1]*a[i]+tmp,tmp*=a[i];
	tmp=one,suf[n+3]=zero;
	for(i=n+2;i;--i) suf[i]=suf[i+1]*a[i]+tmp,tmp*=a[i];
	solve(1,1,n+2,one,one);
	for(i=1;i<=q;++i) write(ans[i]);
	return 0;
}
```
:::
