模拟赛 T1 考这个，被恶心到了（怒）。

先要明确什么是「初始线索」给出的「候选数」。由题，每行每列的数互不相同，且均为 $1\sim k$ 的正整数。考虑一行连续的 $L$ 个格子，某个「线索」表明其和为 $c$，那么这 $L$ 个数将会有一个**取值范围**。容易注意到每段连续的格子，在同一方向上有相同的取值范围。

比如：$k=7,L=3,c=15$，由于 $15=7+6+2=7+5+3=6+5+4$，$1$ 是不能出现在该行的，因此这 $3$ 个数的取值范围都是 $\{2,3,4,5,6,7\}$。

那么每格的「候选数」就是其所在行与列的取值范围的交集。

需要具体求出取值范围。对于 $L$ 个 $1\sim k$ 中互不相同的整数，应有 $L\le k$，如果 $L>k$ 则取值范围为空集；其和最小为 $S_{m}=1+2+\dots+L=\frac{L(L+1)}{2}$，最大为 $S_{M}=k+(k-1)+\dots+(k-L+1)=\frac{(2k-L+1)L}{2}$。如果 $c$ 不在这个范围内，那么取值范围即为空集。

否则取值范围应该不空，记为 $S$。此时，需要注意到，$S$ 几乎是一个**区间**。

若 $L=1$ 则 $S=\{c\}$；若 $L>1$，考虑取 $x$ 时，余下 $L-1$ 个数的和最大为 $S_{M}-(k-L+1)$，则 $x\ge c-(S_{M}-(k-L+1))$，这个下界记为 $l_1$；余下 $L-1$ 个数的和最小为 $S_{m}-L$，则 $x\le c-(S_{m}-L)$，这个上界记为 $r_1$。将 $[l_1,r_1]$ 和 $[1,n]$ 取交集，其中的**所有整数**即组成了 $S$……吗？

不完全是。$L=2$ 时，由于这两个数不能相同，若 $2\mid c$ 则 $S$ 中要去掉 $\frac{c}{2}$。$L=k-1$ 时，相当于 $1\sim k$ 中有 $1$ 个数不在，而和已确定，因此缺的那个数也确定了（是 $\frac{k(k+1)}{2}-c$），要将其从 $S$ 中去除。

这样就求出了取值范围 $S$，可以表示为一个区间或者区间中扣除一个数（总之都是 $O(1)$ 个区间）。对每个格子求行列上的两个取值范围，直接计算答案，可以做到 $O(nm+T)$，获得 50pts。

```cpp
struct info{int l,r,ex;};
const info zero={2,1,0};
int merge(const info&a,const info&b){
	return max(min(a.r,b.r)-max(a.l,b.l)+1,0) 
	- (a.ex&&b.l<=a.ex&&a.ex<=b.r) - (b.ex&&a.l<=b.ex&&b.ex<=a.r)
	+ (a.ex&&a.ex==b.ex);
}
namespace small{
	const int N = 504;
	int dot[N][N];
	info S[N][N],T[N][N],t;
	void main(){
		int op,p,l,r;ll L;
		ll s,mx,mn;
		for(int _=1;_<=c;++_){
			scanf("%d%d%d%d%lld",&op,&p,&l,&r,&s);
			L=r-l+1;
			// Such a pity that it's not so elegant...
			if(op==0){
				for(int i=l;i<=r;++i)++dot[p][i];
				mx=(((k+k-L+1)*L)>>1);mn=((L*(L+1))>>1);
				if(k<L||s>mx||s<mn){for(int i=l;i<=r;++i)S[p][i]=zero;}
				else if(L==1){S[p][l]={s,s,0};}
				else if(L==2){S[p][l]=S[p][r]={max(1ll,s-k),min(k,s-1),((s&1)?0:(s>>1))};}
				else{
					if(L==k-1){
						if(s==mn)t={1,k-1,0};
						else if(s==mx)t={2,k,0};
						else t={1,k,((k*(k+1))>>1)-s};
					}
					else t={max(1ll,k-L+1-(mx-s)),min(k,L+(s-mn)),(s==mx-1?k-L+1:(s==mn+1?L:0))};
					for(int i=l;i<=r;++i)S[p][i]=t;
				}
			}
			else{
				// ......
			}
		}
		ll ans=0;
		for(int i=1;i<=n;++i)for(int j=1;j<=m;++j)
			if(dot[i][j])ans+=merge(S[i][j],T[i][j]);
		printf("%lld\n",ans);
	}
}
```

还不够，接下来需要数据结构加持了。

由于行列连续段的个数是「线索」个数即 $O(T)$，可以对每个行连续段，计算与其相交的列连续段的取值范围，与其取值范围的交集的大小之和。按列从上到下扫描线，在列连续段的上端加入区间，下端后删除区间。问题化为，在**某位置**插入一个区间，求某**位置的区间**内的所有区间与给定区间的交集大小之和。

那么可以树套树维护位置区间的区间和……等等，空间不太够！BIT+哈希表 还有点机会；Seg+Seg 是 2log（准确来说，$4T\log n\log k$）空间，要动态开点，存左右儿子，已经超过 $800\text{MB}$；Seg+平衡树的话，空间 1log，但常数大（还难写），或许难以通过。

考虑 **CDQ 分治**。问题等价于：$1\times L$ 的矩形加，矩形求和。如果是单点加，就是三维偏序板子。

先差分查询成为 $4$ 次 $[1,r],[1,R]$ 的和。在列方向上差分；修改变成 $2$ 次单点修改；前缀矩阵和，相当于第 $y$ 列的格子有 $R-y+1$ 的权重，求带权矩形和。维护两个 CDQ 分治，第二个分治在单点修改 $(x,y)$ 时乘上 $y$ 的系数，作差即可。空间是线性的。

接下来需要计算 CDQ 分治的操作次数。注意这将决定分治结构中的**数组大小**，由于空间限制，**务必认真对待以下分析。**

基础数值是修改和查询的和，等于连续段个数 $T$。由于每行/列的连续段，取值范围是一个区间或扣除一个数，相当于 $2$ 个区间，是操作乘区。

以上，维护两个 CDQ 分治，有 $2$ 的数据结构（个数）乘区。操作放进 CDQ 分治是差分过的，查询的乘区是 $4$，修改的乘区是 $2$，但是修改有一次加入一次删除，还要乘 $2$，所以也是 $4$。

所以 CDQ 分治内的操作个数是

$$
基础数值\times 操作乘区\times 差分乘区\times 数据结构乘区
$$

$$
T\times 2\times 4\times 2=16T
$$

按照这个开空间。别开太大，会 MLE 的。

视 $n,m,k,T$ 同阶，时间复杂度 $O(n\log^2 n)$。给个 CDQ 分治部分的代码：

```cpp
namespace big{
	const int N = 100004;
	const int M = 800004;
	struct BIT{
		int n;ll x[M];
		void init(int _n){n=_n;for(int i=1;i<=n;++i)x[i]=0;}
		void upd(int p,ll d){for(;p<=n;p+=p&-p)x[p]+=d;}
		ll qr(int p){ll r=0;for(;p;p-=p&-p)r+=x[p];return r;}
	}bit;
	struct DS{
		int n,k; // n: interval count, k: interval limit
		void init(int _n,int _k){n=_n,k=_k;}
		struct operation{int type,x,y;ll c;}qq[M<<1],lr[M<<1];
		static inline bool cmp(const operation&a,const operation&b){
			return a.y==b.y?a.type<b.type:a.y<b.y;
		}
		int q;
		// x <= n, y <= k
		void ins_update(int x,int y,ll c){++q;qq[q]={1,x,y,c};}
		void ins_query(int x,int y){++q;qq[q]={2,x,y,q};}
		ll res[M<<1];
		void solve(int l,int r){
			if(l==r)return;
			int mid=(l+r)>>1;
			solve(l,mid);
			int c=0;
			for(int i=l;i<=mid;++i)if(qq[i].type==1)lr[++c]=qq[i];
			for(int i=mid+1;i<=r;++i)if(qq[i].type==2)lr[++c]=qq[i];
			sort(lr+1,lr+c+1,cmp);
			for(int i=1;i<=c;++i){
				if(lr[i].type==1)bit.upd(lr[i].x,lr[i].c);
				else res[lr[i].c]+=bit.qr(lr[i].x);
			}
			for(int i=1;i<=c;++i)
				if(lr[i].type==1)bit.upd(lr[i].x,-lr[i].c);
			solve(mid+1,r);
		}
		int work(ll *ans){
			bit.init(n);
			solve(1,q);
			int c=0;
			for(int i=1;i<=q;++i)if(qq[i].type==2)ans[++c]=res[i];
			return c;
		}
	};
	struct Solver{
		int n,k,q; // n: interval count, k: interval limit
		DS CDQ1,CDQ2;
		void init(int _n,int _k){n=_n,k=_k;CDQ1.init(n,k);CDQ2.init(n,k);}
		int id[M<<1],cnt;ll mt1[M<<1],mt2[M<<1];
		void ins_update(int p,int L,int R,ll c){
			CDQ1.ins_update(p,L,c);
			if(R<k)CDQ1.ins_update(p,R+1,-c);
			CDQ2.ins_update(p,L,c*L);
			if(R<k)CDQ2.ins_update(p,R+1,(-c)*(R+1));
		}
		void _ins_qr(int x,int y,ll m){
			++cnt;id[cnt]=q;
			mt1[cnt]=m*(y+1);
			CDQ1.ins_query(x,y);
			mt2[cnt]=-m;
			CDQ2.ins_query(x,y);
		}
		void ins_query(int l,int r,int L,int R){
			++q;
			_ins_qr(r,R,1);
			if(l>1)_ins_qr(l-1,R,-1);
			if(L>1)_ins_qr(r,L-1,-1);
			if(l>1&&L>1)_ins_qr(l-1,L-1,1);
		}
		ll res1[M<<1],res2[M<<1];
		int work(ll *ans){
			CDQ1.work(res1);
			CDQ2.work(res2);
			for(int i=1;i<=q;++i)ans[i]=0;
			for(int i=1;i<=cnt;++i)ans[id[i]]+=(mt1[i]*res1[i]+mt2[i]*res2[i]);
			return q;
		}
	}solver;
}
```
