## $\Large\textup{\textmd{Solution} }$

非常暴力的做法。

### $\textup{\textbf{Step 1} }$

先不管答案，先考虑考虑咋合并。

考虑用一个数据结构维护，第 $i$ 项表示他所在模块。 

使用例子说明。当转移到如下情况时：

```
  i  1 2 3 4 5 6 7 8 9 10
a[i] 1 1 1 2 2 2 3 3 4 5
```

进行一次合并时，以 $k=1$ 举例。

因为该序列具有单调型，通过二分找到第 $1$ 个模块的右端点。

```
         r
  i  1 2 3 4 5 6 7 8 9 10
a[i] 1 1 1 2 2 2 3 3 4 5
```

将 $r$ 以后的数字全部减 $1$。

```
         r
  i  1 2 3 4 5 6 7 8 9 10
a[i] 1 1 1 1 1 1 2 2 3 4
```

这样就合并了，发现可以拿树状数组做，时间复杂度 $O(n \log^2n)$。

### $\textup{\textbf{Step 2} }$

先考虑每个模块。

![](https://cdn.luogu.com.cn/upload/image_hosting/qiihup1s.png)

假设已经做完了这个模块，此时查看他的形状。

![](https://cdn.luogu.com.cn/upload/image_hosting/loinqrp6.png)

发现算上液体整个的形状一定有一个最高的点，左右都有单调性。

因为该模块已经固定了，所以将这些液体也考虑为固体模块的一部分，记录答案，在合并输出时再加上这些液体。

考虑用一种数据结构维护每个模块的高度（算液体）。

当进行合并时：

![](https://cdn.luogu.com.cn/upload/image_hosting/gtm4l9us.png)

查看两个模块的最高的，在该例子中左侧模块较低，若右侧较低同理。

从右侧模块左端点到最高点二分找到第一个大于等于左侧最高点的位置，从左侧最高点到刚求的点以左全部填充水。

![](https://cdn.luogu.com.cn/upload/image_hosting/fm9gy52n.png)

因为高度固定，使用高度乘长度减去该段所有点高度之和即为当前步答案，输出时应累加之前两段的答案。

这样就可以做了，发现可以拿线段树维护，时间复杂度 $O(n \log^2n)$。

## $\Large\textup{\textmd{Code} }$

:::info[$\textup{\textbf{Reference Code} }$]
```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=100010;
int n,ans[N],a[N],mx[N];

struct segmentree{
	int rt,tc,ls[2*N],rs[2*N],val[2*N],tag[2*N];
	void pushup(int x){
		val[x]=val[ls[x]]+val[rs[x]];
	}
	void pushdown(int x,int l,int r){
		if(tag[x]==-1) return;
		int mid=(l+r)>>1;
		val[ls[x]]=tag[x]*(mid-l+1);
		val[rs[x]]=tag[x]*(r-mid);
		tag[ls[x]]=tag[x];
		tag[rs[x]]=tag[x];
		tag[x]=-1;
	}
	void build(int &x,int l,int r){
		x=++tc;
		tag[x]=-1;
		if(l==r){
			val[x]=a[l];
			return;
		}
		int mid=(l+r)>>1;
		build(ls[x],l,mid);
		build(rs[x],mid+1,r);
		pushup(x);
	}
	void update(int x,int l,int r,int ql,int qr,int v){
		if(ql<=l&&r<=qr){
			val[x]=v*(r-l+1);
			tag[x]=v;
			return;
		}
		pushdown(x,l,r);
		int mid=(l+r)>>1;
		if(ql<=mid) update(ls[x],l,mid,ql,qr,v);
		if(mid<qr) update(rs[x],mid+1,r,ql,qr,v);
		pushup(x);
	}
	int query(int x,int l,int r,int q){
		if(l==r) return val[x];
		pushdown(x,l,r);
		int mid=(l+r)>>1;
		if(q<=mid) return query(ls[x],l,mid,q);
		if(mid<q) return query(rs[x],mid+1,r,q);
		return -1;
	}
	int queryval(int x,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return val[x];
		pushdown(x,l,r);
		int mid=(l+r)>>1,ans=0;
		if(ql<=mid) ans+=queryval(ls[x],l,mid,ql,qr);
		if(mid<qr) ans+=queryval(rs[x],mid+1,r,ql,qr);
		return ans;
	}
}h;

struct arrtree{
	int a[N];
	void add(int i,int x){
		for(;i<=n;i+=i&-i) a[i]+=x;
	}
	void add(int l,int r,int x){
		add(l,x);add(r+1,-x);
	}
	int query(int i){int ans=0;
		for(;i;i-=i&-i) ans+=a[i];
		return ans;
	}
}num;

pair<int,int> queryborder(int k){
	int l=1,r=n,lans,rans,mid;
	while(l<=r){
		mid=(l+r)>>1;
		if(num.query(mid)<k) l=mid+1;
		else lans=mid,r=mid-1;
	}
	l=1,r=n;
	while(l<=r){
		mid=(l+r)>>1;
		if(num.query(mid)<=k) rans=mid,l=mid+1;
		else r=mid-1;
	}
	return {lans,rans};
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	h.build(h.rt,1,n);
	for(int i=1;i<=n;i++) num.add(i,i,i),mx[i]=i;
	for(int st=1;st<n;st++){
		int k;cin>>k;
		pair<int,int> tmp=queryborder(k);
		int ls=tmp.first,lt=tmp.second;
		tmp=queryborder(k+1);
		int rs=tmp.first,rt=tmp.second;
		int lmx=mx[ls],rmx=mx[rs],dans=0,sum=0,lmxval=h.query(h.rt,1,n,lmx),rmxval=h.query(h.rt,1,n,rmx);
		if(lmxval>=rmxval){
			int l=lmx,r=lt,mid,d;dans=rt;
			while(l<=r){
				mid=(l+r)>>1;
				if(h.query(h.rt,1,n,mid)<rmxval) r=mid-1;
				else dans=mid,l=mid+1;
			}
			if(h.query(h.rt,1,n,dans)>rmxval) dans++;
			d=h.queryval(h.rt,1,n,dans,rmx);
			sum=rmxval*(rmx-dans+1)-d;
			h.update(h.rt,1,n,dans,rmx,rmxval);
		}else{
			int l=rs,r=rmx,mid,d;dans=rs;
			while(l<=r){
				mid=(l+r)>>1;
				if(h.query(h.rt,1,n,mid)<lmxval) l=mid+1;
				else dans=mid,r=mid-1;
			}
			if(h.query(h.rt,1,n,dans)>lmxval) dans--;
			d=h.queryval(h.rt,1,n,lmx,dans);
			sum=lmxval*(dans-lmx+1)-d;
			h.update(h.rt,1,n,lmx,dans,lmxval);
		}
		ans[ls]+=ans[rs]+sum;cout<<ans[ls]<<"\n";
		if(lmxval>=rmxval) mx[ls]=lmx;
		else mx[ls]=rmx;
		mx[rs]=0,ans[rs]=0;
		num.add(rs,n,-1);
	}
	return 0;
}

```
:::
