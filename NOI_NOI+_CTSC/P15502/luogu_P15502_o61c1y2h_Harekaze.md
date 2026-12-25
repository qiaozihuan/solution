最优策略是套路的。

记一个区间的逆序对个数为 $\operatorname{inv}(j,i)$。

而序列的最终态一定满足 $\operatorname{inv}(1,n)=0$。如果只有操作一的话，答案就是 $\operatorname{inv}(1,n)$，我们每次交换能消除一个逆序对。

但是这样的消除逆序对的速度太慢了，因此我们引入了操作二和三，它们一次消除的效率显然是更高的。

惯常策略是，将小于 $j$ 的数从大到小依次移到序列首，大于 $i$ 的数从小到大依次移到序列尾，最后中间的 $[j,i]$ 采用操作一做掉。

设一个数组 $a_{p_i}=i$，将逆序对关系放到值域上。

现在考虑一个 DP 转移 $f_i$，枚举 $j$，表示值域上 $[j,i]$ 的数字采用操作一，两侧的数字分别采用二和三的最小步数。简单转移 $f_i=\min_{1\leq j\leq i}\{\operatorname{inv}(j,i)+n-(i-j+1)\}$。这个 $\operatorname{inv}(j,i)$ 是可以直接莫队和树状数组均摊计算掉，现在我们做到了 $O(n^2\log n)$。

设 $w(j,i)=\operatorname{inv}(j,i)+n-(i-j+1)$，显然有：

$$\Delta_i w(j,i)=w(j,i+1)-w(j,i)=\operatorname{inv}(j,i+1)-\operatorname{inv}(j,i)+1$$

$$\Delta_j(\Delta_i w(j,i))=\operatorname{inv}(j+1,i+1)-\operatorname{inv}(j+1,i)-\operatorname{inv}(j,i+1)+\operatorname{inv}(j,i)$$

$$\operatorname{inv}(j+1,i+1)-\operatorname{inv}(j+1,i)=\sum\limits_{k=j+1}^{i}[a_k>a_{i+1}]$$

$$\operatorname{inv}(j,i+1)-\operatorname{inv}(j,i)=\sum\limits_{k=j}^{i}[a_k>a_{i+1}]$$

$$\to \Delta_j(\Delta_i w(j,i))=(\operatorname{inv}(j+1,i+1)-\operatorname{inv}(j+1,i))-(\operatorname{inv}(j,i+1)-\operatorname{inv}(j,i))\leq 0$$

因为 $w$ 的二阶混合差分非正，因此推出 $f_i$ 具有决策单调性，使用简易 LARSCH 可以优化到 $O(n\log^2n)$。

::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=5e5+5,INF=1e18;
ll n,ans,a[N],c[N],f[N],opt[N];
struct node
{
	ll l,r,sum,t[N],cnt[N];
	node():l(1),r(0),sum(0){memset(cnt,0,sizeof(cnt));}
	inline ll lowbit(ll x){return x&(-x);}
	inline void add(ll x,ll y){for(ll i=x;i<=n;i+=lowbit(i))t[i]+=y;}
	inline int query(ll x){ll res=0;for(ll i=x;i>0;i-=lowbit(i))res+=t[i];return res;}
	inline void addl(ll x){sum+=query(x-1),add(x,1);}
	inline void addr(ll x){sum+=(r-l)-query(x),add(x,1);}
	inline void dell(ll x){add(x,-1),sum-=query(x-1);}
	inline void delr(ll x){add(x,-1),sum-=(r-l+1)-query(x);}
	inline void move(ll L,ll R)
	{
		while(l>L)addl(c[--l]);
		while(r<R)addr(c[++r]);
		while(l<L)dell(c[l++]);
		while(r>R)delr(c[r--]);
	}
}Mo[2];
void check(int j,int i,int op)
{
	Mo[op].move(j,i);
	if(f[i]>Mo[op].sum+n-(i-j+1))f[i]=Mo[op].sum+n-(i-j+1),opt[i]=j;
}
void solve(int l,int r)
{
	int i=(l+r+1)>>1;
	for(int j=opt[l];j<=opt[r];j++)check(j,i,0);
	if(r>i)solve(l,i);
	for(int j=l+1;j<=i;j++)check(j,r,1);
	if(l<i)solve(i,r);
}
int main()
{
	scanf("%lld",&n),c[0]=n+1;
	for(ll i=1;i<=n;i++)scanf("%lld",&a[i]),c[a[i]]=i;
	memset(f,63,sizeof(f)),f[0]=0,solve(0,n),ans=*min_element(f+1,f+1+n);
	printf("%lld\n",ans);
	return 0;
}
```

::::
