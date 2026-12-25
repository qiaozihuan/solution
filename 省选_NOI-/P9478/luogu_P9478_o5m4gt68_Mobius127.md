[题传](https://www.luogu.com.cn/problem/P9478)

应该刷新了 D1T1 的难度下限。

首先双指针将同类的有交集的线段合并，然后先考虑斜线段独立覆盖的部分，由于 $cnt_{slash}\le 5$，因此我们可以直接枚举其它线段，找到交点后用 map 直接去重即可得到斜线独立覆盖的点数。

考虑横线与竖线，一个简单的办法是容斥，将横线与竖线的交点计算出来。

考虑对 $y$ 进行扫描线，设当前扫到了 $p$，对于一条上端点为 $y$ 的竖线，在 $x$ 处 +1，对于在 $y=p$ 的横线，查询 $[x1, x2]$ 的和就可以统计交点了。单点加，区间查询，离散化后树状数组即可做到时间 $O(n\log n)$。

### Code：

```cpp
#include <stdio.h>
#include <algorithm>
#include <string.h>
#include <cctype>
#include <vector>
#include <queue>
#include <map>
#include <bitset>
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
int n, m, q;
struct line{int l, r, x, y;void print(){printf("[%d %d] [%d %d]\n", l, r, x, y);}};
vector <line> tmp[3], row, col, sla;
bool rowcmp(line a, line b){return a.r==b.r?(a.l==b.l?a.x>b.x:a.l<b.l):a.y<b.y;}
bool colcmp(line a, line b){return a.l==b.l?(a.r==b.r?a.y>b.y:a.r<b.r):a.x<b.x;}
bool slacmp(line a, line b){return (a.r-a.l)==(b.r-b.l)?(a.l==b.l?a.y>b.y:a.r<b.r):(a.r-a.l)<(b.r-b.l);}
inline bool inr(int x, int l, int r){return l<=x&&x<=r;}
map <Pii, bool> Mp;
int top, posr[N<<1], posl[N], plt;
vi cad[N<<1], cdl[N<<1], rw[N<<1];
#define lbd(a, len, x) (lower_bound(a+1, a+(len)+1, (x))-a)
#define ubd(a, len, x) (upper_bound(a+1, a+(len)+1, (x))-a)
#define lowbit(x) (x&(-x))
int bit[N];
void add(int x, int v){for(; x<=plt; x+=lowbit(x)) bit[x]+=v;}
int qry(int x, int t=0){for(; x; x-=lowbit(x)) t+=bit[x];return t;}
int query(int l, int r){return qry(r)-qry(l-1);}
void calc(){
	ll ans=0;
	for(auto L:sla){
		int res=(L.x-L.l+L.y-L.r+2)>>1;
		for(auto R:row) if(inr(R.y, L.r, L.y)&&inr(L.l+R.y-L.r, R.l, R.x)) Mp[{L.l+R.y-L.r, R.y}]=1;
		for(auto C:col) if(inr(C.x, L.l, L.x)&&inr(L.r+C.x-L.l, C.r, C.y)) Mp[{C.x, L.r+C.x-L.l}]=1;
		ans+=res-Mp.size();Mp.clear();
	}
	// printf("%lld\n", ans);
	for(auto R:row) posr[++top]=R.r, ans+=R.x-R.l+1;
	for(auto C:col) posr[++top]=C.r, posr[++top]=C.y, ans+=C.y-C.r+1, posl[++plt]=C.l;
	sort(posr+1, posr+top+1);top=unique(posr+1, posr+top+1)-posr-1;
	sort(posl+1, posl+plt+1);plt=unique(posl+1, posl+plt+1)-posl-1;
	for(int i=0, p; i<row.size(); ++i) 
		p=lbd(posr, top, row[i].r), rw[p].pb(i);
	for(int i=0, p; i<col.size(); ++i) 
		p=lbd(posr, top, col[i].r), cad[p].pb(i), 
		p=lbd(posr, top, col[i].y), cdl[p].pb(i); 
	// for(int i=1; i<=plt; ++i) printf("%d ", posl[i]);puts("");
	for(int i=1; i<=top; ++i){
		int p, q;for(auto v:cad[i]) p=lbd(posl, plt, col[v].x), add(p, 1);
		for(auto v:rw[i]){
			p=lbd(posl, plt, row[v].l), q=ubd(posl, plt, row[v].x)-1;
			if(p<=q) ans-=query(p, q);// printf("del %d[%d %d]\n", query(p, q), p, q);
		}
		for(auto v:cdl[i]) p=lbd(posl, plt, col[v].x), add(p, -1);
	}
	printf("%lld\n", ans);
}
signed main(){
	int c=read();
	n=read(), m=read(), q=read();
	for(int i=1, t; i<=q; ++i)
		t=read()-1, tmp[t].pb((line){read(), read(), read(), read()});
	sort(tmp[0].begin(), tmp[0].end(), rowcmp);
	for(int i=0, j, r, y; i<tmp[0].size(); i=j+1){
		j=i, r=tmp[0][i].x, y=tmp[0][i].y;
		while(j+1<tmp[0].size()&&tmp[0][j+1].y==y&&r>=tmp[0][j+1].l) r=max(r, tmp[0][++j].x);
		tmp[0][i].x=r;row.pb(tmp[0][i]);
		// printf("a row");tmp[0][i].print();
	}
	sort(tmp[1].begin(), tmp[1].end(), colcmp);
	for(int i=0, j, r, x; i<tmp[1].size(); i=j+1){
		j=i, r=tmp[1][i].y, x=tmp[1][i].x;
		while(j+1<tmp[1].size()&&tmp[1][j+1].x==x&&r>=tmp[1][j+1].r) r=max(r, tmp[1][++j].y);
		tmp[1][i].y=r;col.pb(tmp[1][i]);
		// printf("a col");tmp[1][i].print();
	}
	sort(tmp[2].begin(), tmp[2].end(), slacmp);
	for(int i=0, j, rx, ry, p; i<tmp[2].size(); i=j+1){
		j=i, rx=tmp[2][i].x, ry=tmp[2][i].y, p=tmp[2][i].r-tmp[2][i].l;
		while(j+1<tmp[2].size()&&tmp[2][j+1].r-tmp[2][j+1].l==p&&rx>=tmp[2][j+1].l&&ry>=tmp[2][j+1].r)
			++j, rx=max(rx, tmp[2][j].x), ry=max(ry, tmp[2][j].y);
		tmp[2][i].x=rx, tmp[2][i].y=ry;sla.pb(tmp[2][i]);
		// printf("a sla");tmp[2][i].print();
	}
	calc();
	return 0;
}
```
