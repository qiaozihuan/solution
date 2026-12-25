设 $1$ 有 $m$ 个，中间 $m-1$ 个位置有 $d_{1:m-1}$ 个 $0$，显然 $1$ 全选。那么设第 $i$ 段选取 $i$ 个 $0$，则需满足：

$$x_i\le d_i\\ \sum _{j\le i}x_j\le i\\ \sum_{j>i}x_j\le m-i-1$$

设 $M=\sum x_j$，显然合法的 $M$ 是一段前缀；那么合并后两限制

$$M-m+i+1\le \sum _{j\le i}x_j\le i$$

设 $\sum _{j\le i}x_j$ 取值区间是 $[L_i,R_i]$，这一位是限制是 $[l_i,r_i]$ 则

$$L_i=\max(l_i,L_{i-1}),R_i=\min(r_i,R_{i-1}+d_i)$$

需满足 $L_i\le R_i$，即

$$M-m+i-1\le \min_j j+\sum_{k=j+1}^id_k$$

所以需计算即

$$M=\min_{i,j}m-i-1+j+\sum_{k=j+1}^id_k$$

所有 $d$ 减一之后就是区间最小子段和问题，线段树维护。

```cpp
#include<bits/stdc++.h>
using namespace std;
// #define int long long
const int maxn=5e5+5,INF=1e9;
struct node{int pre,suf,sum,res,tp;};
inline node operator +(node A,node B){
	if(!A.tp)return B;
	if(!B.tp)return A;
	return {min(A.pre,A.sum+B.pre),min(B.suf,A.suf+B.sum),A.sum+B.sum,min({A.res,B.res,A.suf+B.pre}),1};
}inline node GetN(int x){return {x,x,x,x,1};}
node xds[maxn<<2];
#define ls (k<<1)
#define rs (k<<1|1)
#define mid ((l+r)>>1)
void pushup(int k){xds[k]=xds[ls]+xds[rs];}
void build(int k,int l,int r){
	xds[k].tp=0;if(l==r)return ;
	build(ls,l,mid);build(rs,mid+1,r);
}
void modify(int k,int l,int r,int x,int tp){
	if(l==r){
		if(tp==-114)xds[k].tp=0;
		else xds[k]=GetN(tp);
		return ;
	}
	if(x<=mid)modify(ls,l,mid,x,tp);
	else modify(rs,mid+1,r,x,tp);
	pushup(k);
}
node query(int k,int l,int r,int x,int y){
	if(x<=l&&r<=y)return xds[k];
	// cerr<<"ask "<<l<<" "<<r<<" "<<x<<" "<<y<<" ?? "<<endl;
	if(mid<x)return query(rs,mid+1,r,x,y);
	if(y<=mid)return query(ls,l,mid,x,y);
	node res=query(ls,l,mid,x,y)+query(rs,mid+1,r,x,y);
	// cerr<<"merge "<<res.res<<endl;
	return res;
}
set<int> st;
int n,q,a[maxn];
namespace BIT{
	int c[maxn];
	void add(int p,int v){for(;p<=n;p+=p&-p)c[p]+=v;}
	int query(int p){int res=0;for(;p;p-=p&-p)res+=c[p];return res;}
	int ask(int l,int r){return query(r)-query(l-1);}
}
using namespace BIT;
signed main(){
	cin>>n>>q;for(int i=1;i<=n;i++)cin>>a[i];
	a[0]=a[n+1]=1;for(int i=0;i<=n+1;i++)if(a[i]==1)st.insert(i);
	for(int i=1;i<=n;i++)if(a[i]==1)add(i,1);build(1,1,n+2);
	for(int l=0,r;l<=n;l=r){
		while(a[l]==-1)++l;
		if(l>n)break;
		r=l+1;while(a[r]==-1)++r;
		modify(1,1,n+2,l+1,r-l-2);
	}
	for(int i=1;i<=q;i++){
		int tp,l,r;cin>>tp>>l;
		if(tp==1){
			if(a[l]==1){
				a[l]=-1;add(l,-1);
				auto it=st.find(l);
				--it;int L=*it;
				++it;++it;int R=*it;
				modify(1,1,n+2,l+1,-114);
				modify(1,1,n+2,L+1,R-L-2);
				st.erase(l);
			}else{
				a[l]=1;add(l,1);
				auto it=st.upper_bound(l);
				int R=*it;--it;int L=*it;
				modify(1,1,n+2,l+1,R-l-2);
				modify(1,1,n+2,L+1,l-L-2);
				st.insert(l);
			}
		}else{
			cin>>r;
			int m=ask(l,r);
			if(m<=1)cout<<m<<endl;
			else{
				int L=*st.lower_bound(l);
				auto it=st.upper_bound(r);--it;--it;int R=*it;
				cout<<m+m-1+min(0,query(1,1,n+2,L+1,R+1).res)<<endl;
			}
		}
	}
	return 0;
}
```
