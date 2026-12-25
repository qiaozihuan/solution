下文中“A 直接到达 B”指存在起点站为 A，终点站为 B 的列车，“间接到达” 则反之。

我们首先注意到，一个点能直接到达（不包括本身）的节点是一段后缀。证明是容易的，使用反证法即可，不多叙述。

于是这启发我们记 $f_i$ 表示点 $i$ 能直接到达的最近节点，初始 $f_i=i+1$，每次操作一相当于 $\forall i\in[x,y], f_i\leftarrow\max(f_i,y+1)$。我们注意到这样操作序列单调不降，故在任意时刻，序列单调不降。

我们考虑查询操作。设最终答案的起点站为 $i(i\le l)$，分三类：

若 $f_1>n$，那么说明不存在任何点能到其余点，故无解。

若 $f_i\le y$，此时可直接由 $i$ 到 $y$，代价为 $p_y-p_i$。故我们只需找到最后一个满足 $f_i\le y$ 的点即可。

若 $f_i>y$ ,此时 $i$ 无法直接到达 $y$，只能通过花费 $g_i=p_{f_i}-p_i$ 的代价，该部分答案即为 $g_i$ 最小值。

最终答案即为两种情况中较小的那个。

考虑使用线段树维护。由于需要维护 $g_i$，难以直接对 $[x,y]$ 进行区间取 $\max$。故我们考虑线段树上二分出需要取 $\max$ 的区间进行区间推平，推平后该区间 $g_i$ 最小值即为 $p_x-p_r$，其中 $x,r$ 分别表示区间推平的值与区间右端点。实现时注意边界。

```cpp
#include<bits/stdc++.h>
#define int long long
#define gc getchar
//char buf[1<<20],*p1,*p2;
//#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
#define R read()
using namespace std;
int read() {
	int x=0,f=1;
	char c=gc();
	while(c>'9'||c<'0') {
		if(c=='-') f=-1;
		c=gc();
	}
	while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+c-48,c=gc();
	return x*f;
}
void write(int x,char xx) {
	static int st[35],top=0;
	if(x<0) {
		x=-x;
		putchar('-');
	}
	do {
		st[top++]=x%10,x/=10;
	} while(x);
	while(top) putchar(st[--top]+48);
	putchar(xx);
}
#define N 100010
int n,Q,p[N];
#define mid (tr[u].l+tr[u].r>>1)
struct node {
	int l,r,mx,su,lz;
} tr[N<<2];
void upd(int u) {
	tr[u].mx=max(tr[u<<1].mx,tr[u<<1|1].mx),tr[u].su=min(tr[u<<1].su,tr[u<<1|1].su);
}
void c(int u,int x) {
	tr[u].mx=tr[u].lz=x,tr[u].su=p[x]-p[tr[u].r];
}
void pd(int u) {
	int x=tr[u].lz;
	tr[u].lz=0;
	if(x)c(u<<1,x),c(u<<1|1,x);
}
void build(int u,int l,int r) {
	tr[u]= {l,r};
	if(l==r) return tr[u].su=p[r+1]-p[r],tr[u].mx=r+1,void(0);
	build(u<<1,l,mid),build(u<<1|1,mid+1,r),upd(u);
}
int quel(int u,int x) {
	if(tr[u].l==tr[u].r) return tr[u].l;
	pd(u);
	if(tr[u<<1].mx>=x) return quel(u<<1,x);
	else return quel(u<<1|1,x);
}
int qu(int u,int x) {
	if(tr[u].l==tr[u].r) return tr[u].mx;
	pd(u);
	if(x<=mid) return qu(u<<1,x);
	else return qu(u<<1|1,x);
}
void pia(int u,int l,int r,int x) {
	if(l>r) return;
	if(l<=tr[u].l&&tr[u].r<=r) return c(u,x);
	pd(u);
	if(l<=mid) pia(u<<1,l,r,x);
	if(r>mid) pia(u<<1|1,l,r,x);
	upd(u);
}
void Pia(int l,int r,int x) {
	int rr=quel(1,x)-1;
	pia(1,l,min(r,rr),x);
}
int que(int u,int l,int r) {
	if(l>r) return p[n]+1;
	if(l<=tr[u].l&&tr[u].r<=r) return tr[u].su;
	pd(u);
	if(r<=mid) return que(u<<1,l,r);
	else if(l>mid) return que(u<<1|1,l,r);
	else return min(que(u<<1,l,r),que(u<<1|1,l,r));
}
#undef mid
int op,l,r,x;
void solve() {
	n=R,Q=R;
	for(int i=1; i<=n; i++) p[i]=R;
	p[n+1]=p[n]+1,build(1,1,n);
	while(Q--) {
		op=R,l=R,r=R;
		if(op==1) Pia(l,r,r+1);
		else {
			if(qu(1,1)==n+1) {
				puts("-1");
				continue;
			}
			x=min(quel(1,r+1)-1,l); 
			if(!x) x=quel(1,n+1)-1,write(que(1,1,min(x,l)),'\n');
			else write(min(p[r]-p[x],que(1,x+1,min(l,quel(1,n+1)-1))),'\n');
		}
	}
}
int T;
signed main() {
	T=R;
	while(T--) solve();
	return 0;
}
```
