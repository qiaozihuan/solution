### [P14140 「SFMOI Round II」Strange Alice Game](https://www.luogu.com.cn/problem/P14140)

**标签：扫描线，线段树，二分**

### Solution

什么奶龙题，没新意还卡常。

首先第一眼肯定是要把这个之前第 $k$ 小的位置处理出来，记作 $l_i$，预处理考虑离线按 $a_i$ 的大小从小往大加入 $i$ 然后线段树上二分。

具体来讲，加第 $x$ 大之前共加入了 $x-1$ 个数，先找出多少数是 $\ge pos_x$ 的，不妨记为 $t$，然后问题就能转化为求 $[1,r]$ 内的数的个数 $\le x-t-k$ 的 $r_{\max}$，这是个线段树上二分板子。

然后就转化成了求：

- $L\le i\le R$

- $l_i<L$

这玩意儿怎么做都行，我看第二篇题解是变成 4-side 矩形求 $\sum$ 数点的，实际上完全没必要，直接差分询问对 $i$ 扫描线，或者把差分留给 BIT 做并对 $l_i$ 扫描线，代码采取了后者。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 2000005
#define lb(x) (x&(-x))
namespace IO{
	template<typename T> inline void write(T x){
		if(x<0) putchar('-'),x=-x;
		if(x==0){
			putchar('0'); return ;
		}
		if(x>9) write(x/10);
		putchar(x%10+'0');
		return ;
	}
	template<typename T> inline void read(T &x){
		x=0; int w=1; char ch=getchar();
		while(!isdigit(ch)){
			if(ch=='-') w=-1; ch=getchar();
		}
		while(isdigit(ch))
			x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
		x*=w; return ;
	}
}
using namespace IO;
using namespace std;
struct tree{
	int v;
}t[N<<1];
struct node{
	int r,id;
};
const int INF=1e18;
int n,k,q,l[N],a[N],p[N],tmp,ans[N];
struct BIT{
	int t[N];
	void add(int x,int y){
		for(int i=x;i<=n;i+=lb(i)) t[i]+=y;
	}
	int query(int x){
		int res=0;
		for(int i=x;i;i-=lb(i)) res+=t[i];
		return res;
	}
}b;
vector<int>vl[N];
vector<node>vt[N];
void add(int p,int l,int r,int x){
	t[p].v++;
	if(l==r) return;
	int mid=l+r>>1;
	if(x<=mid) add(p<<1,l,mid,x);
	else add(p<<1|1,mid+1,r,x);
}
int query(int p,int l,int r,int x){
	if(x<=l) return t[p].v;
	int mid=l+r>>1;
	if(x<=mid) return t[p<<1|1].v+query(p<<1,l,mid,x);
	return query(p<<1|1,mid+1,r,x);
}
int kth(int p,int l,int r,int x){
	if(x<=0) return 0;
	if(l==r) return l;
	int mid=l+r>>1;
	if(t[p<<1].v>=x) return kth(p<<1,l,mid,x);
	return kth(p<<1|1,mid+1,r,x-t[p<<1].v);
}
signed main(){
	read(n),read(k),read(q);
	for(int i=1;i<=n;i++) read(a[i]),p[a[i]]=i;
	for(int i=1,y;i<=n;i++){
		y=p[i],tmp=query(1,1,n,y+1);
		l[y]=kth(1,1,n,i-tmp-k),add(1,1,n,y);
		vl[l[y]+1].push_back(y);
	}
	for(int i=1,L,R;i<=q;i++){
		read(L),read(R);
		vt[L].push_back(node{R,i});
	}
	for(int i=1;i<=n;i++){
		for(int v:vl[i]) b.add(v,1);
		for(node v:vt[i]) ans[v.id]=b.query(v.r)-b.query(i-1);
	}
	for(int i=1;i<=q;i++) write(ans[i]),putchar('\n');
	return 0;
}
```
