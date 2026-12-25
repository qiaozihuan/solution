## [THUPC 2026 决赛] 盲盒抽奖题解
已修改完成，求审核通过。

如果你想到了二分图最大匹配和霍尔定理，看看提示。

:::info
注意题目中说的是**依次**匹配，不是**任意**匹配。

我也干了。
:::

我们考虑如何求出每个数的上一个与它的异或值小于 $\text{m}$ 的数的位置，我们发现一个很好的性质：必然能找到一个 $\text{k}$，满足 $2^\text{k} \le \text{m} < 2^{\text{k}+1}$，考虑所有数除以 $2^{\text{k}+1}$，记这个新值为 $\text{b}$，如果两个数的 $\text{b}$ 不同，则异或值必然大于 $\text{m}$，如果相同，比较二进制第 $\text{k}$ 位，如果相同，说明异或值肯定小于 $\text{m}$，直接配对即可，如果不同，不难发现这一类数至多配对的只剩一个，直接计算即可。

记 $V$ 为值域。

在实现时，开 $\mathcal O(V)$ 个桶记录每个 $\text{b}$ 的二进制第 $\text{k}$ 位为 $\text{0}$ 或 $\text{1}$ 的前一个数即可，注意每次配对完后要清空桶，时间复杂度 $\mathcal O(\text{m})$，空间复杂度 $\mathcal O(V)$。

:::success[code]
```
#include<bits/stdc++.h>
using namespace std;

#define PII pair<int,int>
#define fi first
#define se second
#define mk make_pair
#define pb push_back
#define ivoid inline void

#include <cctype>
#include <cstdio>
#include <cstdint>
uint8_t buf[1<<20], *p1, *p2;
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
inline bool blank(const char x) {return !(x^32)||!(x^10)||!(x^13)||!(x^9);}
template<typename Tp> inline void read(Tp &x) {x=0; register bool z=true; register char a=gc(); for(;!isdigit(a);a=gc()) if(a=='-') z=false; for(;isdigit(a);a=gc()) x=(x<<1)+(x<<3)+(a^48); x=(z?x:~x+1);}
inline void read(double &x) {x=0.0; register bool z=true; register double y=0.1; register char a=gc(); for(;!isdigit(a);a=gc()) if(a=='-') z=false; for(;isdigit(a);a=gc()) x=x*10+(a^48); if(a!='.') return x=z?x:-x,void(); for(a=gc();isdigit(a);a=gc(),y/=10) x+=y*(a^48); x=(z?x:-x);}
inline void read(char &x) {for(x=gc();blank(x)&&(x^-1);x=gc());}
inline void read(char *x) {register char a=gc(); for(;blank(a)&&(a^-1);a=gc()); for(;!blank(a)&&(a^-1);a=gc()) *x++=a; *x=0;}
inline void read(string &x) {x=""; register char a=gc(); for(;blank(a)&&(a^-1);a=gc()); for(;!blank(a)&&(a^-1);a=gc()) x+=a;}
template<typename T,typename ...Tp> inline void read(T &x,Tp &...y) {read(x),read(y...);}
template<typename Tp> inline void write(Tp x) {if(!x) return pc(48),void(); if(x<0) pc('-'),x=~x+1; register int len=0; register char tmp[64]; for(;x;x/=10) tmp[++len]=x%10+48; while(len) pc(tmp[len--]);}
inline void write(const double x) {register int a=6; register double b=x,c=b; if(b<0) pc('-'),b=-b,c=-c; register double y=5*powl(10,-a-1); b+=y,c+=y; register int len=0; register char tmp[64]; if(b<1) pc(48); else for(;b>=1;b/=10) tmp[++len]=floor(b)-floor(b/10)*10+48; while(len) pc(tmp[len--]); pc('.'); for(c*=10;a;a--,c*=10) pc(floor(c)-floor(c/10)*10+48);}
inline void write(const pair<int,double>x) {register int a=x.first; if(a<7) {register double b=x.second,c=b; if(b<0) pc('-'),b=-b,c=-c; register double y=5*powl(10,-a-1); b+=y,c+=y; register int len=0; register char tmp[64]; if(b<1) pc(48); else for(;b>=1;b/=10) tmp[++len]=floor(b)-floor(b/10)*10+48; while(len) pc(tmp[len--]); a&&(pc('.')); for(c*=10;a;a--,c*=10) pc(floor(c)-floor(c/10)*10+48);} else cout<<fixed<<setprecision(a)<<x.second;}
inline void write(const char x) {pc(x);}
inline void write(const bool x) {pc(x?49:48);}
inline void write(char *x) {fputs(x,stdout);}
inline void write(const char *x) {fputs(x,stdout);}
inline void write(const string &x) {fputs(x.c_str(),stdout);}
template<typename T,typename ...Tp> inline void write(T x,Tp ...y) {write(x),write(y...);}

const int maxn=5e6+10;
const int maxm=1e8+10;
int n,m,lst[maxm][2],a[maxn],f[maxn],temp;
vector<PII> vec;

signed main(){
	read(n),read(m);
	for(int i=1;i<=n;i++) read(a[i]);
	temp=0;
	for(int i=1;i<=30;i++){
		if((1<<i)<=m) temp=i;
		else break;
	}
//	cout<<temp<<"\n";
	for(int i=1;i<=n;i++){
		int x=a[i]/(1<<(temp+1));
		int y=(a[i]>>temp)&1;
		if(lst[x][y]){
			putchar('Y');
			for(auto u:vec) lst[u.fi][u.se]=0;
			vec.clear();
		}
		else if(lst[x][y^1]&&(a[lst[x][y^1]]^a[i])<m){
			putchar('Y');
			for(auto u:vec) lst[u.fi][u.se]=0;
			vec.clear();
		}
		else{
			putchar('N');
			lst[x][y]=i;
			vec.pb(mk(x,y));
		}
	}
	return 0;
}
```
:::
