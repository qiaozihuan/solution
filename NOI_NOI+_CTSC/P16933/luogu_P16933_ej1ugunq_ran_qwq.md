确定了 $p$ 数组一定是选 LCP。

套路地建出 [height 数组](https://oi-wiki.org/string/sa/#height-%E6%95%B0%E7%BB%84) 的笛卡尔树，枚举所有 $p_i$ 的 LCA $u$。

把当前区间的所有数找出来，变成一个滑动窗口问题，求相邻 $k$ 个数的极差最小值。

因为 LCA 要是 $u$，所以要么两个儿子都要有数包含，要么根要包含。set 维护当前区间的数，启发式合并。统计答案时枚举小的那一边的每个数 $x$，找 $x$ 前后 $k$ 个数，一个 $x$ 会有 $O(k)$ 个区间，总区间个数是 $O(nk\log n)$ 的。

注意 $h$ 数组是相邻两个数的 LCP，所以还需要临时把区间前一个数加进来。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define il inline
#define ui unsigned int
#define ll long long
#define ull unsigned ll
#define lll __int128
#define db double
#define ldb long double
#define pii pair<int,int>
#define vi vector<int>
#define vpii vector<pii>
#define fir first
#define sec second
#define gc getchar
#define pc putchar
#define pb push_back
#define lb lower_bound
#define ub upper_bound
#define pct __builtin_popcount
#define mst(a,x) memset(a,x,sizeof a)
#define mcp(a,b) memcpy(a,b,sizeof b)
using namespace std;
const int N=2e5+10,INF=0x3f3f3f3f,MOD=998244353;
const ll INFll=0x3f3f3f3f3f3f3f3f;
il int rd() {int x=0,f=1; char ch=gc(); while(ch<'0'||ch>'9') {if(ch=='-') f=-1; ch=gc();} while(ch>='0'&&ch<='9') x=x*10+ch-'0',ch=gc(); return x*f;}
il ll rdll() {ll x=0; int f=1; char ch=gc(); while(ch<'0'||ch>'9') {if(ch=='-') f=-1; ch=gc();} while(ch>='0'&&ch<='9') x=x*10+ch-'0',ch=gc(); return x*f;}
il void wr(int x) {if(x==INT_MIN) return printf("-2147483648"),void(); if(x<0) return pc('-'),wr(-x); if(x<10) return pc(x+'0'),void(); wr(x/10),pc(x%10+'0');}
il void wrll(ll x) {if(x==LLONG_MIN) return printf("-9223372036854775808"),void(); if(x<0) return pc('-'),wrll(-x); if(x<10) return pc(x+'0'),void(); wrll(x/10),pc(x%10+'0');}
il void wr(int x,const char *s) {wr(x),printf("%s",s);}
il void wrll(ll x,const char *s) {wrll(x),printf("%s",s);}
il int vmod(int x) {return x>=MOD?x-MOD:x;}
il int vadd(int x,int y) {return vmod(x+y);}
il int vsub(int x,int y) {return vmod(x-y+MOD);}
il int vmul(int x,int y) {return 1ll*x*y%MOD;}
il int qpow(int x,int y) {int r=1; for(;y;y>>=1,x=vmul(x,x)) if(y&1) r=vmul(r,x); return r;}
il void cadd(int &x,int y) {x=vmod(x+y);}
il void csub(int &x,int y) {x=vmod(x-y+MOD);}
il void cmul(int &x,int y) {x=vmul(x,y);}
il void cmax(int &x,int y) {x<y&&(x=y);}
il void cmaxll(ll &x,ll y) {x<y&&(x=y);}
il void cmin(int &x,int y) {x>y&&(x=y);}
il void cminll(ll &x,ll y) {x>y&&(x=y);}
string s;
int n,m,l,k,as,c[N],sa[N],rk[N],tmp[N],ls[N],h[N];
int tp,sl[N],sr[N],st[N],p[N];
int L[N],R[N],sz[N];
set<int> S[N];
void dfs(int u) {
	sz[u]=1;
	if(L[u]) dfs(L[u]),sz[u]+=sz[L[u]];
	if(R[u]) dfs(R[u]),sz[u]+=sz[R[u]];
	vi vc;
	if(sz[L[u]]>sz[R[u]]) {
		swap(S[u],S[L[u]]),S[u].insert(sa[u]),vc.pb(sa[u]);
		for(int x:S[R[u]]) S[u].insert(x),vc.pb(x);
	} else {
		swap(S[u],S[R[u]]),S[u].insert(sa[u]),vc.pb(sa[u]);
		for(int x:S[L[u]]) S[u].insert(x),vc.pb(x);
	}
	if(sl[u]) S[u].insert(sa[sl[u]]),vc.pb(sa[sl[u]]);
	for(int x:vc) {
		auto it=S[u].find(x);
		vi a,b;
		while(1) {
			a.pb(*it);
			if(it==S[u].begin()||a.size()>=k) break;
			it--;
		}
		while(a.size()<k) a.pb(-1);
		it=S[u].find(x);
		while(it!=S[u].end()&&b.size()<k) b.pb(*it),it++;
		while(b.size()<k) b.pb(-1);
		reverse(b.begin(),b.end());
		for(int i=0;i<k;i++) if(a[i]>=0&&b[i]>=0) cmax(as,h[u]*(k-1)-(b[i]-a[i]));
	}
	if(sl[u]) S[u].erase(sa[sl[u]]);
}
void QwQ() {
	n=rd(),k=rd(),cin>>s,s=" "+s,m=127;
	for(int i=1;i<=n;i++) c[rk[i]=s[i]]++;
	for(int i=1;i<=m;i++) c[i]+=c[i-1];
	for(int i=n;i;i--) sa[c[rk[i]]--]=i;
	for(int k=1,t;l!=n;k<<=1,m=l) {
		t=l=0;
		for(int i=n-k+1;i<=n;i++) tmp[++t]=i;
		for(int i=1;i<=n;i++) if(sa[i]>k) tmp[++t]=sa[i]-k;
		for(int i=1;i<=m;i++) c[i]=0;
		for(int i=1;i<=n;i++) c[rk[i]]++;
		for(int i=1;i<=m;i++) c[i]+=c[i-1];
		for(int i=n;i;i--) sa[c[rk[tmp[i]]]--]=tmp[i];
		for(int i=1;i<=n;i++) ls[i]=rk[i];
		for(int i=1;i<=n;i++) rk[sa[i]]=ls[sa[i]]==ls[sa[i-1]]&&ls[sa[i]+k]==ls[sa[i-1]+k]?l:++l;
	}
	for(int i=1;i<=n;i++) rk[sa[i]]=i;
	for(int i=1,j=0;i<=n;i++) {
		if(!rk[i]) continue;
		if(j) j--;
		while(s[i+j]==s[sa[rk[i]-1]+j]) j++;
		h[rk[i]]=j;
	}
	for(int i=1;i<=n;i++) sr[i]=n+1;
	for(int i=1;i<=n;i++) {
		while(tp&&h[st[tp]]>h[i]) sr[st[tp--]]=i;
		if(!tp) L[i]=st[tp+1];
		else L[i]=R[st[tp]],R[st[tp]]=i;
		sl[i]=st[tp],st[++tp]=i;
	}
//	for(int i=1;i<=n;i++) wr(i," "),wr(h[i]," "),wr(sa[i]," "),wr(sl[i]," "),wr(sr[i]," "),wr(L[i]," "),wr(R[i],"\n");
	dfs(1);
	wr(as,"\n");
}
signed main() {
//	freopen("in.in","r",stdin);
//	freopen("out.out","w",stdout);
	int T=1; while(T--) QwQ();
}
/*
7 1
abababa

8 3
aabaacaa
*/
```
