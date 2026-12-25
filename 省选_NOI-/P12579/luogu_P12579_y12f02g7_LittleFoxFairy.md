注意到解 $n$ 元一次方程得有 $n$ 个方程，所以你至少要有 $n$ 次本质不同的询问。

考虑从 $[1,n]$ 开始缩小，贪心地哪边代价小往哪边走，然后发现在询问中间的区间的时候两边的值都已知了，所以你把两边的带上是不劣的。问题就变为总共 $n$ 个前后缀的贡献和的最小值。

::::info[暴力]
	int pre[N],suf[N];
	void solve() {
		rep(i,1,n) pre[i]=__gcd(pre[i-1],a[i]);
		Rep(i,n,1) suf[i]=__gcd(suf[i+1],a[i]);
		int res=pre[n],len=n-1;
		int l=n-1,r=2;
		while (len--) {
			if (pre[l]<suf[r]) res+=pre[l],l--;
			else res+=suf[r],r++;
		}
		cout<<res<<endl;
		while (m--) {
			int p,x;cin>>p>>x;
			a[p]=x;
			rep(i,1,n) pre[i]=__gcd(pre[i-1],a[i]);
			Rep(i,n,1) suf[i]=__gcd(suf[i+1],a[i]);
			int res=pre[n],len=n-1;
			int l=n-1,r=2;
			while (len--) {
				if (pre[l]<suf[r]) res+=pre[l],l--;
				else res+=suf[r],r++;
			}
			cout<<res<<endl;
		}
		return ;
	}
::::

考虑优化，注意到前后缀 $\gcd$ 的变化至多 $\log$ 次，所以你暴力把所有连续段拉出来做就是对的。

找连续段用线段树二分，总时间复杂度 $O(n\log^2 n)$。

::::info[Code]
```cpp
#include<bits/stdc++.h>
#define int long long 
#define pb push_back
#define eb emplace_back
#define pii pair<int,int>
#define rep(i,a,b) for(int i=(a);i<=(b);i++)
#define Rep(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int N=2e5+10;

int n,m,a[N];
inline int read() {
	int res=0,f=1;
	char op=getchar();
	while (op<'0' or op>'9') {
		if (op=='-') f=-1;
		op=getchar();
	}
	while (op>='0' and op<='9') res=(res<<3)+(res<<1)+(op-'0'),op=getchar();
	return res*f;
}
namespace sub {
	int pre[N],suf[N];
	void solve() {
		rep(i,1,n) pre[i]=__gcd(pre[i-1],a[i]);
		Rep(i,n,1) suf[i]=__gcd(suf[i+1],a[i]);
		int res=pre[n],len=n-1;
		int l=n-1,r=2;
		while (len--) {
			if (pre[l]<suf[r]) res+=pre[l],l--;
			else res+=suf[r],r++;
		}
		cout<<res<<endl;
		while (m--) {
			int p,x;cin>>p>>x;
			a[p]=x;
			rep(i,1,n) pre[i]=__gcd(pre[i-1],a[i]);
			Rep(i,n,1) suf[i]=__gcd(suf[i+1],a[i]);
			int res=pre[n],len=n-1;
			int l=n-1,r=2;
			while (len--) {
				if (pre[l]<suf[r]) res+=pre[l],l--;
				else res+=suf[r],r++;
			}
			cout<<res<<endl;
		}
		return ;
	}
}
struct node {
	int l,r,val;
#define ls u<<1
#define rs u<<1|1
#define val(u) (t[u].val)
}t[N<<2];
void push_up(int u) {
	val(u)=__gcd(val(ls),val(rs));
	return ;
}
void build(int u,int l,int r) {
	t[u].l=l,t[u].r=r;
	if (l==r) {
		val(u)=a[l];
		return ;
	}
	int mid=l+r>>1;
	build(ls,l,mid),build(rs,mid+1,r);
	return push_up(u);
}
void modify(int u,int p,int x) {
	if (t[u].l==t[u].r) {
		val(u)=x;
		return ;
	}
	int mid=t[u].l+t[u].r>>1;
	if (p<=mid) modify(ls,p,x);
	else modify(rs,p,x);
	return push_up(u);
}
int query(int u,int l,int r) {
	if (t[u].l>=l and t[u].r<=r) return val(u);
	int mid=t[u].l+t[u].r>>1;
	if (r<=mid) return query(ls,l,r);
	if (l>mid) return query(rs,l,r);
	return __gcd(query(ls,l,r),query(rs,l,r));
}
int querypre(int u,int x,int sum) {
//	cout<<t[u].l<<" "<<t[u].r<<endl;
	if (t[u].l==t[u].r) return t[u].l;
	int mid=t[u].l+t[u].r>>1,now=__gcd(val(ls),sum);
	if (now<x) return querypre(ls,x,sum);
	else return querypre(rs,x,now);
}
int querysuf(int u,int x,int sum) {
	if (t[u].l==t[u].r) return t[u].l;
	int mid=t[u].l+t[u].r>>1,now=__gcd(val(rs),sum);
	if (now<x) return querysuf(rs,x,sum);
	else return querysuf(ls,x,now);
}
inline int calc() {
	vector<pii> vec;
	const int up=val(1);
	int now=1;
	while (1) {
		int val=query(1,1,now);
		if (val==up) {
			int nxt=n+1;
			vec.eb(val,nxt-1-now+1);
			break;
		}
		int nxt=querypre(1,val,0);
//		cout<<now<<" "<<nxt-1<<" "<<val<<endl;
		vec.eb(val,nxt-1-now+1);
		if (nxt==n+1) break;
		now=nxt;
	}
	now=n;
	while (1) {
		int val=query(1,now,n);
		if (val==up) {
			int nxt=0;
			if (nxt+2<=now) vec.eb(val,now-(nxt+2)+1);
			break;
		}
		int nxt=querysuf(1,val,0);
//		cout<<nxt+1<<" "<<now<<" "<<val<<endl;
		vec.eb(val,now-(nxt+1)+1);
		now=nxt;
	}
	int len=n,res=0;
	sort(vec.begin(),vec.end());
	for (auto [x,siz] : vec) {
		if (siz>=len) {
			res+=x*len;
			break;
		}
		res+=x*siz,len-=siz;
	}
	return res;
}
signed main() {
//	freopen("gobinum.in","r",stdin);
//	freopen("gobinum.out","w",stdout);
	n=read(),m=read();
	rep(i,1,n) a[i]=read();
//	if (n*m<=1e8) {
//		sub::solve();
//		return 0;
//	}
	build(1,1,n);
//	cout<<querypre(1,20,0)<<endl;
	printf("%lld\n",calc());
	while (m--) {
		int p,x;p=read(),x=read();
		modify(1,p,x);
		printf("%lld\n",calc());
	}
	return (0-0);
}
```
