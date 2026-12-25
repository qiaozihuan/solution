读错题浪费一下午白想。/oh

----------

考虑第一步转化，画成折线之后容易发现好的序列等价于 $\min$ 在开头 $\max$ 在结尾。

那么我们考虑先把所有 $1$ 选上，然后考虑 $-1$ 的问题。

先尝试限制 $\min$ 在开头。毕竟开头必然是 $0$ 限制起来比较轻松。容易发现不能加入的 $-1$ 就是那些 $i$ 处是一个全新的**负**前缀 $\min$ 的位置。这是好理解的：考虑我们遇到第一个 $presum=-1$ 的时候肯定要把它删掉，此时后方所有折线全部往上挪一格，于是下次只有 $presum=-2$ 的时候才算数了。

考虑这个不太方便。进一步地其实我们可以发现这个所谓的**负**前缀 $\min$ 数量其实就是全局 $\min$ 的绝对值（全局 $\min$ 大于 $0$ 除外），因为开头就是 $0$，所以最小值的绝对值是多少就有多少个**负**前缀 $\min$。

然后考虑限制 $\max$ 在结尾。我们考虑先执行限制 $\min$ 在开头（即上一步）的删 $-1$ 操作，然后找出当前剩余序列的 $\max$，它可能比最终的值高出一截，我们需要删去它之后的 $-1$，显然需要删去 $\max-sum$（$sum$ 表示当前序列的总和）个 $-1$，就能让 $sum$ 升起到和它一样高了。进一步地，由于上一步删去 $-1$ 的数量固定，所以为了使得当前剩余序列的 $\max$ 最小，我们总是在第一次遇到某个**负**前缀 $\min$ 时就删去它。

现在唯一的问题是找出这个 $\max$，因为 $\min$ 和 $sum$ 都是可以简单维护的。

用 yzc 最喜欢用的形式化。这其实相当于我们有一个随机变量 $x=0$，我们从 $l\to r$ 扫，每次执行操作：

- $x\to \max(x+a_i,0)$，和 $0$ 取 $\max$ 描述了删去新出现的**负**前缀 $\min$。
- $mx\gets \max(mx,x)$。

我们需要这个 $mx$。

考虑如何高效计算之。尝试把它转化为没有和 $0$ 取 $\max$ 的版本。可以发现，当 $x$ 与 $0$ 取 $\max$ 时，我们相当于在切分子问题，因为对下一段来说，又变成了一个 $x=0$ 从左往右扫的问题。

所以一个转化是，我们找到一个从 $l-1$ 开始，$sum$ 单调递减的序列，且序列中的每个元素都是尽量靠前的。那么我们实际上是相当于对这个序列的每一段做这个问题。

这样还是很难做。但是你发现这个东西有非常强大的不合法不优性质，因为最小值在不断变小，所以我们无需关心前面分段处的数具体是多少，只需一直对 $sum$ 进行前缀 $\min$ 然后求 $sum_i-\min$ 的最值即可。

显然前缀 $\min$ 也可以不合法不优掉。所以我们等价于选择 $i,j(i<j)$，求 $sum_j-sum_i$ 的最大值。那么这个是一个典型的半群信息，并且支持区间加。那就很好做了，使用线段树维护即可。

我们也可以同样使用线段树简单地维护 $\min$。

-----------------

注释的部分是暴力的代码。

```cpp
int n,q;
int a[N];
int sum[N];
struct Info{
	int minn,maxn,ans;
	friend Info operator+(Info x,Info y){
		return {min(x.minn,y.minn),max(x.maxn,y.maxn),max({x.ans,y.ans,y.maxn-x.minn})};
	}
	friend Info operator*(Info x,int y){
		return {x.minn+y,x.maxn+y,x.ans};
	}
	friend void operator*=(Info &x,int y){x=x*y;}
};
#define mid (l+r>>1)
struct Segment_Tree{
	Info k[N<<2];
	int lzy[N<<2];
	void pushdown(int p){
		if(lzy[p]){
			lzy[p<<1]+=lzy[p],lzy[p<<1|1]+=lzy[p];
			k[p<<1]*=lzy[p],k[p<<1|1]*=lzy[p];
			lzy[p]=0;
		}
	}
	void build(int p,int l,int r){
		if(l==r) return k[p]={sum[l],sum[l],0},void();
		build(p<<1,l,mid);
		build(p<<1|1,mid+1,r);
		k[p]=k[p<<1]+k[p<<1|1];
	}
	void modify(int p,int l,int r,int ml,int mr,int x){
		if(ml<=l&&r<=mr){
			lzy[p]+=x;
			k[p]*=x;
			return;
		}
		pushdown(p);
		if(ml<=mid) modify(p<<1,l,mid,ml,mr,x);
		if(mid<mr) modify(p<<1|1,mid+1,r,ml,mr,x);
		k[p]=k[p<<1]+k[p<<1|1];
	}
	Info query(int p,int l,int r,int ml,int mr){
		if(ml<=l&&r<=mr) return k[p];
		pushdown(p);
		if(ml<=mid&&mid<mr) return query(p<<1,l,mid,ml,mr)+query(p<<1|1,mid+1,r,ml,mr);
		else if(ml<=mid) return query(p<<1,l,mid,ml,mr);
		else return query(p<<1|1,mid+1,r,ml,mr);
	}
} T;
#undef mid
// #define Shun cute
int main(){
#ifdef Shun
	freopen("2-34.in","r",stdin);
	freopen("simple.out","w",stdout);
#endif
	ios::sync_with_stdio(false);
	cin>>n>>q;
	fr1(i,1,n){
		cin>>a[i];
		sum[i]=sum[i-1]+a[i];
	}
	T.build(1,0,n);
	while(q--){
		int op,x,y;
		cin>>op>>x;
		if(op==1){
			T.modify(1,0,n,x,n,(a[x]==1?-2:2));
			// fr1(i,x,n) sum[i]+=(a[x]==1?-2:2);
			a[x]*=-1;
		}
		else{
			cin>>y;
			int t=0;
			int minn=T.query(1,0,n,x,y).minn;
			// fr1(i,x,y) minn=min(minn,sum[i]);
			minn-=(T.query(1,0,n,x-1,x-1).minn);
			t=y-x+1-max(-minn,0);
			int maxn=T.query(1,0,n,x-1,y).ans;
			// int mins=sum[x-1];
			// fr1(i,x,y){
			// 	mins=min(mins,sum[i]);
			// 	maxn=max(maxn,sum[i]-mins);
			// }
			cout<<t-max(maxn-(T.query(1,0,n,y,y).minn-T.query(1,0,n,x-1,x-1).minn+(y-x+1-t)),0)<<'\n';
		}
	}
	ET;
}
//ALL FOR Zhang Junhao.
```
