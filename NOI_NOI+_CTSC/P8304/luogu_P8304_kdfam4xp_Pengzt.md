# P8304 [CoE R4 D] 01 串

### Problem

有一个长度为 $N$ 的字符串 $S_{1..N}$，它仅由 `C` 和 `T` 两种字母组成。

现在有 $Q$ 个查询，每个查询包含两个整数 $L$ 和 $R$，表示：设新字符串 $S'=S[L\dots R]$，至少在 $S'$ 中要删除多少个字符，才能保证：对于 $S'$ 的每一个前缀和后缀，其 `C` 的数量都不小于 `T` 的数量。

$1 ≤ N, Q ≤ 5\times 10^5$。

### Sol

贪心是找到前缀 $\min$ 删掉，然后找到后缀 $\min$。操作次数是 $-pre_{\min}-suf'_{\min}$。可以知道第一轮对当前点的贡献得到 $suf'_q = suf_q+\min_{p<q} pre_{p}-pre_{\min}$。然后就变成 $\min_{p<q} pre_p + suf_q$。然后就是求区间和和最大子段和。

### Code

远古代码了属于是。

```cpp
#include <bits/stdc++.h>
using namespace std;
static char buf[50000],*paa=buf,*pd=buf;
static char buf2[50000],*pp=buf2;
#define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,50000,stdin),paa==pd)?EOF:*paa++
inline void pc(char ch){
	if(pp-buf2==50000) fwrite(buf2,1,50000,stdout),pp=buf2;
	*pp++=ch;
}
inline void pcc(){
	fwrite(buf2,1,pp-buf2,stdout);
	pp=buf2;
}
inline int read(void){
	int w=1;
	register int x(0);register char c(getchar());
	while(c<'0'||c>'9')c=getchar();
	while(c>='0'&&c<='9')x=(x<<1)+(x<<3)+(c^48),c=getchar();
	return w*x;
}
inline void write(int x){
	if(x<0) pc('-'),x=-x;
	static int sta[20];int top=0;
	do{sta[top++]=x%10,x/=10;}while(x);
	while(top) pc(sta[--top]+48);
}
void we(int x){
	write(x);
	pc('\n');
}
const int N=5e5+10,inf=1e9;
int n,Q;
string s;
struct segt{int mxl,mxr,mx,s;} tr[N<<2];
const segt unt=(segt){inf,inf,inf,inf};
void pushup(int u){
	tr[u].s=tr[u<<1].s+tr[u<<1|1].s;
	tr[u].mxl=max(tr[u<<1].mxl,tr[u<<1].s+tr[u<<1|1].mxl);
	tr[u].mxr=max(tr[u<<1|1].mxr,tr[u<<1|1].s+tr[u<<1].mxr);
	tr[u].mx=max(max(tr[u<<1].mx,tr[u<<1|1].mx),tr[u<<1].mxr+tr[u<<1|1].mxl);
}
int gv(char c){return c=='0'?-1:1;}
void build(int u,int l,int r){
	if(l==r)return (void)(tr[u].mx=max(gv(s[l]),0),tr[u].mxl=tr[u].mxr=tr[u].s=gv(s[l]));
	int mid=(l+r)>>1;
	build(u<<1,l,mid),build(u<<1|1,mid+1,r);
	pushup(u);
}
segt query(int u,int l,int r,int L,int R){
	if(L<=l&&r<=R)return tr[u];
	int mid=(l+r)>>1;segt tmp1=unt,tmp2=unt;
	if(L<=mid)tmp1=query(u<<1,l,mid,L,R);
	if(mid<R)tmp2=query(u<<1|1,mid+1,r,L,R);
	if(tmp1.s==inf)return tmp2;if(tmp2.s==inf)return tmp1;
	segt res;
	res.s=tmp1.s+tmp2.s;res.mxl=max(tmp1.mxl,tmp1.s+tmp2.mxl);res.mxr=max(tmp2.mxr,tmp2.s+tmp1.mxr);
	res.mx=max(max(tmp1.mx,tmp2.mx),tmp1.mxr+tmp2.mxl);
	return res;
}
void rds(){
	s=" ";
	register char ch(getchar());
	while(ch!='0'&&ch!='1')ch=getchar();
	while(ch=='0'||ch=='1')s+=ch,ch=getchar();
}
int main(){
	n=read();Q=read();
	rds();
	build(1,1,n);
	for(int i=1,l,r;i<=Q;i++){
		l=read(),r=read();
		segt res=query(1,1,n,l,r);int v=res.mx-res.s;
		if(v>=r-l+1)we(-1);
		else we(r-l+1-v);
	}
	pcc();
	return 0;
}
```
