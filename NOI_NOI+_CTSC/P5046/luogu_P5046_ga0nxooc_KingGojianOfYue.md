空间复杂度 $O(\frac{n\sqrt n}{w})$ 的方法！

祝大家省选 rp++！

本题 $O(n\sqrt n)$ 时空复杂度的方法可参见其他题解，这里主要讲一下如何把空间复杂度优化到 $O(\frac{n\sqrt n}{w})$。

我们发现空间复杂度瓶颈在查询整块间小于等于 $k$ 的个数。不妨整块用 `bitset` 存，显然可以 $O(\frac{n\sqrt n}{w})$ 处理。对于 `bitset` 中 $\frac{n}{64}$ 个 unsigned long long 分别求位数然后直接前缀和，这样对于整块间的个数可以 $O(1)$ 求了。

然后就可以不到 20MB 做了，但是还是过不去下一个题，因为莫队显然比在线分块常数小得多。

代码：

```cpp
#define pcnt(x) __builtin_popcountll(x)
constexpr int N=1e5+5,block=200;
int n,m,a[N],sum[N],su[N];
struct node{int x,id;}b[N];
static int bl[N],L[N/block+5],R[N/block+5],pre[N],suf[N];
int st1[block+5],st2[block+5],top1,top2;
static long long cnt[N/block+5][N/block+5];
struct bitst{
	unsigned long long a[1600];
	inline void reset(){__builtin_memset(a,0,sizeof(a));}
	inline bitst operator=(const bitst&b)noexcept{__builtin_memcpy(a,b.a,sizeof(a));return*this;}
	inline void reset(int x)noexcept{a[x>>6]&=~(1ull<<(x&63));}
	inline void set(int x)noexcept{a[x>>6]|=(1ull<<(x&63));}
	inline void flip(int x)noexcept{a[x>>6]^=(1ull<<(x&63));}
	inline bool operator[](int x)noexcept{return (a[x>>6]>>(x&63))&1;}
	inline bool have(int x)noexcept{return (a[x>>6]>>(x&63))&1;}
	unsigned int sfsadf[1601];unsigned int*ans=sfsadf+1;
	inline void work(){
		for(int i=0,p=0;i<1600;i+=8){
			ans[i]=pcnt(a[i])+p,ans[i^1]=pcnt(a[i^1]),
			ans[i^2]=pcnt(a[i^2]),ans[i^3]=pcnt(a[i^3]),
			ans[i^4]=pcnt(a[i^4]),ans[i^5]=pcnt(a[i^5]),
			ans[i^6]=pcnt(a[i^6]),ans[i^7]=pcnt(a[i^7]),
			ans[i^1]+=ans[i  ],ans[i^2]+=ans[i^1],ans[i^3]+=ans[i^2],
			ans[i^4]+=ans[i^3],ans[i^5]+=ans[i^4],ans[i^6]+=ans[i^5],
			ans[i^7]+=ans[i^6],p=ans[i^7];
		}
	}
	inline int calc(int x)noexcept{return ans[(x>>6)-1]+pcnt(a[x>>6]<<(63^(x&63)));}
}numl[N/block+5];
inline int calc(){
	int k=0;
	for(int l=1,r=0;l<=top1;k+=r,++l)while(r+1<=top2&&st2[r+1]<st1[l])++r;
	return k;
}
inline long long query(int l,int r){
	if(bl[l]==bl[r]){
		if(l==L[bl[l]])return pre[r];
		long long ans=pre[r]-pre[l-1];
		top1=top2=0;
		for(int i=L[bl[l]];i<=R[bl[l]];++i)if(b[i].id<=r)(b[i].id>=l)?(st2[++top2]=b[i].x):(st1[++top1]=b[i].x);
		return ans-calc();
	}
	long long ans=cnt[bl[l]+1][bl[r]-1]+suf[l]+pre[r];
	if(bl[l]+1!=bl[r]){
		ans+=(bl[r]-bl[l]-1)*block*(long long)(r-L[bl[r]]+1);
		for(int i=R[bl[l]];i>=l;--i)ans+=numl[bl[r]-1].calc(a[i])-numl[bl[l]].calc(a[i]);
		for(int i=L[bl[r]];i<=r;++i)ans-=numl[bl[r]-1].calc(a[i])-numl[bl[l]].calc(a[i]);
	}top1=top2=0;
	for(int i=L[bl[l]];i<=R[bl[l]];++i)if(b[i].id>=l)st1[++top1]=b[i].x;
	for(int i=L[bl[r]];i<=R[bl[r]];++i)if(b[i].id<=r)st2[++top2]=b[i].x;
	return ans+calc();
	return 0;
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=n;++i)cin>>a[i];
	for(int i=1;i<=block;++i)bl[i]=1;for(int i=block+1;i<=n;++i)bl[i]=bl[i-block]+1;
	for(int i=1;i<=bl[n];++i){
		L[i]=(i-1)*block+1,R[i]=min(i*block,n);
		for(int j=L[i],now=0;j<=R[i];++j){
			b[j].x=a[j];
			for(int k=j;k>L[i]&&b[k].x<b[k-1].x;std::swap(b[k].x,b[k-1].x),--k,++now);
			pre[j]=now;
		}
		for(int j=R[i],now=0;j>=L[i];--j){
			b[j]=(node){a[j],j};
			for(int k=j;k<R[i]&&b[k+1].x<b[k].x;std::swap(b[k],b[k+1]),++k,++now);
			suf[j]=now;
		}
		cnt[i][i]=suf[L[i]];
	}
	for(int i=1;i<=bl[n];++i){
		numl[i]=numl[i-1];
		for(int j=L[i];j<=R[i];++j)numl[i].set(a[j]);
		numl[i].work();
	}
	for(int i=1;i<=bl[n];++i){
		for(int j=i+1;j<=bl[n];++j){
			long long s=cnt[i][j-1]+(j-i)*block*(long long)(R[j]-L[j]+1);
			for(int k=L[j];k<=R[j];++k)s-=numl[j-1].calc(a[k])-numl[i-1].calc(a[k]);
			cnt[i][j]=s+cnt[j][j];
		}
	}
	long long l,r,ans=0;
	while(m--){
		cin>>l>>r;
		l^=ans,r^=ans;
		cout<<(ans=query(l,r))<<'\n';
	}
	return 0;
}
```
