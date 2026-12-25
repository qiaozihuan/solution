区间选偶数个数异或：相当于你 $a'_{i}\gets a_{i}\bigoplus a_{i+1}$，然后条件等价于 $[l,r-1]$ 中选任意数异或。

同理：选奇数个数我们直接强制钦定选 $a_l$，然后再在 $a'$ 的 $[l,r-1]$​ 中选任意数异或即可。

---

有另一个很巧妙的思想：由于都是要求**值不超过某个数**，你可以给所有数的最高位更高的地方都填上 $1$，这样必须选偶数个数才能达到不超过的条件。

奇数和上面同理，钦定 $a_l$ 必选。

---

然后异或最大值是好求的，$\le x$ 方案数那个**考虑单侧递归**，本来是 $2^{\text{线性基大小}}$ 的枚举，但是注意到每层只有一个有效值（二进制前缀与 $x$ 相等），否则恒 $<x$ 或 $>x$​，直接计算答案即可。于是单侧递归，单次复杂度仍然为线性基大小。

---

这两种做法是等价的。本质上是在干什么呢？是给原来二进制数加上一个 $01$ 占位符，表示选不选，然后最后偶数奇数就看占位符。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define fi first
#define se second
#define fr(x) freopen(#x".in","r",stdin);freopen(#x".out","w",stdout);
using namespace std;
namespace IO
{
	const int _Pu=2e7+5,_d=32;
	char buf[_Pu],obuf[_Pu],*p1=buf+_Pu,*p2=buf+_Pu,*p3=obuf,*p4=obuf+_Pu-_d;
	inline void fin()
	{
		memmove(buf,p1,p2-p1);
		int rlen=fread(buf+(p2-p1),1,p1-buf,stdin);
		if(p1-rlen>buf) buf[p2-p1+rlen]=EOF;p1=buf;
	}
	inline void fout(){fwrite(obuf,p3-obuf,1,stdout),p3=obuf;}
	inline int rd()
	{
		if(p1+_d>p2) fin();int isne=0,x=0;
		for(;!isdigit(*p1);++p1) isne=(*p1=='-');x=(*p1++-'0');
	    for(;isdigit(*p1);++p1) x=x*10+(*p1-'0');
		if(isne) x=-x;return x;
	}
	inline void wr(int x,char end='\n')
	{
		if(!x) return *p3++='0',*p3++=end,void();
		if(x<0) *p3++='-',x=-x;
		char sta[20],*top=sta;
		do{*top++=(x%10)+'0';x/=10;}while(x);
		do{*p3++=*--top;}while(top!=sta);(*p3++)=end;
	}
}using IO::rd;using IO::wr;
const int N=5e5+5,mod=1e9+7,U=2147483647;
int T,n,m,a[N],p2[N],s,lim,B[N][31],p[N][31];
vector<pair<int,int>>b;
inline int md(int x){return x>=mod?x-mod:x;}
inline void ins(int w,int x)
{
	for(int i=29;~i;i--) B[w][i]=B[w-1][i],p[w][i]=p[w-1][i];
	for(int i=29,nw=w;~i&&x;i--) if(x>>i&1)
	{
		if(B[w][i])
		{
			if(nw>p[w][i]) swap(p[w][i],nw),swap(B[w][i],x);
			x^=B[w][i];	
		}
		else{p[w][i]=nw,B[w][i]=x;break;}
	}
	
}
inline void get(int l,int r){
	for(int i=29;~i;i--) if(p[r][i]>=l) b.push_back({B[r][i],i});
}
void dfs(int w,int x)
{
	if(w==n) return s+=(x<=lim),void();
	int t=U^((1<<(b[w].se+1))-1),y=x&t,z=lim&t;
	if(y>z) return;
	if(y<z) s=md(s+p2[n-w]);
	else dfs(w+1,x),dfs(w+1,x^b[w].fi);
}
int main()
{
	T=rd();
	for(int i=*p2=1;i<=5e5;i++) p2[i]=md(p2[i-1]<<1);
	while(T--)
	{
		n=rd(),m=rd();
		for(int i=1;i<=n;i++) a[i]=rd();
		for(int i=1;i<n;i++) ins(i,a[i]^=a[i+1]);
		for(int o,l,r,x;m--;)
		{
			o=rd(),l=rd(),r=rd(),x=rd();
			if(l==r){wr(o?x:1);continue;}
			b.clear();get(l,r-1);
			if(o){for(auto i:b) x=max(x^i.fi,x);wr(x);}
			else
			{
				n=b.size();s=0;lim=x;
				dfs(0,0);wr(1ll*s*p2[r-l-n]%mod);
			}
		}
	}
	return IO::fout(),0;
}
```
