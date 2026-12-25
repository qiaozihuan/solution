考虑不带修怎么做。可以直接数位 DP，$dp_{i,0/1}$ 为从左往右填到第 $i$ 位，最后一位是否固定为 $1$ 的方案数。

这个 DP 很有启发性。可以进一步扩展，用线段树维护这个 DP。不过，这样合并时有一些问题，如果一个数跨越两个结点的那一个连续段为 $13$，不应该计入。例如，当前结点存储 $1\sim 6$ 的 dp 值，现有数 $881388$，此时 $1$ 在左结点而 $3$ 在右结点，无法排除。

所以，这个 DP 需加一维状态，$dp_{0/1,0/1}$ 当前结点区间下，最后一位是否固定为 $1$，最后前位是否固定为 $3$ 的方案数。

定义 $S_0$ 为当前结点 $l,r$ 对应的 $x$ 的子串也就是 $\overline{x_lx_{l+1}\ldots x_r}$，$S_1$ 为左结点对应的子串，$S_2$ 右节点对应的子串。

容易发现所有方案分为三类，第一类为左结点部分 $<S_1$，右结点部分随意；第二类为左结点部分 $=S_1$，右结点部分 $<S_2$（如果 $S_1$ 不含 $13$）；最后一类为 $S_0$（如果 $S_0$ 不含 $13$）。

以下为了方便转移，$dp$ 均不包含第三类方案。

首先，$S_0$ 是否含 $13$ 可以轻松维护。接下来，考虑两个 DP 值的合并。

设将 $a,b$ 合并成 $c$。转移如下：

$$
c_{1,1}=a_{1,1} \times b_{1,1} - a_{1,0} \times b_{0,1}\\
c_{1,0}=a_{1,1} \times b_{1,0} - a_{1,0} \times b_{0,0}\\
c_{0,1}=a_{0,1} \times b_{1,1} - a_{0,0} \times b_{0,1}\\
c_{0,0}=a_{0,1} \times b_{1,0} - a_{0,0} \times b_{0,0}
$$

感性理解一下就是左半边右边自由，右半边左边自由方案数乘积减去左半边右边为 $1$，右半边左边为 $3$ 导致构成 $13$ 的方案数。

因此，先预处理出 $dp_{i,0/1,0/1}$ 为所有 $i$ 位数（可以有前导零）能构成的方案数。设上面的转移为 $a\operatorname{merge}b$，则有 $dp_i=dp_i-1 \operatorname{merge} dp_1$，边界 $dp_{1,0,0},dp_{1,0,1},dp_{1,1,0},dp_{1,1,1}$ 分别为 $10,1,1,0$。

预处理完 $dp$ 后，可以写出线段树 DP 的合并，设左子树的 DP 值为 $a$，右子树的 DP 值为 $b$。

则方案一的贡献为 $a \operatorname{merge} dp_{siz}$，$siz$ 为右结点覆盖范围长度。

方案二贡献为 $R \operatorname{merge} b$，$R_{0,0}=1,R_{0,1}=[x_{mid}=1],R_{1,0}=[x_{l}=3],R_{1,1}=[x_{l}=3 \operatorname{AND} x_{mid}=1]$。$l,mid$ 为线段树对应的 $l,mid$。

总方案数为上面两个对应数字加和。

:::info[AC Code]
部分与上文定义不同之处写在注释。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ri register int
#define pii pair<int,int>
#define mp make_pair
#define pb push_back
#define fi first
#define se second
using namespace std;
namespace IO{
	char ibuf[(1<<20)+1],*iS,*iT;
	#if ONLINE_JUDGE
		#define gh() (iS==iT?iT=(iS=ibuf)+fread(ibuf,1,(1<<20)+1,stdin),(iS==iT?EOF:*iS++):*iS++)
	#else
		#define gh() getchar()
	#endif
	inline int r(){
		int o=1,p=0;
		char q=gh();
		while(q<'0'||q>'9'){if(q=='-')o=-1;q=gh();}
		while(q>='0'&&q<='9'){p=(p<<1)+(p<<3)+(q^48);q=gh();}
		return o*p;
	}
	inline char gc(){char q=gh();while(q<=' ')q=gh();return q;}
	inline string gs(){string s="";char g=gh();while(g<=' ')g=gh();while(g>' '){s+=g;g=gh();}return s;}
	inline void Wi(int E){
		if(E==0)return;if(E<0){E=-E;putchar('-');}
		Wi(E/10);putchar((E%10)^48);
	}
	inline void wln(int J){if(J==0)putchar('0');else Wi(J);putchar('\n');}
	inline void w(int J){if(J==0)putchar('0');else Wi(J);}
	inline void ww(int J){if(J==0)putchar('0');else Wi(J);putchar(' ');}
}
using namespace IO;
const int N=1e5+9,p=1e9+7;
namespace D1n0{
	int n,a[N],q;
	string st;
	struct node{
		int aa,ab,ba,bb;
		//aa:dp_{0,0}
		//ab:dp_{0,1}
		//ba:dp_{1,0}
		//bb:dp_{1,1}
	}dp[N];
	inline int mint(int x){
		if(x>=p)return x-p;
		return x;
	}
	node operator+(node a,node b){
		node ans;
		ans.aa=mint(a.aa+b.aa);
		ans.ab=mint(a.ab+b.ab);
		ans.ba=mint(a.ba+b.ba);
		ans.bb=mint(a.bb+b.bb);
		return ans;
	}
	node operator*(node a,node b){
		node ans;
		ans.aa=(a.aa*b.aa%p-a.ab*b.ba%p+p)%p;
		ans.ab=(a.aa*b.ab%p-a.ab*b.bb%p+p)%p;
		ans.ba=(a.ba*b.aa%p-a.bb*b.ba%p+p)%p;
		ans.bb=(a.ba*b.ab%p-a.bb*b.bb%p+p)%p;
		return ans;
	}
	struct sgtnode{
		int l,r;
		bool chk;
		node ans;
	};
	sgtnode operator+(sgtnode a,sgtnode b){
		sgtnode res;
		res.l=a.l,res.r=b.r;
		res.chk=a.chk&&b.chk&&(st[a.r]!='1'||st[b.l]!='3');
		res.ans=a.ans*dp[b.r-b.l+1];
		if(a.chk){
			node p=(node){1,st[a.r]=='1',st[a.l]=='3',st[a.r]=='1'&&st[a.l]=='3'};
			res.ans=res.ans+p*b.ans;
		}
		return res;
	}
	#define mid (l+r>>1)
	#define ls (id<<1)
	#define rs (id<<1|1)
	struct sgt{
		sgtnode s[N<<2];
		inline void build(int id,int l,int r){
			s[id].l=l,s[id].r=r;
			if(l==r){
				s[id].chk=1;
				s[id].ans=(node){st[l]-'0',st[l]>'1',st[l]>'3',0};
				return;
			}
			build(ls,l,mid);build(rs,mid+1,r);
			s[id]=s[ls]+s[rs];
		}
		inline void upd(int id,int f,int x){
			int l=s[id].l,r=s[id].r;
			if(l==r){
				s[id].ans=(node){x,x>1,x>3,0};
				return;
			}
			if(f<=mid)upd(ls,f,x);else upd(rs,f,x);
			s[id]=s[ls]+s[rs];
		}
		inline sgtnode ask(int id,int lf,int rf){
			int l=s[id].l,r=s[id].r;
			if(lf<=l&&r<=rf)return s[id];
			if(rf<=mid)return ask(ls,lf,rf);
			if(lf>mid)return ask(rs,lf,rf);
			sgtnode al=ask(ls,lf,rf),ar=ask(rs,lf,rf);
			return al+ar;
		}
	}tr;
	inline void _(){
		dp[1]={10,1,1,0};
		for(ri i=2;i<=100000;++i)dp[i]=dp[i-1]*dp[1];
		n=r(),q=r();st=" "+gs();
		tr.build(1,1,n);
		sgtnode res=tr.ask(1,1,n);
		wln(mint(res.ans.aa+res.chk));
		while(q--){
			int opt=r(),a=r(),b=r();
			if(opt==1){
				res=tr.ask(1,a,b);
				wln(mint(res.ans.aa+res.chk));
			}else{
				st[a]=b+'0';
				tr.upd(1,a,b);
			}
		}
	}
}
signed main(){
	D1n0::_();
}
```
:::
