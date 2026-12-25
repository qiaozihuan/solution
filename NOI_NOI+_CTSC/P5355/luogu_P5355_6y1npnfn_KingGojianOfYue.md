qaq，很久以前做过的题现在才会在线。

加减乘可参照[这篇题解](https://www.luogu.com.cn/article/gkh6012w)，即块间建立 ST 表做到空间复杂度 $O(\frac{n\sqrt n\log n}{w})$，时间复杂度 $O(n\sqrt n+\frac{n^2}{w})$（设 $n,q,V$ 同阶），这也适用于 $x>\sqrt V$ 的除法部分。

对于 $x\le\sqrt V$ 的除法部分，提前预处理这部分的答案，设 $sr_{x,l}$ 表示满足左端点为 $l$ 的最小符合题意的区间（这里规定无论如何也无法满足时右端点为 $n+1$），双指针处理可做到空间复杂度 $O(n\sqrt n)$，时间复杂度 $O(n\sqrt n)$。

兴许使用 short 能过，但其实这部分可以做到空间复杂度 $O(\frac{n\sqrt n}{w})$ 的。

我们对于每个 $x$ 开一个长度为 $2n+1$ 的 bitset，对于每个 $l$，将第 $l+sr_{x,l}-1$ 位设为 $1$。$sr_{x,l}$ 随 $l$ 上升而单调不降，所以 $l+sr_{x,l}-1$ 随 $l$ 单调上升。我们有：如果这一位为 $1$，设其前缀 $1$ 的个数为 $s_1$，前缀 $0$ 的个数为 $s_0$，则 $sr_{x,s_1}=s_0$。我们查询时要找到最小的 $c$ 使得其前缀 $1$ 的个数为 $l$，即可求得 $sr_{x,l}=c-l+1$。我们使用前缀和加上二分可以做到单次查询 $O(\log n)$。

最终时间复杂度为 $O(n\sqrt n+\frac{n^2}{w})$，空间复杂度为 $O(\frac{n\sqrt n\log n}{w})$。也是使用了不到 64MB 空间在线地通过了本题：

```cpp
constexpr int N=1e5;
constexpr int block=420,B=317;
int n,m,a[N+2],bl[N+2],sum0[N+2],L[N/block+2],R[N/block+2],sum[N+2],blcnt;
bitset<N+2>zh[11][N/block+2],fu[11][N/block+2],s;
struct bitst{
	#define pcnt __builtin_popcountll
	unsigned long long a[3200];
	inline void flip(int x)noexcept{a[x>>6]^=(1ull<<(x&63));}
	unsigned int sfsadf[3201];unsigned int*ans=sfsadf+1;
	inline void work(){
		for(int i=0,p=0;i<3200;i+=8){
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
	inline int operator[](int x){
		int l=0,r=3200<<6;
		while(l<=r){
			int mid=(l+r)>>1;
			if(calc(mid)<x)l=mid+1;
			else r=mid-1;
		}return l-x+1;
	}
}sl[B+2];
inline bitset<N+2>zq(int l,int r){int k=__lg(r-l+1);return zh[k][l]|zh[k][r-(1<<k)+1];}
inline bitset<N+2>fq(int l,int r){int k=__lg(r-l+1);return fu[k][l]|fu[k][r-(1<<k)+1];}
inline bitset<N+2>zquery(int l,int r){
	if(bl[l]==bl[r]){s.reset();for(int i=l;i<=r;++i)s.set(a[i]);return s;}
	if(bl[l]+1==bl[r])s.reset();else s=zq(bl[l]+1,bl[r]-1);
	for(int i=R[bl[l]];i>=l;--i)s.set(a[i]);
	for(int i=L[bl[r]];i<=r;++i)s.set(a[i]);
	return s;
}
inline bitset<N+2>fquery(int l,int r){
	if(bl[l]==bl[r]){s.reset();for(int i=l;i<=r;++i)s.set(N-a[i]);return s;}
	if(bl[l]+1==bl[r])s.reset();else s=fq(bl[l]+1,bl[r]-1);
	for(int i=R[bl[l]];i>=l;--i)s.set(N-a[i]);
	for(int i=L[bl[r]];i<=r;++i)s.set(N-a[i]);
	return s;
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=block;++i)bl[i]=1;
	for(int i=block+1;i<=n;++i)bl[i]=bl[i-block]+1;blcnt=bl[n];
	for(int i=1;i<=n;++i)cin>>a[i];
	for(int i=1;i<=n;++i)sum0[i]=sum0[i-1]+(a[i]==0);
	for(int i=1;i<=blcnt;++i){
		L[i]=(i-1)*block+1,R[i]=min(i*block,n);
		for(int j=L[i];j<=R[i];++j)
		zh[0][i].set(a[j]),fu[0][i].set(N-a[j]);
	}
	for(int i=1;(1<<i)<=blcnt;++i){
		for(int j=1;j+(1<<i)-1<=blcnt;++j){
			zh[i][j]=zh[i-1][j]|zh[i-1][j+(1<<(i-1))],
			fu[i][j]=fu[i-1][j]|fu[i-1][j+(1<<(i-1))];
		}
	}
	for(int i=1;i<=B;++i){
		memset(sum,0,sizeof(sum));
		for(int l=1,r=1;l<=n;){
			while(r<=n){
				++sum[a[r]];
				if((a[r]%i==0&&sum[a[r]/i])||(a[r]*i<=N&&sum[a[r]*i]))break;
				++r;
			}
			if(r>n){for(r=n+1;l<=n;++l)sl[i].flip(l+r-1);break;}
			while(l<=r){
				if((a[r]%i==0&&sum[a[r]/i])||(a[r]*i<=N&&sum[a[r]*i]))sl[i].flip(l+r-1),--sum[a[l++]];
				else break;
			}
			++r;
		}sl[i].work();
	}
	for(int i=1,ans=0,op,l,r,x;i<=m;++i){
		ans=0,cin>>op>>l>>r>>x;
		if(op==1){s=zquery(l,r);if((s&(s<<x)).any())ans=1;
		}else if(op==2){if((zquery(l,r)&(fquery(l,r)>>(100000-x))).any())ans=1;
		}else if(op==3){
			if(x==0)ans=(sum0[r]-sum0[l-1]>0);
			else{
				s=zquery(l,r);
				for(int j=1;j*j<=x;++j)if(x%j==0&&s[j]&&s[x/j]){ans=1;break;}
			}
		}else if(x>B){
			s=zquery(l,r);
			for(int j=1,ksum=x;ksum<=100000;ksum+=x,++j)if(s[j]&&s[ksum]){ans=1;break;}
		}else if(x==0)ans=(sum0[r]-sum0[l-1]>0)&&(sum0[r]-sum0[l-1]<r-l+1);
		else ans=(sl[x][l]<=r);
		cout<<(ans?"yuno":"yumi")<<'\n';
	}
	return 0;
}
```
