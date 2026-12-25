先列出朴素 dp 转移，设 $f_{i,j}$ 为到了 $i$ 列要挖 $j$ 个，则有：

$$f_{i,j}=\max(f_{i-1,j-1},f_{i-1,j},f_{i-1,j+1})+a_i\times i$$

我们发现这个 dp 对于任意 $i$，$j$ 这一维都是可以带平台的单峰的，简单归纳证明一下：对于 $f_{1,0},f_{1,1}$，要么是平台，要么是下降，要么是上升，是单峰。对于 $\forall_{i>1}$，峰顶左边的取 $\max$ 都会往峰顶方向取一个，峰顶右边的亦然，而峰顶则会被左右三个位置取到 $\max$。此时仍然是单峰的。那么我们拉出它的差分数组，一定是一段前缀 $\ge 0$，剩下的后缀 $<0$，显然叠加上一个一次函数后，相当于对差分数组整体加，仍然满足单峰性质。

那就做完了，维护一个平衡树动态维护差分，每次就删掉第一个元素，裂出峰顶，在峰顶右边插入两个差分为 $0$ 的元素，最后再把非第一个元素的差分整体加上 $a_i$ 即可。注意要讨论第一个点就是峰顶的情况，此时只需要在峰顶右边插入一个 $0$。分析模拟一下会发现还是比较简单的。

复杂度 $O(n\log n)$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <random>
#include <ctime>
#define int long long
using namespace std;

int n,tot,root;
int a[500005];
int lc[500005];
int rc[500005];
int vl[500005];
int tg[500005];
int sz[500005];
int wei[500005];
mt19937 rnd(time(NULL));

inline void in(int &n){
	n=0;
	char c=getchar();bool ok=c=='-';
	while(c<'0' || c>'9') c=getchar(),ok|=c=='-';
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	n=ok?-n:n;
	return ;
}

inline int newnode(int x){
	tot++;
	sz[tot]=1;
	wei[tot]=rnd();
	vl[tot]=x;
	return tot;
}

inline void pushup(int u){sz[u]=sz[lc[u]]+sz[rc[u]]+1;return ;}

inline void down(int u,int x){tg[u]+=x;vl[u]+=x;return ;}

inline void pushdown(int u){
	if(!tg[u]) return ;
	if(lc[u]) down(lc[u],tg[u]);
	if(rc[u]) down(rc[u],tg[u]);
	tg[u]=0;
	return ;
}

inline int merge(int p,int q){
	if(!p||!q) return p|q;
	if(wei[p]<wei[q]){
		pushdown(p);
		rc[p]=merge(rc[p],q);
		pushup(p);
		return p;
	}
	else{
		pushdown(q);
		lc[q]=merge(p,lc[q]);
		pushup(q);
		return q;
	}
}

inline void split(int u,int &l,int &r){
	if(!u) l=r=0;
	else{
		pushdown(u);
		if(vl[u]>=0) l=u,split(rc[u],rc[u],r);
		else r=u,split(lc[u],l,lc[u]);
		pushup(u);
	}
	return ;
}

inline void split2(int u,int k,int &l,int &r){
	if(!u) l=r=0;
	else{
		pushdown(u);
		if(sz[lc[u]]<k) l=u,split2(rc[u],k-sz[lc[u]]-1,rc[u],r);
		else r=u,split2(lc[u],k,l,lc[u]);
		pushup(u);
	}
	return ;
}

signed main(){
	in(n);
	for(int i=1;i<=n;i++) in(a[i]);
	root=merge(newnode(0),newnode(a[1]));
	for(int i=2;i<=n;i++){
		int x,y,z;
		split(root,x,y);
		if(sz[x]<=1){
			y=merge(newnode(0),y);
			down(y,a[i]);
			root=merge(x,y);
			continue;
		}
		root=merge(x,y);
		split2(root,1,x,y);
		root=y;
		z=vl[x];
		split2(root,1,x,y);
		down(x,z);
		root=merge(x,y);
		split(root,x,y);
		root=merge(merge(x,newnode(0)),merge(newnode(0),y));
		split2(root,1,x,y);
		down(y,a[i]);
		root=merge(x,y);
	}
	int x,y;
	split2(root,2,x,y);
	split2(x,1,x,y);
	printf("%lld\n",max(vl[x],vl[x]+vl[y]));

	return 0;
}
```
