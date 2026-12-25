和 P4108 差不多吧。

## 分析

先考虑不修改时怎么求。由于我们的 $C$ 是前缀 $\max$，所以 $C_i$ 相同的一定是一段连续的区间，记为 $[l,r]$。那么就相当于求 $(\prod\limits_{i=l}^{r} B_i [B_i < C_i]) \times C_l ^{ \sum\limits_{i=l}^{r}[B_i \ge C_l] }$。那么这说明我们需要维护：区间内不不小于 $x$ 的数的数量；区间内小于 $x$ 的数的累乘。

对于修改 $B_i$，就是一个单点修改问题。我们只需要将 $i$ 所在的块重排。单次修改时间复杂度 $O(\sqrt{n}\log \sqrt{n})$。

对于修改 $A_i$，由于题目保证修改之后的值不减。说明我们 $i$ 之后的前缀最大值不减。我们可以二分找到一段区间 $[l,r]$，表示这段区间的 $C_j$ 都将会变成 $A_i$。那么我们是可以求出这段区间原本的价值的，也可以直接求出这段区间全部覆盖成 $A_i$ 的价值。不难发现，我们改变的区间一定是完整的，除了 $i$ 所在的区间。证明简单。那么我们使用线段树维护。对于前缀 $\max$ 为 $A_i$ 的区间的价值存在 $l=i,r=i$ 这个位置。就可以直接是单点修改，区间清空了。最后的答案就是线段树根节点的权值。时间复杂度 $O(q\sqrt{n}\log n+q\log n)$。找到最后一个 $\le A_i$ 的位置可以线段树上二分，可以合在一棵线段树上搞。

## 代码

```cpp
il void up(int u){
	tr[u].mx=max(tr[ls(u)].mx,tr[rs(u)].mx);
	tr[u].mul=tr[ls(u)].mul*tr[rs(u)].mul%p;
	tr[u].s=tr[ls(u)].s+tr[rs(u)].s;
	return ;
}
il void down(int u){
	if(!tr[u].tag) return ;
	tr[ls(u)].tag=1,tr[rs(u)].tag=1;
	tr[ls(u)].mul=tr[rs(u)].mul=1;
	tr[ls(u)].s=tr[rs(u)].s=0;
	tr[u].tag=0;
	return ;
}
il void build(int u,int l,int r){
	tr[u].l=l,tr[u].r=r;
	if(l==r) return tr[u].mul=1,tr[u].mx=a[l],void(0);
	int mid=l+r>>1;
	build(ls(u),l,mid),build(rs(u),mid+1,r);
	return up(u),void(0);
}
il void modify1(int u,int l,int r){
	if(tr[u].l>=l&&tr[u].r<=r){
		tr[u].s=0;
		tr[u].tag=1,tr[u].mul=1;
		return ;
	}
	down(u);
	int mid=tr[u].l+tr[u].r>>1;
	if(l<=mid) modify1(ls(u),l,r);
	if(mid< r) modify1(rs(u),l,r);
	return up(u),void(0);
}
il void modify2(int u,int x,int k){
	if(tr[u].l==tr[u].r) return tr[u].s=1,tr[u].mul=k,void(0);
	down(u);
	int mid=tr[u].l+tr[u].r>>1;
	if(x<=mid) modify2(ls(u),x,k);
	else modify2(rs(u),x,k);
	return up(u),void(0);
}
il void modify3(int u,int x,int k){
	if(tr[u].l==tr[u].r) return tr[u].mx=k,void(0);
	down(u);
	int mid=tr[u].l+tr[u].r>>1;
	if(x<=mid) modify3(ls(u),x,k);
	else modify3(rs(u),x,k);
	return up(u),void(0);
}
il int query(int u,int l,int r){
	if(tr[u].l>=l&&tr[u].r<=r) return tr[u].mx;
	down(u);
	int mid=tr[u].l+tr[u].r>>1;
	if(l<=mid&&mid< r) return max(query(ls(u),l,r),query(rs(u),l,r));
	if(l<=mid) return query(ls(u),l,r);
	if(mid< r) return query(rs(u),l,r); 
}
il int Query_(int u,int l,int r){
	if(tr[u].l>=l&&tr[u].r<=r) return tr[u].s;
	down(u);
	int mid=tr[u].l+tr[u].r>>1;
	if(l<=mid&&mid< r) return Query_(ls(u),l,r)+Query_(rs(u),l,r);
	if(l<=mid) return Query_(ls(u),l,r);
	if(mid< r) return Query_(rs(u),l,r);
}
il int Query(int l,int r,int x){
	int bl=id(l),br=id(r);
	if(bl==br){
		int res=1;
		for(re int i=l;i<=r;++i) res=res*min(b[i],x)%p;
		return res;
	}
	int res=1;
	for(re int i=l;i<=bl*len;++i) res=res*min(b[i],x)%p;
	for(re int i=(br-1)*len+1;i<=r;++i) res=res*min(b[i],x)%p;
	for(re int i=bl+1;i< br;++i){
		int le=(i-1)*len+1,ri=i*len,w=le-1;
		while(le<=ri){
			int mid=le+ri>>1;
			if(b_[mid]<x) w=mid,le=mid+1;
			else ri=mid-1;
		}
		if(w>=(i-1)*len+1) res=res*s[w]%p;
		res=res*qmi(x,i*len-w,p)%p;
	} 
	return res;
}
il int get(int x){
	int l=1,r=x,w=-1;
	while(l<=r){
		int mid=l+r>>1;
		if(Query_(1,mid,x)>=1) w=mid,l=mid+1;
		else r=mid-1;
	}
	return w;
}
il int get_(int x){
	int l=x,r=n,w=n+1;
	while(l<=r){
		int mid=l+r>>1;
		if(Query_(1,x,mid)>=1) w=mid,r=mid-1;
		else l=mid+1;
	}
	return w;
}

il void solve(){
	n=rd,q=rd,len=sqrt(n);
	for(re int i=1;i<=n;++i) a[i]=rd;
	for(re int i=1;i<=n;++i) b[i]=rd,b_[i]=b[i];
	build(1,1,n);
	for(re int i=1;i<=id(n);++i){
		int l=(i-1)*len+1,r=min(n,i*len);
		sort(b_+l,b_+r+1);
		s[l]=b_[l];
		for(re int j=l+1;j<=r;++j) s[j]=s[j-1]*b_[j]%p;
	}
	int u=1;
	while(u<=n){
		int x=a[u];
		int l=u,r=n,w=-1;
		while(l<=r){
			int mid=l+r>>1;
			if(query(1,1,mid)<=x) w=mid,l=mid+1;
			else r=mid-1;
		}
		int Val=Query(u,w,a[u]);
		modify2(1,u,Val),u=w+1;
	}
	while(q--){
		int op=rd,x=rd,y=rd;
		if(op==1){
			b[x]=y;
			int K=id(x);
			int l=(K-1)*len+1,r=min(n,K*len);
			for(re int i=l;i<=r;++i) b_[i]=b[i];
			sort(b_+l,b_+r+1);
			s[l]=b_[l];
			for(re int j=l+1;j<=r;++j) s[j]=s[j-1]*b_[j]%p;	
			int le=get(x),ri=get_(x+1)-1;
			int Val=Query(le,ri,a[le]);
			modify2(1,le,Val);
		}
		else{
			if(query(1,1,x)>=y){
				a[x]=y;goto Ed;
			}
			modify3(1,x,y),a[x]=y;
			if(x>1){
				int val=query(1,1,x-1);
				int l=1,r=x-1,w=-1;
				while(l<=r){
					int mid=l+r>>1;
					if(query(1,1,mid)>=val) w=mid,r=mid-1;
					else l=mid+1;
				}
				int Val_=Query(w,x-1,val);
				modify2(1,w,Val_);
			}
			int l=x,r=n,w=-1;
			while(l<=r){
				int mid=l+r>>1;
				if(query(1,1,mid)<=a[x]) w=mid,l=mid+1;
				else r=mid-1;			
			}
			modify1(1,x,w);
			int Val=Query(x,w,a[x]);
			modify2(1,x,Val);
		}Ed:;
		printf("%lld\n",tr[1].mul);
	}
    return ;
}
```
