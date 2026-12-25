#### 思路分析

先写出能 $n^2$ 求的答案式子，我们发现一个点不被淹没即左右至少有一边没有严格大于它的数，及其为前缀或后缀最大值时满足，由于前缀最大和后缀最大的交为所有的最大值，故我们只需求出前缀最大的数目和后缀最大的数目即可。

对于询问 $5$，设 $l_i=\max_{j=l}^{i}(h_j),r_i=\max_{j=i}^{r}(h_j)$，则答案为 $\min(l_i,r_i)-h_i$ 知和，我们把序列按照最左边的最大值 $l$，最右边的最大值 $r$ 分为三段，容易发现左边那一项在一开始由 $l$ 决定，在中间时即为最大值，在后面由 $r$ 决定，那么我们若能快速求出一个区间的 $l$ 或者 $r$ 和就能做完。


我们发现两种情况均和前/后缀最大有关，考虑单侧递归，后面的部分比较简单，依情况往一边递归即可，复杂度 $\mathcal{O}(n\log ^2 n)$，常数巨大。



#### 完整代码


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=(k);i<=(n);i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=2e5+10;
const int M=110;
const int K=21;
const int inf=1e18;
const int mod=998244353;
struct Seg{
	struct node{
		int l,r;
		bool is;
		int tag,add;
		int mx,mxl,mxr,nmx;
		int sum;
		int spre,npre;
	}tr[N<<2];
	int h[N];
	void addtag(int p,bool is,int tag,int add){
		if (is){
			tr[p].add=0;
			tr[p].is=1;
			tr[p].tag=tag;
			tr[p].mx=tag,tr[p].mxl=tr[p].l,tr[p].mxr=tr[p].r;
			tr[p].nmx=(tr[p].r-tr[p].l+1);
			tr[p].npre=(tr[p].r-tr[p].l+1);
			tr[p].spre=tr[p].sum=(tr[p].r-tr[p].l+1)*tag;
		}
		tr[p].add+=add;
		tr[p].mx+=add;
		tr[p].sum+=(tr[p].r-tr[p].l+1)*add,tr[p].spre+=(tr[p].r-tr[p].l+1)*add;
	}
	pair<int,int> qrpre(int p,int k){//单侧递归左边给的pre是k 
//		cerr<<p<<'\n';
	//分别是<spre,npre> >
		if (tr[p].l==tr[p].r){
//			cout<<tr[p].mx<<'\n';
			if (tr[p].mx>=k) return mpr(tr[p].mx,1);
			else return mpr(k,0);
		}
		pushdown(p);
		if (tr[ls(p)].mx>=k){
			int spre=tr[p].spre,npre=tr[p].npre;
			spre-=tr[ls(p)].spre,npre-=tr[ls(p)].npre;
			pair<int,int>g=qrpre(ls(p),k);
			g.first+=spre,g.second+=npre;
			return g;
		}
		else{
			pair<int,int>g=qrpre(rs(p),k);
			g.first+=k*(tr[ls(p)].r-tr[ls(p)].l+1);
			return g;
		}
	}
	void pushup(int p){
		tr[p].mx=max(tr[ls(p)].mx,tr[rs(p)].mx);
		tr[p].sum=tr[ls(p)].sum+tr[rs(p)].sum;
		tr[p].nmx=0;
		if (tr[p].mx==tr[ls(p)].mx) tr[p].nmx+=tr[ls(p)].nmx,tr[p].mxl=tr[ls(p)].mxl;
		else tr[p].mxl=tr[rs(p)].mxl;
		if (tr[p].mx==tr[rs(p)].mx) tr[p].nmx+=tr[rs(p)].nmx,tr[p].mxr=tr[rs(p)].mxr;
		else tr[p].mxr=tr[ls(p)].mxr;
		tr[p].npre=tr[ls(p)].npre,tr[p].spre=tr[ls(p)].spre;
		pair<int,int>g=qrpre(rs(p),tr[ls(p)].mx);
//		cout<<p<<' '<<g.first<<' '<<g.second<<"AA\n";
		tr[p].spre+=g.first,tr[p].npre+=g.second;
	}
	void pushdown(int p){
		addtag(ls(p),tr[p].is,tr[p].tag,tr[p].add);
		addtag(rs(p),tr[p].is,tr[p].tag,tr[p].add);
		tr[p].is=tr[p].tag=tr[p].add=0;
	}
	void build(int p,int l,int r){
		tr[p].l=l,tr[p].r=r;
		if (l==r){
			tr[p].mx=tr[p].spre=tr[p].sum=h[l];
			tr[p].mxl=tr[p].mxr=l;
			tr[p].nmx=tr[p].npre=1;
			return;
		}
		int mid=(l+r)>>1;
		build(ls(p),l,mid);
		build(rs(p),mid+1,r);
		pushup(p);
//		cout<<tr[p].l<<' '<<tr[p].r<<"  "<<tr[p].npre<<'\n';
	}
	pair<int,pair<int,int> >qry(int p,int l,int r,int k){
//		cout<<p<<" "<<l<<' '<<r<<' '<<k<<"ASASFASF\n";
		//<spre,<npre,mx> >
		if (l<=tr[p].l && tr[p].r<=r){
			pair<int,int>x=qrpre(p,k);
			return mpr(x.first,mpr(x.second,max(k,tr[p].mx)));
		}
		pushdown(p);
		int mid=(tr[p].l+tr[p].r)>>1;
		if (l<=mid && mid+1<=r){
			pair<int,pair<int,int> >gl=qry(ls(p),l,r,k);
			pair<int,pair<int,int> >gr=qry(rs(p),l,r,gl.second.second);
			gr.first+=gl.first;
			gr.second.first+=gl.second.first;
			return gr;
		}
		else if (l<=mid){
			return qry(ls(p),l,r,k);
		}
		else return qry(rs(p),l,r,k);
	}
	void upd(int p,int l,int r,bool is,int tag,int add){
		if (l<=tr[p].l && tr[p].r<=r){
			addtag(p,is,tag,add);
			return;
		}
		int mid=(tr[p].l+tr[p].r)>>1;
		pushdown(p);
		if (l<=mid) upd(ls(p),l,r,is,tag,add);
		if (mid+1<=r) upd(rs(p),l,r,is,tag,add);
		pushup(p);
	}
	pair<pair<int,int>,pair<int,int> >gt(int p,int l,int r){
//		cerr<<p<<'\n';
		if (l<=tr[p].l && tr[p].r<=r){
			return mpr(mpr(tr[p].mx,tr[p].nmx),mpr(tr[p].mxl,tr[p].mxr));
		}
		int mid=(tr[p].l+tr[p].r)>>1;
		pushdown(p);
		if (l<=mid && mid+1<=r){
			pair<pair<int,int>,pair<int,int> >gl=gt(ls(p),l,r);
			pair<pair<int,int>,pair<int,int> >gr=gt(rs(p),l,r);
			if (gl.first.first==gr.first.first){
				gl.first.second+=gr.first.second;
				gl.second.second=gr.second.second;
				return gl;
			}
			else if (gl.first.first>gr.first.first) return gl;
			return gr;
		}
		else if (l<=mid){
			return gt(ls(p),l,r);
		}
		else{
			return gt(rs(p),l,r);
		}
	}
	int gsum(int p,int l,int r){
		if (l<=tr[p].l && tr[p].r<=r) return tr[p].sum;
		pushdown(p);
		int mid=(tr[p].l+tr[p].r)>>1,ans=0;
		if (l<=mid) ans+=gsum(ls(p),l,r);
		if (mid+1<=r) ans+=gsum(rs(p),l,r);
		return ans;
	}
}A,B;

int n,q,op,ql,qr,qx;
int p[N];
int ml[N],mr[N];
signed main(){	
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>q;
	F(i,1,n) cin>>p[i],A.h[i]=p[i],B.h[n-i+1]=p[i];
	A.build(1,1,n);
	B.build(1,1,n);
	while (q--){
		cin>>op;
		if (op==1){
			cin>>ql>>qx;
			A.upd(1,ql,ql,1,qx,0);
			B.upd(1,n-ql+1,n-ql+1,1,qx,0);
		}
		else if (op==2){
			cin>>ql>>qr>>qx;
			A.upd(1,ql,qr,1,qx,0);
			B.upd(1,n-qr+1,n-ql+1,1,qx,0);
		}
		else if (op==3){
			cin>>ql>>qr>>qx;
			A.upd(1,ql,qr,0,0,qx);
			B.upd(1,n-qr+1,n-ql+1,0,0,qx);
		}
		else if (op==4){
			cin>>ql>>qr;
			pair<int,pair<int,int> >gl=A.qry(1,ql,qr,-1);
			pair<int,pair<int,int> >gr=B.qry(1,n-qr+1,n-ql+1,-1);
			pair<pair<int,int>,pair<int,int> >g=A.gt(1,ql,qr);
//			cout<<g.first.first<<"  "<<g.second.first<<" "<<g.second.second<<' ';
			cout<<gl.second.first+gr.second.first-g.first.second<<'\n';
		}
		else{
			cin>>ql>>qr;
			pair<pair<int,int>,pair<int,int> >g=A.gt(1,ql,qr);
			int ans=0;
			if (g.second.first>ql){
//			cout<<ql<<' '<<g.second.first-1<<'\n';
				pair<int,pair<int,int> >f=A.qry(1,ql,g.second.first-1,-1);
				ans+=f.first;
			}
			if (g.second.second<qr){
//				cerr<<n-qr+1<<' '<<n-g.second.second<<'\n';
				pair<int,pair<int,int> >f=B.qry(1,n-qr+1,n-g.second.second,-1);
				ans+=f.first;
			}
			ans+=g.first.first*(g.second.second-g.second.first+1);
			ans-=A.gsum(1,ql,qr);
			cout<<ans<<'\n';
		}
	}
	return 0;
}
```
