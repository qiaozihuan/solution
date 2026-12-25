# 前言
第一道自己做出来的黑题，当然是要记录一下的。
# 思路
首先你能想出一个 $n^2$ 的 dp，我们定义 $f_i,g_i$ 表示以 $i$ 结尾的最多能分的段数以及方案数，然后转移就是 $f_i=\max(f_{j-1}+1)$ 其中 $j-i+1\leq \min(d_i\sim d_j),j-i+1\geq \max(c_i\sim c_j)$，有了这两个式子我们就可以一下想到分治维护 dp 了，这里只需要分类讨论四种情况即可。

下面我们设分治区间为 $l\sim mid\sim r$ 然后 $\min(d_i\sim d_j)=mn,mx=\max(c_i,c_j)$ 以及 $l1,r1$ 表示使得 $\min(d_{l1}\sim d_j)=\min(d_{mid+1}\sim d_j)$ 最小的 $l1$，$r1$ 也同理，还有 $i,j$ 表示转移过来的下标和被转移点的下标。

- 如果 $mx,mn$ 都在 $mid+1\sim r$ 这一段中，我们可以把式子化为 $j+1-mx\geq i,j-mn+1\leq i$ 因为要满足 $mx,mn$ 都在 $mid+1\sim r$ 中所以 $i\geq \max(l1,r1)$，相当于在一段区间中求 $f_{i-1}$ 的最大值以及方案数之和，可以用线段树轻松处理。
- 如果 $mx,mn$ 都在 $l\sim mid$ 中，那么首先需要满足 $i<\min(l1,r1)$ 然后还以化式子 $j+1\leq mn+i,j+1\geq mx+i$ 那么我们发现这是求一个前缀中满足 $j+1\leq nm+i,j+1\geq mx+i$ 的 $f_{i-1}$ 的最大值，那么我们直接把 $j+1$ 挂在 $\min(l1,r1)-1$ 那个位置上查询 $j+1$ 的答案每次修改 $mx+i\sim mn+i$ 这一段区间的最大值即可。
- 然后就是两种分居两边的情况了，其实这两种情况类似讲了一种应该就懂了，我们设 $l1<r1$ 那么我们发现只会出现 $mx$ 在 $l\sim mid$ 中 $mn$ 在 $mid+1\sim r$ 中的情况，那么我们依旧考虑话式子 $j-mn+1\leq i,j+1\geq mx+i$ 考虑一下这个式子的形式 $i\geq \max(j-mn+1,l1),i<r1,j+1\geq mx+i$ 那么对于这个三维偏序考虑离线按 $j+1$ 以及 $mx+i$ 排序对于修改就把 $f_{i-1}$ 修改到 $i$ 上如果是查询就查询 $\max(j-mn+1,l1)\sim r1-1$ 这一段的最大值即可。
- 另一种情况类似也是离线就可以处理了。

这种做法常数比较大，所以略需要卡常，这种处理方案数的线段树切记只能处理区间修改和单点查询或者区间查询单点修改的情况，上述正好是这两种情况所以也是很好处理的。

由于需要卡常所以在区间长度小于 $200$ 的时候还是跑暴力更优。
# 代码
~~石山代码~~。
```cpp
#include <bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include <ext/rope>
using namespace __gnu_pbds;
using namespace std;
#define pb push_back
#define rep(i,x,y) for(register int i=x;i<=y;++i)
#define rep1(i,x,y) for(register int i=x;i>=y;--i)
#define fire signed
#define il inline
template<class T> il void print(T x) {
	if (x > 9) print(x / 10);
	putchar(x % 10 + '0');
}
constexpr int bufsize = 230005;
char *f1, *f2, buf[bufsize];
char gtchar() {return f1 == f2 && (f1 = buf + fread(f2 = buf, 1, bufsize, stdin)) == buf? EOF: *f2++;}
template<class T> il void in(T &x) {
    x = 0; char ch = gtchar();
    while (ch < '0' || ch > '9') {ch = gtchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = gtchar(); }
}
int T=1;
const int N=1e6+10,mod=1e9+7,inf=1e9;
int f[N];
int g[N];
int c[N],d[N];
int n;
struct nodek{
	int l,r;
	int mx,mn;
}t1[N<<2];
il void up2(int x) {
	t1[x].mx=max(t1[x<<1].mx,t1[x<<1|1].mx);
	t1[x].mn=min(t1[x<<1].mn,t1[x<<1|1].mn);
}
il void build(int u,int l,int r) {
	t1[u]={l,r};
	if(l==r) {
		t1[u].mx=c[l];
		t1[u].mn=d[l];
		return;
	}
	int mid=l+r>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	up2(u);
}
il int Ansc(int u,int l,int r) {
	if(t1[u].l>=l&&t1[u].r<=r) {
		return t1[u].mx;
	}
	int mid=t1[u].l+t1[u].r>>1;
	int res=0;
	if(mid>=l) res=Ansc(u<<1,l,r);
	if(mid<r) res=max(res,Ansc(u<<1|1,l,r));
	return res;
}
il int Ansd(int u,int l,int r) {
	if(t1[u].l>=l&&t1[u].r<=r) {
		return t1[u].mn;
	}
	int mid=t1[u].l+t1[u].r>>1;
	int res=inf;
	if(mid>=l) res=Ansd(u<<1,l,r);
	if(mid<r) res=min(res,Ansd(u<<1|1,l,r));
	return res;
}
struct node{
	int mx;
	int cnt;
}tr[N<<2];
il void up(int x) {
	tr[x].mx=max(tr[x<<1].mx,tr[x<<1|1].mx);
	tr[x].cnt=0;
	if(tr[x].mx==tr[x<<1].mx) tr[x].cnt=tr[x<<1].cnt;
	if(tr[x].mx==tr[x<<1|1].mx) tr[x].cnt+=tr[x<<1|1].cnt,tr[x].cnt%=mod;
}
il void modify(int u,int l,int r,int x,int f,int g) {
	if(l==r) {
		tr[u].mx=f;
		tr[u].cnt=g;
		return;
	}
	int mid=l+r>>1;
	if(mid>=x) modify(u<<1,l,mid,x,f,g);
	else modify(u<<1|1,mid+1,r,x,f,g);
	up(u);
}
il pair<int,int> Ans(int u,int l,int r,int ql,int qr) {
	if(ql>qr) return {-inf,0};
	if(l>=ql&&r<=qr) {
		return {tr[u].mx,tr[u].cnt};
	}
	int mid=l+r>>1;
	pair<int,int>res={-inf,0};
	if(mid>=ql) res=Ans(u<<1,l,mid,ql,qr);
	if(mid<qr) {
		pair<int,int>res1=Ans(u<<1|1,mid+1,r,ql,qr);
		if(res.first==res1.first) res.second+=res1.second,res.second%=mod;
		else if(res.first<res1.first) res=res1;
	}
	return res;
}
struct nodes{
	int mx;
	int cnt;
}tt[N*4];
il void clr(int u,int l,int r,int l1,int r1) {
	if(l1>r1) return;
	tt[u]={-inf,0};
	if(l>=l1&&r<=r1) return;
	int mid=l+r>>1;
	if(mid>=l1) clr(u<<1,l,mid,l1,r1);
	if(mid<r1) clr(u<<1|1,mid+1,r,l1,r1);
}
#define xwe cute
vector<int>v[N];
il void modify(int u,int l,int r,int ml,int mr,int k,int cnt) {
	if(l>=ml&&r<=mr) {
		if(tt[u].mx==k) tt[u].cnt+=cnt,tt[u].cnt%=mod;
		else if(tt[u].mx<k) {
			tt[u].cnt=cnt;
			tt[u].mx=k;
		}
		return;
	}
	int mid=l+r>>1;
	if(mid>=ml) modify(u<<1,l,mid,ml,mr,k,cnt);
	if(mid<mr) modify(u<<1|1,mid+1,r,ml,mr,k,cnt);
}
il pair<int,int> Ans(int u,int l,int r,int k) {
	pair<int,int>res={tt[u].mx,tt[u].cnt};
	if(l==r) return res;
	int mid=l+r>>1;
	if(mid>=k) {
		pair<int,int>lst=Ans(u<<1,l,mid,k);
		if(lst.first==res.first) res.second=(res.second+lst.second)%mod;
		else if(lst.first>res.first) res=lst;
	}else{
		pair<int,int>lst=Ans(u<<1|1,mid+1,r,k);
		if(lst.first==res.first) res.second=(res.second+lst.second)%mod;
		else if(lst.first>res.first) res=lst;
	}
	return res;
}
struct node1{
	int val,f;
	int l,r,id;
	il friend bool operator<(const node1&a,const node1&b) {
		if(a.val!=b.val) return a.val<b.val;
		return a.f<b.f;
	}
}s[N];
struct node2{
	int val,f;
	int l,r,id;
	il friend bool operator<(const node2&a,const node2&b) {
		if(a.val!=b.val) return a.val>b.val;
		return a.f<b.f;
	}
}s1[N];
int idx,idx1;
il void clr1(int u,int l,int r,int x) {
	tr[u]={-inf,0};
	if(l==r) return;
	int mid=l+r>>1;
	if(mid>=x) clr1(u<<1,l,mid,x);
	else clr1(u<<1|1,mid+1,r,x);
}
int gc[N],gd[N];
il void cdq(int l,int rr) {
	if(l==rr) {
		return;
	}
	int mid=l+rr>>1;
	cdq(l,mid);
	if(c[mid+1]<=1) {
		pair<int,int>gg={f[mid],g[mid]};
		if(gg.first+1>f[mid+1]) f[mid+1]=gg.first+1,g[mid+1]=gg.second;
		else if(gg.first+1==f[mid+1]) g[mid+1]=(g[mid+1]+gg.second)%mod;
	}
	if(rr-l+1<=200) {
		int gmx=0,gmn=inf;
		rep(i,mid+1,rr) {
			gmx=max(gmx,c[i]);
			gmn=min(gmn,d[i]);
			int mx=gmx,mn=gmn;
			rep1(j,mid,l) {
				mx=max(mx,c[j]);
				mn=min(mn,d[j]);
				if(mx>mn) break;
				if(i-j+1>=mx&&i-j+1<=mn) {
					if(f[j-1]+1>f[i]) {
						f[i]=f[j-1]+1;
						g[i]=g[j-1];
					}else if(f[j-1]+1==f[i]) g[i]=(g[i]+g[j-1])%mod;
				}
			}
		}
	}else{
		idx=idx1=false;
		rep(i,l,mid) clr1(1,1,n,i);
		rep(i,l,mid) modify(1,1,n,i,f[i-1],g[i-1]);
		int mx=0,mn=inf;
		rep(i,l,mid) v[i].clear();
		int cres=mid+1,dres=mid+1;
		int mxx=false,mnn=inf;
		rep(i,mid+1,rr) {
			mx=max(mx,c[i]);
			mn=min(mn,d[i]);
			if(mx>mn) break;
			while(max({mxx,mx,c[cres-1]})==mx&&cres>l) {
				mxx=max(mxx,c[cres-1]);
				cres--;
			}
			while(min({mnn,mn,d[dres-1]})==mn&&dres>l) {
				mnn=min(mnn,d[dres-1]);
				dres--;
			}
			int p1=max({dres,cres,i-mn+1});
			pair<int,int>res=Ans(1,1,n,p1,i-mx+1); 
			if(f[i]<res.first+1) f[i]=res.first+1,g[i]=res.second;
			else if(f[i]==res.first+1) g[i]+=res.second,g[i]%=mod;
			int p2=min({dres,cres})-1;
			if(p2>=l&&p2<=mid) v[p2].pb({i});
			if(dres==cres) continue;
			if(dres<cres) {
				int ll1=max(i-mn+1,dres),rr=cres-1;
				if(ll1<=rr) s[++idx]={i+1,1,ll1,rr,i};
			}else {
				int ll1=cres,rr=min(dres-1,i-mx+1);
				if(ll1<=rr) s1[++idx1]={i+1,1,ll1,rr,i};
			}
		}
		rep(i,l,mid) clr1(1,1,n,i);
		rep(i,l,mid) gc[i]=Ansc(1,i,mid),gd[i]=Ansd(1,i,mid),s[++idx]={i+gc[i],0,0,0,i},s1[++idx1]={gd[i]+i,0,0,0,i};
		stable_sort(s+1,s+1+idx);
		stable_sort(s1+1,s1+1+idx1);
		rep(i,1,idx) {
			if(s[i].f==0) {
				modify(1,1,n,s[i].id,f[s[i].id-1],g[s[i].id-1]);
			}else {
				pair<int,int>res=Ans(1,1,n,s[i].l,s[i].r);
				res.first++;
				if(f[s[i].id]<res.first) f[s[i].id]=res.first,g[s[i].id]=res.second;
				else if(f[s[i].id]==res.first) g[s[i].id]=(g[s[i].id]+res.second)%mod;
			}
		}
		rep(i,l,mid) clr1(1,1,n,i);
		rep(i,1,idx1) {
			if(s1[i].f==0) {
				modify(1,1,n,s1[i].id,f[s1[i].id-1],g[s1[i].id-1]);
			}else {
				pair<int,int>res=Ans(1,1,n,s1[i].l,s1[i].r);
				res.first++;
				if(f[s1[i].id]<res.first) f[s1[i].id]=res.first,g[s1[i].id]=res.second;
				else if(f[s1[i].id]==res.first) g[s1[i].id]=(g[s1[i].id]+res.second)%mod;
			}
		}
		rep(i,l,mid) {
			if(gc[i]+i<=min(n+1,gd[i]+i)) modify(1,1,n+1,gc[i]+i,min(n+1,gd[i]+i),f[i-1],g[i-1]);
			for(auto to:v[i]) {
				pair<int,int>res=Ans(1,1,n+1,to+1);
				if(f[to]<res.first+1) f[to]=res.first+1,g[to]=res.second;
				else if(f[to]==res.first+1) g[to]+=res.second,g[to]%=mod;
			}
		}
		rep(i,l,mid) clr(1,1,n+1,gc[i]+i,min(n+1,gd[i]+i));
	}
	cdq(mid+1,rr);
}
il void solve() {
	in(n);
	rep(i,1,n) in(c[i]),in(d[i]);
	memset(f,-0x3f,sizeof f);
	f[0]=0;
	g[0]=1;
	if(c[1]<=1) {
		f[1]=1;
		g[1]=1;
	}
	build(1,1,n);
	rep(i,1,n) clr1(1,1,n,i),clr(1,1,n+1,i,i);
	clr(1,1,n+1,n+1,n+1);
	cdq(1,n);
	if(f[n]<0) puts("NIE");
	else print(f[n]),putchar(' '),print(g[n]);
}
fire main() {
	while(T--) {
		solve();
	}
	return false;
}
```
行稳致远。
