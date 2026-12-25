## [BalticOI 2024]Wall

答案可以用 $\sum H - \sum h$ 来算。

先考虑 $\sum h$ 的部分，权值一定是 $\sum (a_i+b_i)2^{n-1}$。

重点在于 $\sum H$ 的部分。我们考虑使用这么一种计算方法：$\sum [H \geq d]$ 。考虑固定一个 $d$ 如何计算答案，那么现在我们就只关心 $a_i,b_i$ 是否大于等于 $d$ 了，记录 $num_i$ 表示 $[a_i \geq d]+[b_i \geq d]$ 。在一个序列中，$H$ 大于等于 $d$ 的元素一定是一个连续的区间，我们枚举这个区间 $[l,r]$ ，然后去计算 $[l,r]$ 作为区间内元素都大于等于 $d$ 的 **极大区间** 的序列数量。

$l=r$

对于 $l$ 位置本身而言，因为要求区间元素大于等于 $d$ ，故有 $num_i$ 种选择。对于 $i \neq l$ 而言，要求元素严格小于 $d$ ，所以有 $\prod_{i \neq l} (2-num_i)$ 种选择。

故这种情况的贡献就是 $num_l \times \prod_{i \neq l} (2-num_i)$ 。

$l \neq r$

类似于 $l=r$ 的，两个端点处都要求权值大于等于 $d$ ，所以有 $num_{l}\times num_r$ 种可能性。既然左右端点确定了，那么 $(l,r)$ 内的元素可以自由选择，故有 $2^{r-l-1}$ 种可能性。在区间外的元素贡献同 $l=r$ 。

这种情况的贡献是 $(r-l+1) \times num_l \times num_r \times 2^{r-l-1} \times \prod_{i \notin [l,r]} (2-num_i)$ 。

我们发现 $l=r$ 不过是 $l \neq r$ 的特殊情况。。。

对于这种二元组统计问题，可以想到使用分治结构去计算。我们考虑线段树。

看看答案怎么合并，一个节点的合法二元组由两个儿子内的答案和跨越分治中心的区间 $[l,r]$ 构成。一定需要记录一下三种信息：

1.  $ans_i$ 表示区间内所有合法二元组的贡献和。
2.  $prew_i$ 表示区间内所有合法的前缀 $l$ 的贡献和。
3.  $sufw_i$ 表示区间内所有合法的后缀 $r$ 的贡献和。

 先考虑 $ans_i$ 的合并。

最为简单的就是 $ans_i=ans_{ls}+ans_{rs}$ 。然后考虑利用 $sufw_{ls}$ 和 $prew_{rs}$ 合并出答案。这里有一个棘手的点：

- $prew_i$ 记录的信息类似于 $(-l+1)\times num_l \times 2^{x} \times \prod_{j<l}(2-num_j)$ 。
- $sufw_i$ 记录的信息类似于 $r\times num_r \times 2^x \times \prod_{j>r}(2-num_j)$ 。

事实上,我们需要计算的答案形式与 $prew_i$ 和 $sufw_i$ 都不同。系数不同，贡献 $(r-l+1)$ 也与 $-l+1,r$ 不同。但是我们可以拆贡献：

$(r-l+1) \times num_l \times num_r \times 2^{r-l-1} \times \prod_{i \notin [l,r]} (2-num_i)$ 可以被表示为：

$r \times num_l \times num_r \times 2^{r-l-1} \times \prod_{i \notin [l,r]} (2-num_i)$ 和

$(-l+1) \times num_l \times num_r \times 2^{r-l-1} \times \prod_{i \notin [l,r]} (2-num_i)$ 

我们只需要额外维护 $pre_i,suf_i$ 的不带贡献形式 $pre_i,suf_i$ 形式就可以了。

- $pre_i$ 记录的信息类似于 $num_l \times 2^{x} \times \prod_{j<l}(2-num_j)$ 。
- $suf_i$ 记录的信息类似于 $num_r \times 2^x \times \prod_{j>r}(2-num_j)$ 。

那么就有 $ans_i=(sufw_{ls}\times pre_{rs}+suf_{ls}\times prew_{rs})$ 。

接下来考虑 $pre_i$ 和 $prew_i$ 的转移，$suf_i$ 和 $sufw_i$ 的转移十分类似，这里就不讲了。

$pre_i$ 也是由两个部分组成：$pre_{ls}$ 和 $x \times pre_{rs}$ 。就是前缀在左儿子还是右儿子中的两种情况。记录 $seg_i$ 表示 $i$ 节点所管辖的线段长度，则左儿子的转移是十分简单的：$pre_i=pre_{ls}\times 2^{seg_{rs}}$ ，$prew_i$ 的转移是一模一样的。

考虑 $l$ 在右儿子内，转移的时候左儿子的元素均会贡献 $\prod (2-num_j)$ 的系数，所以额外记录 $t_i$ 表示区间内元素 $(2-num_j)$ 的积。则：$pre_i=t_{ls}\times pre_{rs}$ 。

$t$ 本身就是 $t_i=t_{ls}\times t_{rs}$ 。

最后答案就是 $ans_{root}$ 。

这么计算的好处在于分治结构可以动态。那么我们让 $d$ 从小到大，对于每一个元素而言，$num_i$ 会经历 $2$ 到 $1$ ，$1$ 到 $0$ 的过程，在线段树上单点修改一下即可。

时间复杂度 $O(n \log n)$ 。代码非常好写。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-f;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
const int MAXN=5e5+5,mod=1e9+7;
int qpow(int a,int b){
	int ans=1,base=a;
	while(b){
		if(b&1) ans=ans*base%mod;
		base=base*base%mod;
		b>>=1;
	}
	return ans;
}
int n;
int a[MAXN],b[MAXN];
pair<int,int> c[MAXN<<1];
int pw[MAXN],inv[MAXN];
int num[MAXN];
struct sgt2{
	int t[MAXN<<2],seg[MAXN<<2];
	int ans[MAXN<<2];
	int pre[MAXN<<2],suf[MAXN<<2];
	int prew[MAXN<<2],sufw[MAXN<<2];
	void pushup(int i){
		ans[i]=(ans[i<<1]*t[i<<1|1]+ans[i<<1|1]*t[i<<1])%mod;
		ans[i]=(ans[i]+prew[i<<1]*suf[i<<1|1]+pre[i<<1]*sufw[i<<1|1])%mod;

		t[i]=t[i<<1]*t[i<<1|1]%mod;
		pre[i]=(pre[i<<1]*pw[seg[i<<1|1]]+t[i<<1]*pre[i<<1|1])%mod;
		suf[i]=(suf[i<<1]*t[i<<1|1]+suf[i<<1|1]*pw[seg[i<<1]])%mod;
		prew[i]=(prew[i<<1]*pw[seg[i<<1|1]]+t[i<<1]*prew[i<<1|1])%mod;
		sufw[i]=(sufw[i<<1]*t[i<<1|1]+sufw[i<<1|1]*pw[seg[i<<1]])%mod;
	}
	void calc(int i,int l){
		if(num[l]==0){
			t[i]=2;
			ans[i]=pre[i]=suf[i]=0;
			prew[i]=sufw[i]=0;
		}
		else if(num[l]==1){
			t[i]=1;
			ans[i]=pre[i]=suf[i]=1;
			prew[i]=(1-l+mod)%mod;
			sufw[i]=l;
		}
		else{
			t[i]=0;
			ans[i]=pre[i]=suf[i]=2;
			prew[i]=2*(1-l+mod)%mod;
			sufw[i]=2*l;
		}
	}
	void build(int i,int l,int r){
		seg[i]=r-l+1;
		if(l==r){
			calc(i,l);
			return ;
		}
		int mid=(l+r)>>1;
		build(i<<1,l,mid);
		build(i<<1|1,mid+1,r);
		pushup(i);
	}
	void update(int i,int l,int r,int k){
		if(l==r){
			calc(i,l);
			return ;
		}
		int mid=(l+r)>>1;
		if(mid>=k)
			update(i<<1,l,mid,k);
		else
			update(i<<1|1,mid+1,r,k);
		pushup(i);
	}
}t;
int solve(){
	int ans=0;
	for(int i=1;i<=n;i++){
		c[i]=make_pair(a[i],i);
		c[i+n]=make_pair(b[i],i);
		num[i]=2;
	}
	sort(c+1,c+n*2+1);
	t.build(1,1,n);
	int pos=1;
	for(int i=1;i<=n*2;i++){
		while(pos<=n*2&&c[pos].first<c[i].first){
			num[c[pos].second]--;
			t.update(1,1,n,c[pos].second);
			pos++;
		}
		ans=(ans+t.ans[1]*(c[i].first-c[i-1].first))%mod;
	}
	return ans;
}
signed main(){
	n=read();
	for(int i=1;i<=n;i++) a[i]=read();
	for(int i=1;i<=n;i++) b[i]=read();

	pw[0]=inv[0]=1;
	for(int i=1;i<=n;i++){
		pw[i]=pw[i-1]*2%mod;
		inv[i]=qpow(pw[i],mod-2);
	}
	int sum=0;
	for(int i=1;i<=n;i++)
		sum=(sum+a[i]*pw[n-1]+b[i]*pw[n-1])%mod;
	cout<<(solve()-sum+mod)%mod;
	return 0;
}
```
