我怎么没看到 $|s_i|$ 单调不降？

分类讨论。

第一种：$x\le s_i$。这样两个串是独立的。在 $s_j$ 处统计答案，将 $i<j$ 的 $s_i$ 前缀插入哈希表中，对 $s_j$ 所有后缀求出现次数。

第二种：$s_i<x\le s_j$。即前缀跨过中点而后缀不跨过。取出前缀和后缀在 $s_j$ 中的公共后缀，发现这两段形如 $s_j$ 的 border。然后考虑 $s_j$ 去掉公共后缀的部分，它要有 $s_i$ 作为后缀。对 $s_i$ 建 ACAM，用 $s_j$ 在上面走路，求 fail 树 $u$ 到根的出现次数和。

第三种：$s_j<x\le s_i+s_j$。即前后缀都跨过中点。同样考虑 $s_j$ 去掉第二种情况所说的公共后缀的部分，这一段 $s_j$ 前缀要是 $s_i$ 的后缀，并且 $s_i$ 去掉这段后缀还要是 border。将 $s_i$ 所有合法后缀插入哈希表中，对 $s_j$ 所有合法前缀求出现次数。

可以结合下图理解。

![](https://cdn.luogu.com.cn/upload/image_hosting/embvszy5.webp)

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
const int N=1e6+10,INF=0x3f3f3f3f,MOD=998244353;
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
int n;
string s[N];
const int B1=131,B2=23333;
int p1[N]; ull p2[N];
struct HSH {
	int ln,h1; ull h2;
	il HSH() {ln=h1=h2=0;}
	il HSH(char c) {ln=1,h1=h2=c-30;}
};
il HSH operator+(HSH a,HSH b) {
	HSH c;
	c.ln=a.ln+b.ln;
	c.h1=vadd(vmul(a.h1,p1[b.ln]),b.h1);
	c.h2=a.h2*p2[b.ln]+b.h2;
	return c;
}
il HSH operator-(HSH a,HSH b) {
	HSH c;
	c.ln=a.ln-b.ln;
	c.h1=vsub(a.h1,vmul(b.h1,p1[a.ln-b.ln]));
	c.h2=a.h2-b.h2*p2[a.ln-b.ln];
	return c;
}
il bool operator==(HSH a,HSH b) {return a.ln==b.ln&&a.h1==b.h1&&a.h2==b.h2;}
il bool operator<(HSH a,HSH b) {return a.ln!=b.ln?a.ln<b.ln:a.h1!=b.h1?a.h1<b.h1:a.h2<b.h2;}
vector<HSH> pr[N],sf[N];
vi bk[N];
void init(int n) {
	p1[0]=p2[0]=1;
	for(int i=1;i<=n;i++) p1[i]=vmul(p1[i-1],B1),p2[i]=p2[i-1]*B2;
}
HSH H[N];
int tt,c[N];
int idx,tr[N][26],fl[N],nm[N];
void ins(string s) {
	int u=0;
	for(char c:s) {
		int x=c-'a';
		if(!tr[u][x]) tr[u][x]=++idx;
		u=tr[u][x];
	}
	nm[u]++;
}
void bld() {
	queue<int> q;
	for(int i=0;i<26;i++) if(tr[0][i]) q.push(tr[0][i]);
	while(q.size()) {
		int u=q.front(); q.pop();
		for(int i=0;i<26;i++) {
			if(tr[u][i]) fl[tr[u][i]]=tr[fl[u]][i],q.push(tr[u][i]);
			else tr[u][i]=tr[fl[u]][i];
		}
	}
}
int id,hd[N];
struct EDGE {int to,ne;} e[N];
il void add(int u,int v) {e[++id]={v,hd[u]},hd[u]=id;}
void dfs(int u,int fa) {
	if(~fa) nm[u]+=nm[fa];
	for(int i=hd[u];i;i=e[i].ne) dfs(e[i].to,u);
}
void QwQ() {
	n=rd();
	for(int i=1;i<=n;i++) {
		cin>>s[i];
		int ln=s[i].size();
		pr[i].resize(ln+2),sf[i].resize(ln+2),bk[i].resize(ln+1);
		for(int j=1;j<=ln;j++) pr[i][j]=pr[i][j-1]+HSH(s[i][j-1]);
		for(int j=ln;j;j--) sf[i][j]=HSH(s[i][j-1])+sf[i][j+1];
		for(int j=1;j<=ln;j++) bk[i][j]=pr[i][j]==sf[i][ln-j+1];
	}
	for(int i=1;i<=n;i++) {
		int ln=s[i].size();
		for(int j=1;j<=ln;j++) H[++tt]=pr[i][j];
	}
	sort(H+1,H+1+tt),tt=unique(H+1,H+1+tt)-H-1;
	ll as=0;
	for(int i=1;i<=n;i++) {
		int ln=s[i].size();
		for(int j=1;j<=ln;j++) {
			HSH cr=sf[i][j];
			int ps=lb(H+1,H+1+tt,cr)-H;
			if(H[ps]==cr) as+=c[ps];
		}
		for(int j=1;j<=ln;j++) c[lb(H+1,H+1+tt,pr[i][j])-H]++;
	}
	for(int i=1;i<=n;i++) ins(s[i]);
	bld();
	for(int i=1;i<=idx;i++) add(fl[i],i);
	dfs(0,-1);
	for(int i=1;i<=n;i++) {
		int ln=s[i].size(),u=0;
		for(int j=1;j<=ln;j++) {
			int x=s[i][j-1]-'a';
			u=tr[u][x];
			if(bk[i][ln-j]) as+=nm[u];
		}
	}
	tt=0;
	for(int i=1;i<=n;i++) {
		int ln=s[i].size();
		for(int j=1;j<=ln;j++) if(bk[i][j-1]) H[++tt]=sf[i][j];
	}
	sort(H+1,H+1+tt),tt=unique(H+1,H+1+tt)-H-1;
	for(int i=1;i<=tt;i++) c[i]=0;
	for(int i=1;i<=n;i++) {
		int ln=s[i].size();
		for(int j=1;j<=ln;j++) if(bk[i][ln-j]) {
			HSH cr=pr[i][j];
			int ps=lb(H+1,H+1+tt,cr)-H;
			if(H[ps]==cr) as+=c[ps];
		}
		for(int j=1;j<=ln;j++) if(bk[i][j-1]) c[lb(H+1,H+1+tt,sf[i][j])-H]++;
	}
	wrll(as+1ll*n*(n-1)/2,"\n");
}
signed main() {
//	freopen("in.in","r",stdin),freopen("out.out","w",stdout);
	init(N-10);
	int T=1; while(T--) QwQ();
}
/*
case 1:x<=s1
在s2处统计，将s1前缀插入哈希表，查询s2后缀
case 2:s1<x<=s2
建AC自动机，对s2每个border匹配
case 3:s2<x<=s1+s2
x拆成三段，前段是s1 border，中段是s1后缀和s2前缀，后段是s2 border，枚举中段

2
qq
qq
*/
```
