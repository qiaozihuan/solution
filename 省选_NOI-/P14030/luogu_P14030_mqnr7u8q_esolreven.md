应该是比较优雅的写法。

1. 考虑性质 A：

显然是能连则连，则直接构造降序的 $p$ 即可。

2. 考虑性质 B：

这种情况下要尽量少连又要保证连通，至少需要 $n-1$ 个逆序对，且我们希望花费的代价尽量是比较大的。其实这两个条件都可以构造出来。

如果 $a_n=\max\limits_{i=1}^n a_i$，那你可以令 $p_n=1$，然后前面升序，显然最优。受上述启发，我们先找最大的 $a_k$，构造 $1 \sim k-1$ 升序且 $p_k<p_1$，这一部分就等价于缩成一个块了。然后再找第二大的 $a_w$ 且 $w>k$，$k+1 \sim w-1$ 都要与 $w$ 分别构造一组逆序，且 $[1,k]$ 这个大的连通块内也要选**一个**代表元与 $w$ 构造逆序。后面以此类推。这样显然答案最优，且一定能构造出这样的 $p$。

然后如果要证明为什么一定存在 $p$ 的话，你考虑逆向构造 $p$，即所有有用的关键点 $k$ 分成若干个块，那么逆序对 $(i,j)$ 的 $j$ 一定都是关键点，其余点的逆序数都为 0。那你 $p_j$ 等价于求当前的全局第 $x$ 大，且这个 $x$ 一定满足 $x \le j$（极端情况是 $j$ 是第一个关键点，此时取等），所以这个 $x$ 是一定找的出的。

实现这个过程的话用优先队列维护贪心过程，写一个线段树上二分就可以找全局第 $x$ 大了。

3. 再考虑一般情况：

其实此时与性质 B 基本一致了。

比较显然的一点是，如果 $a_i<0$ 且存在 $i<j,a_j \ge 0$，$i$ 的逆序个数为 0。所以这些负数都不用管。

记 $cnt_i$ 表示 $i$ 左边比它大的个数，即左边与 $i$ 形成的逆序个数。则若 $a_i \ge 0$，令 $cnt_i=i-1$。否则，剩下的负数都是后缀，那此时等价于前面有一个大的连通块，跟性质 B 一样写即可。那这个显然也是可以构造出来的，因为没用的负数的 $cnt$ 都是 $0$。

代码非常好写，复杂度 $O(n \log n)$。

参考代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 200005
#define LL long long
#define pii pair<int,int>
#define fi first
#define se second 
int n,m,i,j,t,x,a[N],f[N],cnt[N];
LL ans;
std::priority_queue<pii>q;
std::set<int>s;
struct seg{
	int d[N<<2];
	void build(int l,int r,int p){
		if(l==r){
			d[p]=1;
			return;
		}
		int mid=(l+r)>>1;
		build(l,mid,p<<1),build(mid+1,r,p<<1|1);
		d[p]=d[p<<1]+d[p<<1|1];
	}
	void upd(int l,int r,int p,int k){
		if(l==r){
			d[p]=0;
			return;
		}
		int mid=(l+r)>>1;
		if(mid>=k) upd(l,mid,p<<1,k);
		else upd(mid+1,r,p<<1|1,k);
		d[p]=d[p<<1]+d[p<<1|1];
	}
	int qry(int l,int r,int p,int k){
		if(l==r) return l;
		int mid=(l+r)>>1;
		if(d[p<<1|1]>=k) return qry(mid+1,r,p<<1|1,k);
		else return qry(l,mid,p<<1,k-d[p<<1|1]);
	}
}tr;
int main(){
	scanf("%d",&t);
	while(t--){
		scanf("%d",&n);
		for(i=1;i<=n;i++) scanf("%d",&a[i]);
		for(i=1;i<=n;i++) q.push({a[i],i});
		int p=1;
		while(!q.empty()){
			x=q.top().se,q.pop();
			if(a[x]>=0) p=max(p,x),cnt[x]=x-1;
			else if(a[x]<0 && x>p) cnt[x]=x-p,p=x;
		}
		ans=0,tr.build(1,n,1);
		for(i=n;i>=1;i--){
			ans+=(LL)cnt[i]*(LL)a[i];
			f[i]=tr.qry(1,n,1,cnt[i]+1);
			tr.upd(1,n,1,f[i]),cnt[i]=0;
		}
		printf("%lld\n",ans);
		for(i=1;i<=n;i++) printf("%d ",f[i]);
		puts("");
	}
	return 0;
}
```
