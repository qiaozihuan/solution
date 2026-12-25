### [P11699 [ROIR 2025] 酸雨](https://www.luogu.com.cn/problem/P11699)

**标签：线段树，二分**

### Solution

大家好，我很喜欢线段树，所以此题我写了 6k 的线段树代码（

首先先用线段树上二分处理这个合并相邻两块，每次找到块后做一下后缀 $-1$ 就行了，记作 `Tree1`。

然后来拆式子：

$$\sum\limits_p\min(l_p,r_p)-h_p=\sum\limits_p l_p+r_p-\max(l_p,r_p)-h_p$$

$\max(l_p,r_p)$ 显然是全块的 $h_{\max}$，可以跟 $\sum h_p$ 一起维护，记作 `Tree2`。

最后考虑维护 $\sum l_p$ 和 $\sum r_p$，容易发现两块合并后，左块的所有 $r_p$ 要跟右块 $h_{\max}$ 进行 $\text{chkmax}$ 操作，可以写 beats 但没必要，因为显然块内的 $r_p$ 始终是单调的，直接线段树上二分找到位置后区间推平即可，记作 `Tree3`。$l_p$ 的维护同理，记作 `Tree4`。

然后 corner case 还是很多的，主要注意以下几点：

- 区间推平的 tag 为 $0$（初始值）时不能下放。

- `Tree3` 和 `Tree4` 内的线段树上二分找的是第一个满足要求的值的位置，但如果有多个相同的值后面的位置就都推平不到了。处理方法是找 $\max+1$ 的位置后再加减 $1$。

- 要特判 $l_p$ 和 $r_p$ 不用进行任何修改的情况。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 1000005
using namespace std;
struct tree{
	int v,lz,mx;
};
int n,m,a[N],s[N];
struct tree1{
	tree t[N];
	void push_up(int p){
		t[p].mx=max(t[p<<1].mx,t[p<<1|1].mx);
	}
	void push_down(int p){
		t[p<<1].lz+=t[p].lz,t[p<<1|1].lz+=t[p].lz;
		t[p<<1].mx+=t[p].lz,t[p<<1|1].mx+=t[p].lz,t[p].lz=0;
	}
	void build(int p,int l,int r){
		if(l==r){t[p].mx=l;return;}
		int mid=l+r>>1;
		build(p<<1,l,mid),build(p<<1|1,mid+1,r);
		push_up(p);
	}
	void modify(int p,int l,int r,int L,int R,int v){
		if(L<=l&&r<=R){t[p].mx+=v,t[p].lz+=v;return;}
		int mid=l+r>>1; push_down(p);
		if(L<=mid) modify(p<<1,l,mid,L,R,v);
		if(R>mid) modify(p<<1|1,mid+1,r,L,R,v);
		push_up(p);
	}
	int query(int p,int l,int r,int x){
		if(l==r) return l;
		int mid=l+r>>1; push_down(p);
		if(t[p<<1].mx>=x) return query(p<<1,l,mid,x);
		return query(p<<1|1,mid+1,r,x);
	}
}T1;
struct tree2{
	tree t[N];
	void push_up(int p){
		t[p].mx=max(t[p<<1].mx,t[p<<1|1].mx);
		t[p].v=t[p<<1].v+t[p<<1|1].v;
	}
	void build(int p,int l,int r){
		if(l==r){t[p].v=t[p].mx=a[l];return;}
		int mid=l+r>>1;
		build(p<<1,l,mid),build(p<<1|1,mid+1,r);
		push_up(p);
	}
	tree query(int p,int l,int r,int L,int R){
		if(L<=l&&r<=R) return t[p];
		int mid=l+r>>1; tree lt,rt,res;
		if(L<=mid) lt=query(p<<1,l,mid,L,R);
		if(R>mid) rt=query(p<<1|1,mid+1,r,L,R);
		if(L>mid) return rt; if(R<=mid) return lt;
		res.v=lt.v+rt.v,res.mx=max(lt.mx,rt.mx);
		return res;
	}
}T2;
struct tree3{
	tree t[N];
	void push_up(int p){
		t[p].mx=max(t[p<<1].mx,t[p<<1|1].mx);
		t[p].v=t[p<<1].v+t[p<<1|1].v;
	}
	void push_down(int p,int l,int r){
		if(!t[p].lz) return;
		int mid=l+r>>1;
		t[p<<1].lz=t[p<<1|1].lz=t[p].lz;
		t[p<<1].mx=t[p<<1|1].mx=t[p].lz;
		t[p<<1].v=(mid-l+1)*t[p].lz;
		t[p<<1|1].v=(r-mid)*t[p].lz;
		t[p].lz=0;
	}
	void build(int p,int l,int r){
		if(l==r){t[p].mx=t[p].v=a[l];return;}
		int mid=l+r>>1;
		build(p<<1,l,mid),build(p<<1|1,mid+1,r);
		push_up(p);
	}
	void modify(int p,int l,int r,int L,int R,int v){
		if(L<=l&&r<=R){t[p].mx=t[p].lz=v,t[p].v=(r-l+1)*v;return;}
		int mid=l+r>>1; push_down(p,l,r);
		if(L<=mid) modify(p<<1,l,mid,L,R,v);
		if(R>mid) modify(p<<1|1,mid+1,r,L,R,v);
		push_up(p);
	}
	int getmx(int p,int l,int r,int L,int R){
		if(L<=l&&r<=R) return t[p].mx;
		int mid=l+r>>1,res=0; push_down(p,l,r);
		if(L<=mid) res=max(res,getmx(p<<1,l,mid,L,R));
		if(R>mid) res=max(res,getmx(p<<1|1,mid+1,r,L,R));
		return res;
	}
	int getsum(int p,int l,int r,int L,int R){
		if(L<=l&&r<=R) return t[p].v;
		int mid=l+r>>1,res=0; push_down(p,l,r);
		if(L<=mid) res+=getsum(p<<1,l,mid,L,R);
		if(R>mid) res+=getsum(p<<1|1,mid+1,r,L,R);
		return res;
	}
	int query(int p,int l,int r,int L,int R,int v,int op){
		int mid=l+r>>1;
		if(l!=r) push_down(p,l,r);
		if(op){
			if(l==r) return l;
			if(t[p<<1].mx>=v) return query(p<<1,l,mid,L,R,v,1);
			return query(p<<1|1,mid+1,r,L,R,v,1);
		}
		if(L<=l&&r<=R){
			if(t[p].mx>=v){
				if(l==r) return l;
				if(t[p<<1].mx>=v) return query(p<<1,l,mid,L,R,v,1);
				return query(p<<1|1,mid+1,r,L,R,v,1);
			}
			return 0;
		}
		if(L<=mid){
			int tmp=query(p<<1,l,mid,L,R,v,op);
			if(tmp) return tmp;
		}
		if(R>mid){
			int tmp=query(p<<1|1,mid+1,r,L,R,v,op);
			if(tmp) return tmp;
		}
		return 0;
	}
}T4;
struct tree4{
	tree t[N];
	void push_up(int p){
		t[p].mx=max(t[p<<1].mx,t[p<<1|1].mx);
		t[p].v=t[p<<1].v+t[p<<1|1].v;
	}
	void push_down(int p,int l,int r){
		if(!t[p].lz) return;
		int mid=l+r>>1;
		t[p<<1].lz=t[p<<1|1].lz=t[p].lz;
		t[p<<1].mx=t[p<<1|1].mx=t[p].lz;
		t[p<<1].v=(mid-l+1)*t[p].lz;
		t[p<<1|1].v=(r-mid)*t[p].lz;
		t[p].lz=0;
	}
	void build(int p,int l,int r){
		if(l==r){t[p].mx=t[p].v=a[l];return;}
		int mid=l+r>>1;
		build(p<<1,l,mid),build(p<<1|1,mid+1,r);
		push_up(p);
	}
	void modify(int p,int l,int r,int L,int R,int v){
		if(L<=l&&r<=R){t[p].mx=t[p].lz=v,t[p].v=(r-l+1)*v;return;}
		int mid=l+r>>1; push_down(p,l,r);
		if(L<=mid) modify(p<<1,l,mid,L,R,v);
		if(R>mid) modify(p<<1|1,mid+1,r,L,R,v);
		push_up(p);
	}
	int getmx(int p,int l,int r,int L,int R){
		if(L<=l&&r<=R) return t[p].mx;
		int mid=l+r>>1,res=0; push_down(p,l,r);
		if(L<=mid) res=max(res,getmx(p<<1,l,mid,L,R));
		if(R>mid) res=max(res,getmx(p<<1|1,mid+1,r,L,R));
		return res;
	}
	int getsum(int p,int l,int r,int L,int R){
		if(L<=l&&r<=R) return t[p].v;
		int mid=l+r>>1,res=0; push_down(p,l,r);
		if(L<=mid) res+=getsum(p<<1,l,mid,L,R);
		if(R>mid) res+=getsum(p<<1|1,mid+1,r,L,R);
		return res;
	}
	int query(int p,int l,int r,int L,int R,int v,int op){
		int mid=l+r>>1;
		if(l!=r) push_down(p,l,r);
		if(op){
			if(l==r) return l;
			if(t[p<<1|1].mx>=v) return query(p<<1|1,mid+1,r,L,R,v,1);
			return query(p<<1,l,mid,L,R,v,1);
		}
		if(L<=l&&r<=R){
			if(t[p].mx>=v){
				if(l==r) return l;
				if(t[p<<1|1].mx>=v) return query(p<<1|1,mid+1,r,L,R,v,1);
				return query(p<<1,l,mid,L,R,v,1);
			}
			return 0;
		}
		if(R>mid){
			int tmp=query(p<<1|1,mid+1,r,L,R,v,op);
			if(tmp) return tmp;
		}
		if(L<=mid){
			int tmp=query(p<<1,l,mid,L,R,v,op);
			if(tmp) return tmp;
		}
		return 0;
	}
}T3;
signed main(){
	ios::sync_with_stdio(false);
	cin>>n,m=n-1;
	for(int i=1;i<=n;i++) cin>>a[i];
	int x,l,r,L,R,mxL,mxR,ll,rr;
	T1.build(1,1,n+1),T2.build(1,1,n),T3.build(1,1,n),T4.build(1,1,n);
	while(m--){
		cin>>x;
		l=T1.query(1,1,n+1,x),L=T1.query(1,1,n+1,x+1);
		r=L-1,R=T1.query(1,1,n+1,x+2)-1,T1.modify(1,1,n+1,L,n+1,-1);
		mxL=T2.query(1,1,n,l,r).mx,mxR=T2.query(1,1,n,L,R).mx;
		if(T3.getmx(1,1,n,l,r)<=mxR) ll=l;
		else ll=T3.query(1,1,n,l,r,mxR+1,0)+1;
		if(T4.getmx(1,1,n,L,R)<=mxL) rr=R;
		else rr=T4.query(1,1,n,L,R,mxL+1,0)-1;
		if(ll<=r) T3.modify(1,1,n,ll,r,mxR);
		if(L<=rr) T4.modify(1,1,n,L,rr,mxL);
		tree tmp=T2.query(1,1,n,l,R);
		cout<<T3.getsum(1,1,n,l,R)+T4.getsum(1,1,n,l,R)-(R-l+1)*tmp.mx-tmp.v<<endl;
	}
	return 0;
}
```
