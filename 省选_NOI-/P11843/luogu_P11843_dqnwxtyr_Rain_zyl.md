### 题目大意
有一个长度为 $n$ 的 $\text{01}$ 串 $S$ 与 $m$ 次修改，每次修改形如翻转 $S_{[l,r]}$。

在修改结束后，给出 $q$ 次查询 $l,r,k$，询问 $S_{[l,r]}$ 中长度为 $k$ 的字典序最大的子序列的二进制值，对 $10^9+7$ 取模。设 $m,q$ 同阶，要求 $O(m(\log m+\log n))$。
### 题目分析
首先离散化。

考虑一种贪心，从左往右枚举 $i$，如果 $S_i=1$ 则直接选入。否则 $S_i=0$，如果后面的数加上现在的长度不足 $k$ 则不选 $S_i$，反之选择 $S_i$。

容易发现一个前缀的 $0$ 不用选，所以我们可以直接二分找到第一个被选的 $0$，设其为 $S_x$，则 $[l,x-1]$ 中的 $1$ 都被选，$S_{[x,r]}$ 被选。前者快速幂，后者预处理后缀和即可，复杂度线性对数。

```cpp
#include<bits/stdc++.h>
#define ll long long
//#define int ll
#define L x<<1
#define R x<<1|1
#define mid ((l+r)>>1)
#define lc L,l,mid
#define rc R,mid+1,r
#define Root 1,1,ln
#define OK Ll<=l&&r<=Rr
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define pb push_back
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
#define yy puts("Yes"),exit(0)
#define nn puts("No"),exit(0)
#define YY return puts("Yes"),void()
#define	NN return puts("No"),void()
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(ll x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
using namespace std;
const int N=1.2e6+5,M=1e6+5,inf=(1LL<<31)-1,mod=1e9+7;
const ll llf=1e18;
inline void add(int &a,int b){((a+=b)>=mod) and (a-=mod);}
inline int Add(int a,int b){return add(a,b),a;}
inline int mul(int a,int b){return 1LL*a*b%mod;}
inline void Mul(int &a,int b){a=mul(a,b);}
inline void red(int &a,int b){add(a,mod-b);}
inline int Red(int a,int b){return red(a,b),a;}
inline int qp(int a,ll b){if(!b)return 1;int c=qp(a,b>>1LL);Mul(c,c);if(b&1)Mul(c,a);return c;}
inline int INV(int x){return qp(x,mod-2);}
int n,m,q,lsh[N],b[N],ln;
struct node{
	int l,r;
}a[N];
struct nod{
	int l,r,k;
}qs[N];
inline void sol(int &x){
	x=lower_bound(b+1,b+ln+1,x)-b;
}
int d[N],tp,sf[N],pr[N][2],Iv[N];
bool pw[N];
inline int get(int l,int r,int ty){
	if(l>r)return 0;
	if(ty<=1)return pr[r][ty]-pr[l-1][ty];
	return mul(Red(sf[l],sf[r+1]),Iv[r+1]);
}
inline int val(int c){
	return Red(qp(2,c),1);
}
inline void Main(){
	n=read(),m=read(),q=read();
	int c=0;
	lsh[++c]=1,lsh[++c]=n;
	repm(i){
		a[i].l=read(),a[i].r=read(),lsh[++c]=a[i].r,lsh[++c]=a[i].l;
		if(a[i].l!=1)lsh[++c]=a[i].l-1;
	}
	rep(i,1,q){
		qs[i].l=lsh[++c]=read(),qs[i].r=lsh[++c]=read(),qs[i].k=read();
		if(qs[i].l!=1)lsh[++c]=qs[i].l-1;
	}
	sort(lsh+1,lsh+c+1);
	rep(i,1,c)if(lsh[i]^lsh[i+1])b[++ln]=lsh[i];
	repm(i)sol(a[i].l),sol(a[i].r),pw[a[i].l]^=1,pw[a[i].r+1]^=1;
	rep(i,1,ln){
		d[i]=b[i]-b[i-1],pw[i]^=pw[i-1];
		pr[i][0]=pr[i-1][0]+d[i];
		pr[i][1]=pr[i-1][1]+d[i]*pw[i];
	}
	Iv[ln+1]=1;
	int tot=0;
	per(i,ln,1){
		if(!pw[i])sf[i]=sf[i+1];
		else sf[i]=Add(mul(val(d[i]),qp(2,tot)),sf[i+1]);
		tot+=d[i],Iv[i]=INV(qp(2,tot));
	}
	rep(o,1,q){
		sol(qs[o].l),sol(qs[o].r),tp=0;
		int Ll=qs[o].l,Rr=qs[o].r,k=qs[o].k;
		if(get(Ll,Rr,1)>=k){
			cout <<val(k)<<'\n';
			continue;
		}
		int l=Ll,r=Rr,ans=Rr,Ans=0;
		while(l<=r){
			int C1=get(Ll,mid,1),Len=get(mid+1,Rr,0);
			if(C1+Len<k)ans=mid,r=mid-1;
			else l=mid+1;
		}
		int C1=get(Ll,ans-1,1),Len=get(ans+1,Rr,0),res=k-C1-Len;
		if(pw[Ans])Ans=Red(qp(2,d[res]),1);
		Ans=Add(mul(Ans,qp(2,Len)),get(ans+1,Rr,2));
		add(Ans,mul(val(C1),qp(2,Len+res)));
		cout <<Ans<<"\n";
	}
}
signed main(){
	int T=1;
	while(T--)Main();
	return 0;
}
```
