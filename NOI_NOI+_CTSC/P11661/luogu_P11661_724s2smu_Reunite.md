不好评价的题。

看到区间 $\max$ 做为 $\bmod$ 的除数信息不好维护，考虑确定最值，即最值分治，对于区间 $[l,r]$ 的 $a_i$ 最大的一个位置 $mid$，其值为 $mx$，考虑处理所有跨过 $mid$ 的区间答案。

不妨令 $mid-l<r-mid$，那么只需要遍历 $[l,mid)$ 的元素，每次查询 $(mid,r]$ 内 $b_i \equiv b_j\pmod {mx}$ 的个数即可，记一次查询复杂度为 $X$，则可以做到 $O(Xn\log n)$。

但是查询区间 $\equiv k\pmod x$ 的个数不好做，考虑在值域上根号分治，设阈值为 $B$，则 $x\le B$ 的可以直接对每个 $x$ 依次做，前缀和查表即可，可以以 $O(Bn)$ 的复杂度处理所所有这样的询问；$x>B$ 的时候，满足上式的数个数只有 $\frac{V}{B}$ 个，每次爆跳即可做到 $O(\frac{qV}{B})$，平衡可以做到 $O(\sqrt{nqV})$，即 $O(n\sqrt{V\log n})$，均摊一次查询的计算量约为 $X=700$。

但是显然过不去，考虑加入一个优化，即记被 $mid$ 分开的两边区间长度为 $l1\le l2$，若 $l1X>l1+l2$，那显然不如对一边插桶一边查表。再加入一些剪枝和优化就可以过了。出题人声称这个优化可以让复杂度变成 $O(n\sqrt V)$。

>下面提一个不保证对的想法，写一个 dp：设 $f_i$ 为当前分治区间长度为 $i$ 时的最坏计算量，则有：
>
>$$f_i=\max_{j=1}^{\frac{1}{2}i} \{f_j+f_{i-j}+\min(jX,i)\}$$
>
>算一下可以知道，在 $n=10^5$ 的时候，计算量约为 $6.8\times 10^7$，在 $n=10^6$ 的时候，计算量约为 $7.2\times 10^8$。可以声称在本题的数据范围下其复杂度可以看作 $O(n\sqrt V)$。
>

当然，上文提到的 $X$ 的取值，以及计算量这个东西并不严谨，只是我做题咕且胡出来的东西，如果有更好的复杂度证明和分析欢迎和我交流。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#define mk make_pair
#define ll long long
#define B 700
#define BB 600
using namespace std;

bool _;
int n,c1,c2,V;
ll ans;
int a[500005];
int b[500005];
int h[500005];
int t[500005];
int h1[500005];
int h2[500005];
struct node{int op,x,k,nxt;};
node c[2000005];
node g1[2000005];
node g2[2000005];

inline void add1(int a,int b,int c,int u){
	g1[++c1]={a,b,c,h1[u]};
	h1[u]=c1;
	return ;
}

inline void add2(int a,int b,int c,int u){
	g2[++c2]={a,b,c,h2[u]};
	h2[u]=c2;
	return ;
}

int mx[2000005];
int ps[2000005];

bool __;

inline void build(int u,int l,int r){
	if(l==r){mx[u]=a[l],ps[u]=l;return ;}
	int mid=(l+r)>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	mx[u]=max(mx[u<<1],mx[u<<1|1]);
	ps[u]=mx[u]==mx[u<<1]?ps[u<<1]:ps[u<<1|1];
	return ;
}

inline pair <int,int> ask(int u,int l,int r,int L,int R){
	if(L<=l&&r<=R) return mk(mx[u],ps[u]);
	int mid=(l+r)>>1;
	if(L>mid) return ask(u<<1|1,mid+1,r,L,R);
	if(R<=mid) return ask(u<<1,l,mid,L,R);
	pair <int,int> t1=ask(u<<1,l,mid,L,R),t2=ask(u<<1|1,mid+1,r,L,R);
	return t1.first<t2.first?t2:t1;
}

inline pair <int,int> ask(int l,int r){return ask(1,1,n,l,r);}

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline void solve(int l,int r){
	if(l>=r) return ;
	pair <int,int> tmp=ask(l,r);
	int mid=tmp.second,mx=tmp.first;
	solve(l,mid-1),solve(mid+1,r);
	int l1,l2,r1,r2,M=b[mid]%mx;
	if(mid-l<r-mid) l1=l,r1=mid-1,l2=mid+1,r2=r;
	else l1=mid+1,r1=r,l2=l,r2=mid-1;
	if(r-l+1<=50){
		for(int i=l;i<=r;i++)
			if(i!=mid) ans+=b[i]%mx==M;
	}
	else{
		if(mx<=B){
			add2(-1,l2-1,M,mx);
			add2(1,r2,M,mx);
			add2(-1,l1-1,M,mx);
			add2(1,r1,M,mx);
		}
		else{
			add1(-1,mx,M,l2-1);
			add1(1,mx,M,r2);
			add1(-1,mx,M,l1-1);
			add1(1,mx,M,r1);
		}
	}
	if(l1>r1||l2>r2) return ;
	if((r1-l1+1)*BB>(r2-l2+1)){
		for(int i=l1;i<=r1;i++) h[b[i]%mx]++;
		for(int i=l2;i<=r2;i++) ans+=h[b[i]%mx];
		for(int i=l1;i<=r1;i++) h[b[i]%mx]--;
		return ;
	}
	if(mx<=B){
		for(int i=l1;i<=r1;i++){
			add2(-1,l2-1,b[i]%mx,mx);
			add2(1,r2,b[i]%mx,mx);
		}
	}
	else{
		for(int i=l1;i<=r1;i++){
			add1(-1,mx,b[i]%mx,l2-1);
			add1(1,mx,b[i]%mx,r2);
		}
	}

	return ;
}

int main(){
	// freopen("qwq.in","r",stdin);
	// printf("%d\n",(&_-&__)/1024/1024);
	in(n);
	for(int i=1;i<=n;i++) in(a[i]);
	for(int i=1;i<=n;i++) in(b[i]),V=max(V,b[i]);
	build(1,1,n);
	solve(1,n);
	ans+=n;
	for(int i=1;i<=n;i++){
		h[b[i]]++;
		for(int j=h1[i];j;j=g1[j].nxt){
			int x=g1[j].k;
			ll s=0;
			while(x<=V) s+=h[x],x+=g1[j].x;
			ans+=g1[j].op*s;
		}
	}
	for(int j=1;j<=B;j++){
		int m=0,pos=1,mn=1e9,mx=0;
		for(int x=h2[j];x;x=g2[x].nxt) t[g2[x].x]++,m++,mn=min(mn,g2[x].x),mx=max(mx,g2[x].x);
        if(!m) continue;
		for(int i=mn;i<=mx;i++) t[i]+=t[i-1];
		for(int i=0;i<=V;i++) h[i]=0;
		for(int x=h2[j];x;x=g2[x].nxt) c[t[g2[x].x]--]=g2[x];
		while(pos<=m&&c[pos].x==0) pos++;
		for(int i=mn;i<=mx;i++){
            t[i]=0;
			h[b[i]%j]++;
			while(pos<=m&&c[pos].x==i){
				ans+=c[pos].op*h[c[pos].k];
				pos++;
			}
		}
	}
	printf("%lld\n",ans);

	return 0;
}
```
