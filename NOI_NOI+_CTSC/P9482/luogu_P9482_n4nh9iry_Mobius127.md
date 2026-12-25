[题传](https://www.luogu.com.cn/problem/P9482)

串串好玩！

条件为：

$$s[i, i+l-1]<R(s[i+l, i+2l-1])$$

这个条件十分回文，考虑缩放：

$$s[i, i+2l-1]<R(s[i, i+2l-1])$$

发现依然满足条件，因为当匹配了 $l$ 个字符后整个串已经回文了。

考虑进一步缩放为 $s[i, n]<R(s[1, i+2l-1])$，此时满足条件的 $l$ 变多了，需要搞掉 $s[i, n]<R(s[1, i+2l-1])\wedge s[i, i+2l-1]\ge R(s[i, i+2l-1])$ 的部分。

对于第一块，发现本质上是询问 $i$ 开始的后缀与从与 $i$ 不同奇偶性的反串**后缀**的排名，我们不妨将所有“后缀”一起排序，不妨设排名为 $rank$，那么将后缀串 $R(s[1, r])$ 视为点 $(r, rank)$，那么一次询问即相当于求 $r\in (i, i+2r-1], rank\in (rk_{[i, n]}, 2n+2]$ 的点的个数，二维数点即可（注意分奇偶性）。

如何对所有“后缀”进行排序？直接将反串接到正串后面，原来正串的后缀会加上整个反串，当原正串后缀长度小于反串的一个后缀时时，比较会出错，于是我们在正反串之间塞一个字典序很小的字符，当正串后缀恰好等于反串后缀时，我们又需要让反串后缀 $rank$ 在前面，于是我们在反串后加一个字典序更更更小的字符，即对 $s[1, n]+0+R(s[1, n])+-1$ 的后缀排序。

对于需要容斥掉的部分，进一步推得 $s[i, i+2l-1]$ 回文，我们考虑一个极长的偶回文串 $[x-p_{x}+1, x+p_{x}]$，对于所有 $x-p_{x}+1\le i\le x< i+r$ 的询问，容易发现若当 $l=x-i$ 时，由于 $s[i, x+p_{x}]=R(s[x-p_{x}+1, i+2l-1])$，条件 $s[i, n]<R(s[1, i+2l-1])$ 等价于 $s[x+p_{x}+1, n]<R(s[1, x-p_{x}])$。注意到我们本质上是在枚举回文中心 $x=i+l$，即每个满足条件的 $x$ 对 $(i, r)$ 询问的贡献是不重不漏的，而 $x$ 的条件 $s[x+p_{x}+1, n]<R(s[1, x-p_{x}])$ 与 $(i, r)$ 无关，我们可以先选出合法的 $x$ 后对 $x-p_{x}+1\le i\le x< i+r$ 的 $x$ 计数，可以扫描线处理。 $p_{x}$ 直接 Manacher 即可。

注意找合法回文串的时候如果串右端点为 $n$ 且左端点不为 $1$ 也满足条件。

总复杂度 $O((n+q)\log n)$。

### Code：

```cpp
#include <stdio.h>
#include <algorithm>
#include <string.h>
#include <cctype>
#include <vector>
#include <queue>
#include <bitset>
#define lowbit(x) (x&(-x))
#define vi vector<int>
#define pb push_back
#define mp make_pair
#define st first
#define nd second
using namespace std;
typedef long long ll;
typedef pair <int, int> Pii;
const int INF=0x3f3f3f3f;
const int cp=998244353;
inline int mod(int x){if(x>=cp) x-=cp;if(x<0) x+=cp;return x;}
inline void plust(int &x, int y){x=mod(x+y);return ;}
inline void minut(int &x, int y){x=mod(x-y);return ;}
inline int read(){
	char ch=getchar();int x=0, f=1;
	while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
	while(isdigit(ch)){x=(x<<3)+(x<<1)+ch-'0';ch=getchar();}
	return x*f;
}
inline void write(int x){
    if(x<0) putchar('-'), x=-x;
    if(x>9) write(x/10);
    putchar(x%10+'0');
}
inline int ksm(int a, int b=cp-2){
	int ret=1;
	for(; b; b>>=1, a=1ll*a*a%cp)
		if(b&1) ret=1ll*ret*a%cp;
	return ret;
}
const int N=1e5+5;
const int M=N<<2;
namespace SAM{
	char t[N<<1];int pos[M], ndc, lst;bool suf[M];
	struct node{int len, fa, ch[28];}sam[M];
	int clr(int x){sam[x]=sam[0], suf[x]=pos[x]=0;return x;}
	void init(){clr(ndc=lst=1);}
	int insert(char c, int i){
		int cur=clr(++ndc), p=lst, cc=c-95;
		sam[cur].len=sam[p].len+1;pos[cur]=i;suf[cur]=1;
		for(; p&&!sam[p].ch[cc]; p=sam[p].fa) sam[p].ch[cc]=cur;
		int q=sam[p].ch[cc];if(!q) sam[cur].fa=1;
		else if(sam[q].len==sam[p].len+1) sam[cur].fa=q;
		else{
			int nxt=clr(++ndc);sam[nxt]=sam[q];sam[nxt].len=sam[p].len+1;pos[nxt]=pos[q];
			for(; p&&sam[p].ch[cc]==q; p=sam[p].fa) sam[p].ch[cc]=nxt;
			sam[cur].fa=sam[q].fa=nxt;
		}
		return lst=cur;
	}
	int rk[N<<1], sa[N<<1], sufT[M][28];
	int m, dfn;
	void dfs(int x){
		if(suf[x]) sa[rk[pos[x]]=++dfn]=pos[x];
		for(int i=0; i<28; ++i) if(sufT[x][i]) dfs(sufT[x][i]);
		for(int i=0; i<28; ++i) sufT[x][i]=0;
	}
	void ins(char *s, int mm){
		m=mm;init();
		for(int i=1; i<=m; ++i) t[i]=s[i];
		t[m+1]=96;for(int i=1; i<=m; ++i) t[m+1+i]=s[m-i+1];
		t[m+m+2]=95;for(int i=m+m+2; i>=1; --i) insert(t[i], i);
		for(int i=2; i<=ndc; ++i) sufT[sam[i].fa][t[pos[i]+sam[sam[i].fa].len]-95]=i;
		dfn=0;dfs(1);
	}
}
int n, q, ans[N];char str[N];
struct query{int i, r;}Q[N];
char nw[N<<1];
int p[N<<1];
struct bittree{
	int bit[N<<1], m;
	void init(int mm){m=mm;for(int i=1; i<=m; ++i) bit[i]=0;}
	void add(int x){for(; x&&x<=m; x+=lowbit(x)) ++bit[x];}
	int qry(int x, int t=0){for(; x; x-=lowbit(x)) t+=bit[x];return t;}
	int ask(int l, int r){if(r<l) return 0;return qry(r)-qry(l-1);}
}ft[2], se;
vi f[N], s[N], d[N];
int ans2[N];
void solve(){
	n=read(), q=read();
	scanf("%s", str+1);
	SAM :: ins(str, n);
	for(int i=1; i<=q; ++i){
		Q[i].i=read(), Q[i].r=read();
		ans[i]=0, f[Q[i].i].pb(i), s[Q[i].i].pb(i);
	}
	ft[0].init(n+n+2), ft[1].init(n+n+2), se.init(n);
	for(int i=n+n+2, t; i>=1; --i){
		t=SAM :: sa[i];
		if(t>n+1) ft[(n+n+2-t)&1].add(n+n+2-t);
		else for(auto id:f[t]) ans[id]+=ft[(t+1)&1].ask(t+1, t+Q[id].r*2-1);
	}
	nw[0]='~', nw[1]='#';
	for(int i=1; i<=n; i++)
		nw[i<<1]=str[i], nw[i<<1|1]='#';
	for(int i=1, mid=0, R=0; i<=n*2+1; i++){
		if(i<R) p[i]=min(p[mid*2-i], R-i);
		while(nw[i-p[i]-1]==nw[i+p[i]+1]) p[i]++;
		if(i+p[i]>R) R=i+p[i], mid=i;
		if(nw[i]=='#'&&i>1){
			int px=p[i]>>1, x=i>>1;
			if(px&&(x+px+1<=n&&x-px>=1&&SAM :: rk[x+px+1]<SAM :: rk[n+n+2-x+px])||(x-px>=1&&x+px+1>n)) 
				d[x-px+1].pb(x);
		}
	}
	for(int i=1; i<=n*2+1; ++i) nw[i]=p[i]=0;
	for(int i=1; i<=n; ++i){
		for(auto v:d[i]) se.add(v);
		for(auto v:s[i]) ans[v]-=se.ask(Q[v].i, Q[v].i+Q[v].r-1);
		vi ().swap(f[i]), vi ().swap(s[i]), vi ().swap(d[i]);
	}	
	for(int i=1; i<=q; ++i) printf("%d\n", ans[i]);
}
signed main(){
	int c=read(), T=read();while(T--) solve();
	return 0;
}
```
