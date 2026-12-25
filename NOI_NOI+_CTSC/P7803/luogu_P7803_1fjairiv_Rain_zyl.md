## 题目大意

看题面吧，我也不知道怎么总结。

## 题目分析

对于每个位置，只有 $3^3=27$ 种本质不同的搭配，所以只需要把这 $27$ 种搭配放在一起暴力跑出来就可以得到种类的上界：$9$。

所以直接爆搜，线段树维护哈希即可，复杂度 $O(n\log n)$。

卡自然溢出哈哈幽默。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define L x<<1
#define R x<<1|1
#define mid (l+r>>1)
#define lc L,l,mid
#define rc R,mid+1,r
#define OK Ll<=l&&r<=Rr
#define Root 1,1,n
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define pb push_back
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(int x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
using namespace std;
const int N=2e5+5,M=1e5+5,inf=(1LL<<31)-1,mod=998244853;
const ll llf=1e18;
inline void add(int &a,int b){((a+=b)>=mod) and (a-=mod);}
inline int Add(int a,int b){return add(a,b),a;}
inline int mul(int a,int b){return 1LL*a*b%mod;}
inline void Mul(int &a,int b){a=mul(a,b);}
inline void red(int &a,int b){add(a,mod-b);}
inline int Red(int a,int b){return red(a,b),a;}
inline int qp(int a,int b){if(!b)return 1;int c=qp(a,b>>1);Mul(c,c);if(b&1)Mul(c,a);return c;}
inline int INV(int x){return qp(x,mod-2);}
const int base=13331;
int n,m,tp;
string s[4],t,ss[100];
map<int,bool>P;
char C[4];
map<char,int>A;
inline string mult(string a,string b){
	repn(i)if(a[i]!=b[i]){
		rep(j,1,3)if(a[i]!=C[j]&&b[i]!=C[j]){
			a[i]=C[j];
			break;
		}
	}
	return a;
}
inline void dfs(string S){
	ui H=0;
	repn(i)H=(1LL*H*base+S[i])%mod;
	if(P[H])return;
	P[H]=1,ss[++tp]=S;
	int nw=tp-1;
	rep(i,1,nw)dfs(mult(S,ss[i]));
}
ui p[N],H[N][4];
struct seg{
	int lazc;
	ui H;
}xd[N<<2];
inline void build(int x,int l,int r){
	if(l==r)return xd[x].H=t[l],void();
	build(lc),build(rc),xd[x].H=(1LL*xd[L].H*p[r-mid]+xd[R].H)%mod;
}
inline void cover(int x,int l,int r,int k){
	xd[x].lazc=k,xd[x].H=H[r-l+1][k];
}
inline void pushdown(int x,int l,int r){
	if(xd[x].lazc)cover(lc,xd[x].lazc),cover(rc,xd[x].lazc),xd[x].lazc=0;
}
inline void modify(int x,int l,int r,int Ll,int Rr,int k){
	if(OK)return cover(x,l,r,k),void();
	pushdown(x,l,r);
	if(Ll<=mid)modify(lc,Ll,Rr,k);
	if(Rr>mid)modify(rc,Ll,Rr,k);
	xd[x].H=(1LL*xd[L].H*p[r-mid]+xd[R].H)%mod;
}
inline void Main(){
	n=read(),tp=0;
	rep(i,1,3)cin>>s[i],s[i]='#'+s[i];
	m=read(),cin>>t,t='#'+t;
	C[1]='J',C[2]='O',C[3]='I';A['J']=1,A['O']=2,A['I']=3;
	rep(i,1,3)dfs(s[i]);
	p[0]=1;
	repn(i)rep(j,1,3)H[i][j]=(1LL*H[i-1][j]*base+C[j])%mod,p[i]=1LL*p[i-1]*base%mod;
	build(Root);
	puts(P.find(xd[1].H)!=P.end()?"Yes":"No");
	while(m--){
		int l=read(),r=read(),k;char c;cin>>c,k=A[c];
		modify(Root,l,r,k);
		puts(P.find(xd[1].H)!=P.end()?"Yes":"No");
	}
}
signed main(){
	int T=1;
	while(T--)Main();
	return 0;
}	
```
