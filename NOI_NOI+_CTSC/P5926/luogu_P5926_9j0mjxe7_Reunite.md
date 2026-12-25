写在前面：我的做法理论时间复杂度并不优秀，但不失为分享的一种方法，快速好想，可以在三十分钟内一遍写完，可作为考场上高效的得分方法。
翻了一下，代码算是比较短的了。

## 一

看到没有修改，直接考虑莫队，两个游标的移动十分平凡，这里重点说说如何快速更新答案。

- 首先，直接将序列离散化，离散化后元素相对大小顺序不变。

- 开一棵线段树，记 $u$ 号节点所代表的区间为离散化后的值域区间 $[l,r]$，需要维护 $3$ 个信息：$mn[u],mx[u],as[u]$，分别表示，值域 $[l,r]$ 范围内目前出现过的最小的数，最大的数，和只考虑值域在 $[l,r]$ 范围内的答案。那么我们只要维护好这 $3$ 个信息，询问的答案就是 $as[1]$ 了。那么如何维护呢。

- 显然有：
$$mn[u]=\min(mn[u<<1],mn[u<<1|1])$$

$$mx[u]=\max(mx[u<<1],mx[u<<1|1]) $$

$$as[u]=\min(as[u<<1],as[u<<1|1],b[mn[u<<1|1]]-b[mx[u<<1]]) $$

上面的 $b$ 数组为原序列 $a$ 离散化后对应的值。

现在考虑单点修改，可以开一个桶记录当前区间内的元素出现次数，然后单点修改 $mn,mx,as$ 即可。一个卡常小技巧就是对于这种不需要懒惰标记，只有单点修改的线段树，可以直接非递归处理，此题询问也不需要递归，使得线段树实现的速度有较大提升。

块长不宜太大，实测取 $[200,300]$ 跑的效率还可以，加上数据保证随机，可以通过本题，但还是建议学习更优的复杂度做法。时间复杂度为 $O(n\sqrt{n}\log_2n)$。

## 二

代码很好写，一遍过的。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
using namespace std;

int n,m,bl=250,cnt;
int a[100005];
int b[100005];
int h[100005];
int id[100005];
int mn[400005];
int mx[400005];
int as[400005];
int ans[100005];
struct node{int l,r,bl,id;}q[100005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline bool cmp(node p,node q){return p.bl==q.bl?(p.bl&1)?p.r<q.r:p.r>q.r:p.bl<q.bl;}

void build(int u,int l,int r){
	as[u]=1e9;
	mx[u]=-1,mn[u]=n+1;
	if(l==r){id[l]=u;return ;}
	int mid=(l+r)>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	return ;
}

inline void updata(int u,int x){
	h[u]+=x;
	int uu=u;
	u=id[u];
	if(h[uu]) mx[u]=mn[u]=uu;
	else mx[u]=-1,mn[u]=n+1;
	u>>=1;
	while(u){
		as[u]=min(as[u<<1],as[u<<1|1]);
		if(mx[u<<1]!=-1&&mn[u<<1|1]!=n+1) as[u]=min(as[u],b[mn[u<<1|1]]-b[mx[u<<1]]);
		mx[u]=-1,mn[u]=n+1;
		mx[u]=max({mx[u],mx[u<<1],mx[u<<1|1]});
		mn[u]=min({mn[u],mn[u<<1],mn[u<<1|1]});
		u>>=1;
	}
	return ;
}

int main(){
	in(n),in(m);
	for(int i=1;i<=n;i++) in(a[i]),b[i]=a[i];
	sort(b+1,b+1+n);
	cnt=unique(b+1,b+1+n)-b-1;
	for(int i=1;i<=n;i++) a[i]=lower_bound(b+1,b+1+cnt,a[i])-b;
	for(int i=1;i<=m;i++){
		in(q[i].l),in(q[i].r);
		q[i].bl=q[i].l/bl;
		q[i].id=i;
	}
	build(1,1,cnt);
	sort(q+1,q+1+m,cmp);
	int l=1,r=0;
	for(int i=1;i<=m;i++){
		int L=q[i].l,R=q[i].r;
		while(r<R) updata(a[++r],1);
		while(l>L) updata(a[--l],1);
		while(r>R) updata(a[r--],-1);
		while(l<L) updata(a[l++],-1);
		ans[q[i].id]=as[1];
	}
	for(int i=1;i<=m;i++) printf("%d\n",ans[i]);

	return 0;
}

```
