神仙线段树题。

看到对每个部分分有一个操作，那么不妨一个一个考虑。

首先考虑操作一。

我们发现每一个数都是从上一个的上限开始进行发展。

显然，上一天的混乱度越高，下一天的混乱度一定不会越低。

我们是从上一天为上限的值开始，这也就说明了前面的位置一定不会大于当前这个位置到最后的值。

那么我们就只需要求出从 $b-k+1$ 位置开始的值即可。

考虑如何快速求出这个值。

假设 $x$ 是距离 $b$ 最近的到达了上界的点，假设 $pre_i$ 表示 $1\sim i$ 中 $d$ 的和。

那么结果就是 $l_x+pre_b-pre_x$ 了。

但是我们并不好求出 $x$ 的值。

不过，我们显然可以发现 $l_x+pre_b-pre_x$ 在 $x$ 为距离 $b$ 最近的到达了上界的点时取最小值，因为其它点要么没有达到上界却当成上界来算，要么达到上界但是后面还有位置会达到上界。

所以我们直接用线段树维护，在区间内取出 $b-k+1$ 最小的位置在哪里，即可得到答案。

然后考虑操作二。

由于这次的开始并不是最值，因此上一个结论不管用了，要考虑新做法。

我们延续上一次的求答案思路，找到一个 $l_x+pre_b-pre_x$ 作为答案。

但是注意 $l_{a-1}$ 不是满的，而是一个给定值，所以我们需要单独计算。

那么我们枚举起始点。

发现起始点向后，这个起始点的结果越小，但是后面部分因为选择范围减小而变大。

那么可以直接二分或者倍增找到两条线的交点位置。

在交点左右计算答案即可。

最后考虑操作三。

此时起始又是上限，那么我们就可以通过之前的结论，得到从后面往前一定会越来越大。

由于我们得到的结果就是之前推出的式子里面 $c-1\sim b$ 的最小值，所以我们实际上长度在不断增长，在里面取最小值。

那么一个值需要产生贡献，就必须比右边的最小值更小。

显然是一个线段树上维护单调栈长度，可以用兔队线段树解决。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int read(){
	char c=getchar();int x=0;bool f=0;
	while(c>'9'||c<'0'){
		if(c=='-')f=1;
		c=getchar();
	}
	while(c>='0'&&c<='9')x=(x<<3)+(x<<1)+(c^48),c=getchar();
	if(f)return -x;
	return x;
}
int n,m,d[100005],f[100005],v[100005],tmp;
struct ST{
	int c[400005],mi[400005];
	#define ls p<<1
	#define rs p<<1|1
	void build(int p,int l,int r){
		if(l==r){
			mi[p]=v[l]=f[l]-d[l];
			c[p]=1;
			return;
		}
		int mid=l+r>>1;
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(p,l,r);
	}
	void change(int p,int l,int r,int w){
		if(l==r){
			mi[p]=v[l]=f[l]-d[l];
			c[p]=1;
			return;
		}
		int mid=l+r>>1;
		if(mid>=w)change(ls,l,mid,w);
		else change(rs,mid+1,r,w);
		pushup(p,l,r);
	}
	void pushup(int p,int l,int r){
		mi[p]=min(mi[ls],mi[rs]);
		int mid=l+r>>1;
		c[p]=c[rs]+calc(ls,l,mid,mi[rs]);
	}
	int calc(int p,int l,int r,int v){
		if(l==r)return mi[p]<v;
		int mid=l+r>>1;
		if(mi[rs]>=v)return calc(ls,l,mid,v);
		return c[p]-c[rs]+calc(rs,mid+1,r,v);
	}
	int query(int p,int l,int r,int L,int R){
		if(l>=L&&r<=R)return mi[p];
		int mid=l+r>>1;
		if(mid>=L&&mid<R)return min(query(ls,l,mid,L,R),query(rs,mid+1,r,L,R));
		if(mid>=L)return query(ls,l,mid,L,R);
		return query(rs,mid+1,r,L,R);
	}
	int query2(int p,int l,int r,int L,int R){
		if(l>=L&&r<=R){
			int res=calc(p,l,r,tmp);
			tmp=min(tmp,mi[p]);
			return res;
		}
		int mid=l+r>>1,res=0;
		if(mid<R)res+=query2(rs,mid+1,r,L,R);
		if(mid>=L)res+=query2(ls,l,mid,L,R);
		return res;
	}
}seg;
signed main(){
	n=read(),m=read();
	for(int i=1;i<=n;i++)d[i]=d[i-1]+read();
	for(int i=0;i<=n;i++)f[i]=read();
	seg.build(1,0,n);
	for(int i=1,op,a,b,k;i<=m;i++){
		op=read(),a=read(),b=read();
		if(!op){
			f[a]=b;
			seg.change(1,0,n,a);
		}
		else if(op==1){
			k=read();
			printf("%lld\n",seg.query(1,0,n,b-k,b)+d[b]);
		}
		else if(op==2){
			k=read();
			for(int i=19;i>=0;i--)if(a+(1<<i)<=b&&k-d[a+(1<<i)-1]>=seg.query(1,0,n,a+(1<<i),b))a+=(1<<i);
			int ans=min(k-d[a-1],seg.query(1,0,n,a,b))+d[b];
			if(a<b)ans=max(ans,min(k-d[a],seg.query(1,0,n,a+1,b))+d[b]);
			printf("%lld\n",ans);
		}
		else if(op==3){
			if(a==b)puts("1");
			else tmp=min(v[b-1],v[b]),printf("%lld\n",seg.query2(1,0,n,a-1,b-2)+1);
		}
	}
	return 0;
}
``````
