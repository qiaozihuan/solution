一个不一样的做法。

先考虑对一棵树怎么求答案。发现从下往上贪心能选就选是不劣的，这样子树内对子树外的影响是最小的。

将选的点视为黑点，没选的视为白点。对每棵树跑一遍贪心。

因为贪心是从下往上的，所以如果合并两个连通块能增加配对，那么一定配对的是合并的那两个点。如果不是合并了两个白点，可以看作没有进行合并操作，这样是不影响答案的。因此可以看作把树分成若干个集合，每个集合的所有数合并到一起形成一个连通块。我们要最小化集合的数量。

设一棵树去掉根有 $c_i$ 个白点，则可以在下面连接 $c_i$ 棵根没被染黑的树，然后这些树的下面还能接其他的树。发现如果不考虑根与根的合并，一个连通块合法当且仅当 $\sum(c_i-1)\ge -1$。按 $c$ 从大到小排序，从前面往后合，会把 $c$ 为正连带一些 $0$ 合到一起，然后剩下一些 $0$。

现在考虑根与根的合并，就不断找两个根为白色且根没被合过的树合一下即可。

有一个要注意的点就是 $1$ 号点不能当儿子，要写巨量特判判掉。

:::info[代码：]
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
const int N=1e5+10,INF=0x3f3f3f3f,MOD=998244353;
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
int n,id,as,hd[N],fa[N],ct[N],bk[N];
struct EDGE {int to,ne;} e[N*2];
il void add(int u,int v) {e[++id]={v,hd[u]},hd[u]=id;}
vi sq;
void dfs(int u,int rt) {
	sq.pb(u);
	int fg=0;
	if(u!=rt) ct[rt]++;
	for(int i=hd[u],v;i;i=e[i].ne) dfs(v=e[i].to,rt),fg|=!bk[v];
	if(fg) {
		bk[u]=1;
		if(u!=rt) ct[rt]--;
		for(int i=hd[u],v;i;i=e[i].ne) if(!bk[v=e[i].to]) {bk[v]=1,ct[rt]--; break;}
	}
}
void dfs2(int u) {
	int fg=0;
	for(int i=hd[u],v;i;i=e[i].ne) dfs2(v=e[i].to),fg|=!bk[v];
	if(fg) {
		bk[u]=1,as++;
		for(int i=hd[u],v;i;i=e[i].ne) if(!bk[v=e[i].to]) {bk[v]=1; break;}
	}
}
vi A,B;
int bl[N],nm[N];
vi vc[N],ep[N];
void mg(int x,int y) {
	bl[x]=fa[x]=y,ct[y]+=ct[x]+1;
	for(int i:ep[x]) ep[y].pb(i);
}
void QwQ() {
	n=rd();
	for(int i=2;i<=n;i++) {
		fa[i]=rd();
		if(fa[i]) add(fa[i],i);
	}
	for(int i=1;i<=n;i++) if(!fa[i]) {
		ct[i]=-1,sq.clear(),dfs(i,i);
		if(bk[i]) A.pb(i);
		else B.pb(i);
		bl[i]=i;
		for(int u:sq) if(!bk[u]&&u!=i) ep[i].pb(u);
	}
	sort(A.begin(),A.end(),[&](int x,int y) {
		if(x==1||y==1) return x<y;
		return ct[x]>ct[y];
	});
	sort(B.begin(),B.end(),[&](int x,int y) {
		if(x==1||y==1) return x<y;
		return ct[x]>ct[y];
	});
//	for(int i:A) wr(i," "),wr(ct[i]," "); puts("");
//	for(int i:B) wr(i," "),wr(ct[i]," "); puts("");
	int fg=1;
	for(int i:A) fg&=ct[i]<0;
	if(!A.size()||fg) {
		vi vc;
		if(!bk[1]) {
			if(ct[1]<0) {
				int sm=0;
				for(int i=1;i<B.size();i++) if(sm+ct[B[i]]>=-1) sm+=ct[B[i]],bl[B[i]]=B[1];
				for(int i=0;i<B.size();i++) if(!bk[B[i]]&&bl[B[i]]==B[i]) vc.pb(B[i]);
				if(vc.size()>=2&&vc[1]==1) swap(vc[0],vc[1]);
				for(int i=1;i<vc.size();i+=2) mg(vc[i],vc[i-1]);
			} else {
				int sm=ct[1];
				for(int i=1;i<B.size();i++) if(sm+ct[B[i]]>=-1) sm+=ct[B[i]],bl[B[i]]=1;
				for(int i=0;i<B.size();i++) if(!bk[B[i]]&&bl[B[i]]==B[i]) vc.pb(B[i]);
				if(vc.size()>=2&&vc[1]==1) swap(vc[0],vc[1]);
				for(int i=1;i<vc.size();i+=2) mg(vc[i],vc[i-1]);
			}
		} else if(B.size()) {
			int sm=ct[B[0]];
			for(int i=1;i<B.size();i++) if(sm+ct[B[i]]>=-1) sm+=ct[B[i]],bl[B[i]]=B[0];
			for(int i=0;i<B.size();i++) if(!bk[B[i]]&&bl[B[i]]==B[i]) vc.pb(B[i]);
			if(vc.size()>=2&&vc[1]==1) swap(vc[0],vc[1]);
			for(int i=1;i<vc.size();i+=2) mg(vc[i],vc[i-1]);
		}
	} else {
//		for(int i:A) wr(i," "); puts("");
//		for(int i:B) wr(i," "); puts("");
		vi vc;
		for(int i=!bk[1],j=ct[A[0]]<0,sm=ct[A[j]];i<B.size();i++) {
			if(sm+ct[B[i]]>=-1) sm+=ct[B[i]],bl[B[i]]=A[j];
			else {
				j++;
				if(j==A.size()||ct[A[j]]<0) {
					if(bk[1]) {
						int sm=ct[B[i]];
						for(int k=i+1;k<B.size();k++) if(sm+ct[B[k]]>=-1) sm+=ct[B[k]],bl[B[k]]=B[i];
					} else {
						int sm=ct[1];
						for(int k=i+1;k<B.size();k++) if(sm+ct[B[k]]>=-1) sm+=ct[B[k]],bl[B[k]]=B[i];
					}
					break;
				}
				sm=ct[A[j]]+ct[B[i]],bl[B[i]]=A[j];
			}
		}
		for(int i=0;i<B.size();i++) if(!bk[B[i]]&&bl[B[i]]==B[i]) vc.pb(B[i]);
		if(vc.size()>=2&&vc[1]==1) swap(vc[0],vc[1]);
		for(int i=1;i<vc.size();i+=2) mg(vc[i],vc[i-1]);
	}
//	for(int i=1;i<=n;i++) wr(fa[i]," ");
	for(int i=1;i<=n;i++) bl[i]=bl[bl[i]];
	for(int i=1;i<=n;i++) if(!fa[i]) {
		vc[bl[i]].pb(i);
//		wr(i," "),wr(bl[i],"\n");
	}
//	for(int i=1;i<=n;i++) wr(fa[i]," "); puts("");
	int lst=0;
	for(int i=1;i<=n;i++) if(!fa[i]&&vc[i].size()) {
		sort(vc[i].begin(),vc[i].end(),[&](int x,int y)->bool {
			if(y==i) return 0;
			if(x==i) return 1;
			return ct[x]>ct[y];
		});
		for(int j=0;j<vc[i].size();j++) nm[j]=ct[vc[i][j]]+1;
		for(int j=1,k=0;j<vc[i].size();j++) if(!fa[vc[i][j]]) {
			if(!nm[k]) k++;
			nm[k]--,fa[vc[i][j]]=ep[vc[i][k]][nm[k]];
		}
		if(lst) fa[vc[i][0]]=lst;
		lst=vc[i][0];
	}
	id=0;
	for(int i=1;i<=n;i++) hd[i]=bk[i]=0;
	for(int i=2;i<=n;i++) add(fa[i],i);
	dfs2(1),wr(as,"\n");
	for(int i=2;i<=n;i++) wr(fa[i]," ");
}
signed main() {
//	freopen("tree.in","r",stdin),freopen("tree.out","w",stdout);
	int T=1; while(T--) QwQ();
}
```
:::
