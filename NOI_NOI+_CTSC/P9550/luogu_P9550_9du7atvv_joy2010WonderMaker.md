### 前言

这个人离交上代码差了二十秒。

### 题目分析

这道题的点数边数很多，肯定不能真的跑最短路。

注意到一个点的前驱一定是一个左上角为 $(l1_i,l2_j)$，右下角为 $(r1_i,r2_j)$ 的矩阵，所以可以使用二维线段树来维护。

具体来说，我们定义 $dis_{i,j}$ 表示到第 $i$ 行第 $j$ 列的最短路。因为每次转移都要加上前驱的 $w$，所以往线段树里面要插入 $dis_{i,j}+w$，这样方便查找。

### 代码

```cpp
#include<bits/stdc++.h>
#define long long int
using namespace std;
int n,s[1005][1005],l1[1005],r1[1005],l2[1005],r2[1005],w[1005],dis[1005][1005];
struct SegmentTree{//内层线段树
	int tree[4005];
	inline void pushup(int p){
		tree[p]=min(tree[p<<1],tree[p<<1|1]);
	}
	inline void build(int p,int l,int r){
		tree[p]=0x3f3f3f3f;
		if(l==r)
			return;
		int mid=l+r>>1;
		build(p<<1,l,mid),build(p<<1|1,mid+1,r);
	}
	inline void update(int p,int l,int r,int y,int k){
		if(l==r){
			tree[p]=min(tree[p],k);
			return;
		}
		int mid=l+r>>1;
		if(y<=mid)
			update(p<<1,l,mid,y,k);
		else
			update(p<<1|1,mid+1,r,y,k);
		pushup(p);
	}
	inline int query(int p,int l,int r,int L,int R){
		if(l>=L&&r<=R)
			return tree[p];
		int mid=l+r>>1;
		if(R<=mid)
			return query(p<<1,l,mid,L,R);
		else if(L>mid)
			return query(p<<1|1,mid+1,r,L,R);
		else
			return min(query(p<<1,l,mid,L,mid),query(p<<1|1,mid+1,r,mid+1,R));
	}
};
struct node_w{
	int l,r;
	SegmentTree tr;
};
struct tree_w{//外层线段树
	node_w tree[4005];
	void build(int p,int l,int r){
		tree[p].l=l,tree[p].r=r;
		tree[p].tr.build(1,1,n);
		if(l==r)
			return;
		int mid=l+r>>1;
		build(p<<1,l,mid),build(p<<1|1,mid+1,r);
	}
	inline void update(int p,int l,int r,int x,int y,int k){
		tree[p].tr.update(1,1,n,y,k);
		if(l==r)
			return;
		int mid=l+r>>1;
		if(x<=mid)
			update(p<<1,l,mid,x,y,k);
		else
			update(p<<1|1,mid+1,r,x,y,k);
	}
	inline int query(int p,int l,int r,int lx,int rx,int ly,int ry){
		if(lx>rx||ly>ry||ry==0||rx==0)
			return 0x3f3f3f3f;
		if(lx==0)
			lx=1;
		if(ly==0)
			ly=1;
		if(l>=lx&&r<=rx)
			return tree[p].tr.query(1,1,n,ly,ry);
		int mid=l+r>>1;
		if(rx<=mid)
			return query(p<<1,l,mid,lx,rx,ly,ry);
		else if(lx>mid)
			return query(p<<1|1,mid+1,r,lx,rx,ly,ry);
		else
			return min(query(p<<1,l,mid,lx,mid,ly,ry),query(p<<1|1,mid+1,r,mid+1,rx,ly,ry));
	}
}t;
signed main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
		scanf("%d",l1+i);
	for(int i=1;i<=n;i++)
		scanf("%d",r1+i);
	for(int i=1;i<=n;i++)
		scanf("%d",l2+i);
	for(int i=1;i<=n;i++)
		scanf("%d",r2+i);
	for(int i=1;i<=n;i++)
		scanf("%d",w+i);
	if(n==1){
		puts("1");
		return 0;
	}
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			s[i][j]=w[i]+w[j]-i-j;
	t.build(1,1,n);
	memset(dis,0x3f,sizeof dis);
	dis[1][1]=0;
	t.update(1,1,n,1,1,s[1][1]);
	printf("0 ");
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(i==1&&j==1)
				continue;
			dis[i][j]=t.query(1,1,n,l1[i],r1[i],l2[j],r2[j]);
			t.update(1,1,n,i,j,dis[i][j]+2*s[i][j]);//维护dis
			dis[i][j]+=s[i][j];
			if(dis[i][j]<=1e9)
				printf("%d ",dis[i][j]);
			else
				printf("inf ");
		}
		puts("");
	}
	return 0;
}
```
