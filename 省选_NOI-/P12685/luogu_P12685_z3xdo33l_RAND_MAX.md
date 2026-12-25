分块大法好！

我们更新答案，一开始的逆序对数可以通过树状数组求出，这里不多讲述。

考虑交换 $h_l,h_r$ 对逆序对个数的影响，不难发现对答案的影响是 $[h_l<h_r]-[h_r<h_l]+\sum\limits_{i=l+1}^{r-1}([h_i>h_l]+[h_i<h_r]-[h_i>h_r]-[h_i<h_l])$。式子前两项容易处理，对于求和符号内的式子，我们要快速求出区间内大于或小于某个数的个数，且支持修改。

我们考虑分块。具体地，对于序列与值域各分块。记 $blkcnt_{i,j}$ 表示序列前 $i$ 块里值在值域第 $j$ 块的个数，$cnt_{i,j}$ 表示序列前 $i$ 块里值为 $j$ 的个数，$bid_i$ 表示值 $i$ 所在块的编号，$cntb$ 表示总块数，$st_i,en_i$ 分别表示块 $i$ 的开始、结尾。

注意，由于值域很大，所以要先离散化。

修改是容易的，暴力加减即可。

对于查询，这里以查询大于为例，小于同理。对于散块，我们直接暴力枚举 $h$ 统计即可；对于整块，我们使用前缀和，统计整块内值在块 $i\in (bid_x,cntb]$ 的数量，再统计整块内值为 $i\in(x,en_{bid_x}]$的值。

总时间复杂度为 $O(n\log n+n\sqrt{n})$，可通过本题。


```cpp
#include<bits/stdc++.h>
#define int long long
#define gc getchar
//char buf[1<<20],*p1,*p2;
//#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
#define R read()
using namespace std;
int read()
{
	int x=0,f=1;
	char c=gc();
	while(c>'9'||c<'0'){if(c=='-') f=-1;c=gc();}
	while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+c-48,c=gc();
	return x*f;
}
void write(int x,char xx)
{
	static int st[35],top=0;
	if(x<0){x=-x;putchar('-');}
	do
	{
		st[top++]=x%10,x/=10;
	}while(x);
	while(top) putchar(st[--top]+48);
	putchar(xx);
}
#define N 200010
#define M 510
int n,a[N],b[N],len,S,cnt[M][N],blkcnt[M][M];
int bid[N],stb[M],enb[M],cntb,ans;
int s[N];
#define lb (x&-x)
void ad(int x){x++;while(x<=n+1) s[x]++,x+=lb;}
int qu(int x){int su=0;x++;while(x) su+=s[x],x-=lb;return su;}
int qmn(int l,int r,int x)
{
	if(l>r) return 0;
	int st=bid[l],en=bid[r],su=0,op=bid[x];
	if(st==en)
	{
		for(int i=l;i<=r;i++) su+=(a[i]<x);
		return su;
	}
	else
	{
		for(int i=l;i<=enb[st];i++) su+=(a[i]<x);
		for(int i=stb[en];i<=r;i++) su+=(a[i]<x);
		for(int i=1;i<op;i++) su+=blkcnt[en-1][i]-blkcnt[st][i];
		for(int i=stb[op];i<x;i++) su+=cnt[en-1][i]-cnt[st][i];
		return su;
	}
}
int qmx(int l,int r,int x)
{
	if(l>r) return 0;
	int st=bid[l],en=bid[r],su=0,op=bid[x];
	if(st==en)
	{
		for(int i=l;i<=r;i++) su+=(a[i]>x);
		return su;
	}
	else
	{
		for(int i=l;i<=enb[st];i++) su+=(a[i]>x);
		for(int i=stb[en];i<=r;i++) su+=(a[i]>x);
		for(int i=cntb;i>op;i--) su+=blkcnt[en-1][i]-blkcnt[st][i];
		for(int i=enb[op];i>x;i--) su+=cnt[en-1][i]-cnt[st][i];
		return su;
	}
}
void add(int x,int y)
{
	int st=bid[x],op=bid[y];
	for(int i=st;i<=cntb;i++) cnt[i][y]++,cnt[i][a[x]]--,blkcnt[i][op]++,blkcnt[i][bid[a[x]]]--;
}
signed main()
{
	n=R,S=sqrt(n);
	for(int i=1;i<=n;i++) a[i]=b[i]=R,bid[i]=(i+S-1)/S,(bid[i]!=bid[i-1]?(stb[bid[i]]=i,enb[bid[i-1]]=i-1):0);
	cntb=bid[n],enb[cntb]=n,sort(b+1,b+n+1),len=unique(b+1,b+n+1)-b-1;
	for(int i=1;i<=n;i++) a[i]=lower_bound(b+1,b+len+1,a[i])-b;
	for(int i=1;i<=cntb;i++)
	{
		for(int j=1;j<=n;j++) cnt[i][j]=cnt[i-1][j];
		for(int j=1;j<=cntb;j++) blkcnt[i][j]=blkcnt[i-1][j];
		for(int j=stb[i];j<=enb[i];j++) cnt[i][a[j]]++,blkcnt[i][bid[a[j]]]++;
	}
	for(int i=1;i<=n;i++) ans+=qu(n)-qu(a[i]),ad(a[i]);
	int q=R,l,r,ql,qr;
	write(ans,'\n');
	while(q--)
	{
		l=R,r=R;
		if(l>r) swap(l,r);
		ans+=qmn(l+1,r-1,a[r])+qmx(l+1,r-1,a[l])-qmx(l+1,r-1,a[r])-qmn(l+1,r-1,a[l])+(a[l]==a[r]?0:(a[l]<a[r]?1:-1));
		write(ans,'\n'),add(l,a[r]),add(r,a[l]),swap(a[l],a[r]);
	}
	return 0;
}
```
