# 前言
我怎么不知道 set 没线段树快呀。
# 思路
我们先将 $a$ 序列排序然后我们发现一个数能匹配的位置一定是一个前缀所以考虑一个很简单的贪心每一个数如果能选一定选能匹配的区间中最靠后的一个没选的，因为有区间询问所以考虑莫队，发现对于加数很好处理但是删数不太好处理（因为要涉及到调整）那么考虑回滚莫队，我们发现只需要将莫队的加数沿用过来即可。

具体来说就是对于加入的一个数 $a_i$ 算出他能匹配的最远位置 $x$ 然后取 $1\sim x$ 中找出最后一个未被选的将 $a_i$ 与那个位置匹配即可，但是因为回滚莫队的左半边是暴力做的为了不影响右边的取值所以考虑先将右边匹配完然后再匹配左边的，注意在做完之后要将左边的撤回，这个东西用 set 不难做到，但是我们的 set 底层逻辑是平衡树所以常数巨大，然后你会发现将 set 改成线段树就过了（在暴力的地方不用改还是可以用 set）。
# 代码
细节看代码吧。
```cpp
#include <bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include <ext/rope>
using namespace __gnu_pbds;
using namespace std;
#define fs complex<double>
#define pi acos(-1)
#define pb push_back
#define rep(i,x,y) for(register int i=x;i<=y;++i)
#define rep1(i,x,y) for(register int i=x;i>=y;--i)
#define fire signed
#define il inline
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<21],*p1=buf,*p2=buf;
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    while (ch < '0' || ch > '9') {ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
}
int T=1;
int n,m,z;
const int N=2e5+10;
int a[N],b[N];
int len;
multiset<int>s1;//值,剩的 
vector<pair<int,int>>v[N];
int arr[N],p[N],ans[N],res,pp[N];
#define bl(x) ((x-1)/len+1)
int ll[N];
struct node{
	int l,r;
	int cnt;
}tr[N<<2];
il void up(int x) {
	tr[x].cnt=tr[x<<1].cnt+tr[x<<1|1].cnt;
}
il void build(int u,int l,int r) {
	tr[u]={l,r};
	if(l==r) return;
	int mid=l+r>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
}
il void modify(int u,int x,int k) {
	if(tr[u].l==tr[u].r) {
		tr[u].cnt+=k;
		return;
	}
	int mid=tr[u].l+tr[u].r>>1;
	if(mid>=x) modify(u<<1,x,k);
	if(mid<x) modify(u<<1|1,x,k);
	up(u);
}
il int Ans(int u,int x) {
	if(tr[u].l>x) return -1;
	if(tr[u].cnt==tr[u].r-tr[u].l+1) return -1;
	if(tr[u].l==tr[u].r) return tr[u].l;
	int sum=Ans(u<<1|1,x);
	if(sum!=-1) return sum;
	return Ans(u<<1,x);
}
void solve() {
	in(n),in(m),in(z);
	int tot=0;
	rep(i,1,n) {
		int x;
		in(x);
		if(x<=z) {
			a[++tot]=x;
			arr[tot]=a[i];
		}
	}
	n=tot;
	len=sqrt(m);
	sort(arr+1,arr+1+n);
	int mm=unique(arr+1,arr+1+n)-arr-1;
	rep(i,1,n) a[i]=lower_bound(arr+1,arr+1+mm,a[i])-arr,s1.insert(a[i]);
	sort(a+1,a+1+n);
	rep(i,1,m) {
		in(b[i]);
		int k=z-b[i];
		p[i]=upper_bound(arr+1,arr+1+mm,k)-arr-1;
	}
	int qc;
	in(qc);
	rep(i,1,qc) {
		int l,r;
		in(l),in(r);;
		v[bl(l)].pb({r,i});
		ll[i]=l;
	}
	rep(i,1,bl(m)) sort(v[i].begin(),v[i].end());
	rep(i,1,bl(m)) {
		int R=min(m,i*len);
		res=0;
		vector<int>vv;
		build(1,1,n);
		rep(j,1,m) pp[j]=0;
		for(auto to:v[i]) {
			int r=to.first,id=to.second,l=ll[id];
			if(r-l+1<=len) {
				int res1=0;
				vector<int>pl;
				rep(j,l,r) {
					int kk=p[j];
					if(!s1.size()) {
						break;
					}
					auto it=s1.upper_bound(kk);
					if(it!=s1.begin()){
						it--;
						pp[j]=(*it);
						pl.pb(j);
						s1.erase(it);
						++res1;
					}
				}
				ans[id]=res1;
				for(auto to:pl) {
					s1.insert(pp[to]);
					pp[to]=0;
				}
			}else {
				while(R<r) {
					int x=R+1;
					R++;
					int rr=p[x];
					int kk=Ans(1,rr);
					if(~kk){
						modify(1,kk,1);
						pp[x]=kk;
						++res;
					}
				}
				int pl=0;
				vector<int>ve;
				rep(x,l,min(m,i*len)) {
					int rr=p[x];
					int kk=Ans(1,rr);
					if(~kk){
						ve.pb(x);
						modify(1,kk,1);
						pp[x]=kk;
						++pl;
					}
				}
				ans[id]=res+pl;
				for(auto tt:ve) modify(1,pp[tt],-1),pp[tt]=0;
			}
		}
	}
	rep(i,1,qc) printf("%d\n",ans[i]);
}
fire main() {
	while(T--) {
		solve();
	}
	return false;
}
```
