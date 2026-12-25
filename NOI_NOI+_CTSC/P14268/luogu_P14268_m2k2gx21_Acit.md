**思路**

真的没有那么复杂。

记 $R_i$ 为第 $i$ 个位置历史上能拓展到的最靠右的点，则答案显然为 ${\sum (R_i-i+1)}$。

考虑维护全为 $1$ 的连续段，将操作一二转化为区间赋值。然后对每次操作二，我们在线段树上二分找到最小的 $l$ 和最大的 $r$，满足区间 $[l,r]$ 均为 $1$，然后让区间内所有的 $R$ 对 $r$ 取较大值即可。

稍加思考可以发现 $R$ 是单调不减的，也就是说操作二中的区间取 max 可以用二分加区间推平实现，然后这题就做完了。

时间复杂度为 $O(n \log n)$。

**Code**

```cpp
#include<bits/stdc++.h>
#define int long long
#define forr(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int N=3e5+10;
int n,q;
#define ls k<<1
#define rs k<<1|1
#define mid ((l+r)>>1)
int tree[N<<2],tag[N<<2];
int tree2[N<<2],tag2[N<<2],sum2[N<<2];
//tree 维护连续段，tree2 维护 R 数组
void init(int k,int l,int r){
	tag[k]=-1;
	if(l==r)return tree2[k]=sum2[k]=l-1,void();
	init(ls,l,mid);init(rs,mid+1,r);
	tree2[k]=min(tree2[ls],tree2[rs]);
	sum2[k]=sum2[ls]+sum2[rs];
}
void pd(int k,int l,int r){
	if(tag[k]!=-1){
		tag[ls]=tag[rs]=tag[k];
		tree[ls]=tag[k]*(mid-l+1);
		tree[rs]=tag[k]*(r-mid);
		tag[k]=-1;
	}
}
void update(int k,int l,int r,int x,int y,int z){
	if(l>y||r<x)return ;
	if(x<=l&&r<=y){
		return tag[k]=z,tree[k]=(r-l+1)*z,void();
	}
	pd(k,l,r);
	update(ls,l,mid,x,y,z);update(rs,mid+1,r,x,y,z);
	tree[k]=tree[ls]+tree[rs];
}
int getr(int k,int l,int r,int x){
	if(tree[k]==r-l+1)return r;
	if(tree[k]==0)return -1;
	if(x<=mid){
		int val=getr(ls,l,mid,x);
		if(val==mid){
			int vv=getr(rs,mid+1,r,x);
			if(vv>0)return vv;
		}
		return val;
	}
	return getr(rs,mid+1,r,x);
}
int getl(int k,int l,int r,int x){
	if(tree[k]==r-l+1)return l;
	if(tree[k]==0)return -1;
	if(x>mid){
		int val=getl(rs,mid+1,r,x);
		if(val==mid+1){
			int vv=getl(ls,l,mid,x);
			if(vv>0)return vv;
		}
		return val;
	}
	return getl(ls,l,mid,x);
}
void pd2(int k,int l,int r){
	if(tag2[k]){
		tag2[ls]=tag2[rs]=tree2[ls]=tree2[rs]=tag2[k];
		sum2[ls]=tag2[k]*(mid-l+1);
		sum2[rs]=tag2[k]*(r-mid);
		tag2[k]=0;
	}
}
void mdf(int k,int l,int r,int x,int y,int z){
	if(l>y||r<x)return ;
	if(x<=l&&r<=y)return tag2[k]=tree2[k]=z,sum2[k]=(r-l+1)*z,void();
	pd2(k,l,r);
	mdf(ls,l,mid,x,y,z);mdf(rs,mid+1,r,x,y,z);
	tree2[k]=min(tree2[ls],tree2[rs]);
	sum2[k]=sum2[ls]+sum2[rs];
}
int getpl(int k,int l,int r,int x){
	if(l==r)return tree2[k]<x?l:-1;
	pd2(k,l,r);
	if(tree2[rs]<x)return getpl(rs,mid+1,r,x);
	return getpl(ls,l,mid,x);
}
void mmdf(int l,int r){
	update(1,1,n,l,r,1);
	int ll=getl(1,1,n,l),rr=getr(1,1,n,r);
	int pl=getpl(1,1,n,rr);
	pl=min(pl,rr);
	if(pl<ll)return ;
	mdf(1,1,n,ll,pl,rr);
}
char ch;
signed main(){
	ios::sync_with_stdio(0);
	cin>>n>>q;
	init(1,1,n);
	forr(i,1,n){
		cin>>ch;
		if(ch=='1'){
			mmdf(i,i);
		}
	}
	cout<<sum2[1]-(n+1)*n/2+n<<endl;
	forr(i,1,q){
		int op,l,r;
		cin>>l>>r>>op;
		if(op==1){
			mmdf(l,r);
		}else{
			update(1,1,n,l,r,0);
		}
		cout<<sum2[1]-(n+1)*n/2+n<<endl;
	}
	return 0;
}

```
