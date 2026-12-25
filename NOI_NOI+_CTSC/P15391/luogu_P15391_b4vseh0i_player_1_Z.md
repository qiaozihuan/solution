### 思路
首先看集合 $S$ 的操作发现只有合并与查询，容易想到用线段树合并。

先考虑我们怎么用线段树表示一个集合。因为一共只有 $n$ 个元素，所以容易想到写动态开点线段树。然后集合中有哪些点，线段树就有对应的叶子节点，初始就是一条从根到对应叶子的链。

讲完如何建线段树后考虑操作：

1. 有并查集维护每个元素的所在集合。

2. 直接线段树合并，最后把 $y$ 所在的线段树的根节点删掉。

3. 首先 $A_a$ 是好维护的，就在线段树上维护子树内**存在**的叶子节点的 $A$ 最大值。然后考虑 $B_b$，也就是在线段树上统计子树内**不存在**的叶子节点的 $B$ 最大值。最后维护答案，线段树上一个节点的答案就是左儿子的答案，右儿子的答案，左儿子的 $A$ 最大值加右儿子的 $B_b$ 的最大值，这 $3$ 个数的最大值。

不懂可以看代码（自认为讲的比较清楚了）。

### code
```cpp
#include<bits/stdc++.h>
#define N 500005
using namespace std;
int cid,n,typ,rt[N],a[N],b[N],cnt,fa[N],st[N][30],lg[N];
int query(int x,int y){
	int l=lg[y-x+1];
	return max(st[x][l],st[y-(1<<l)+1][l]);
}
int find(int x){
	if(fa[x]==x) return x;
	return fa[x]=find(fa[x]);
}
struct T{
	int ls,rs,ma,mb,ans;
}tree[30*N];
void push_up(int x,int l,int r){
	if(l==r)return ;
	int mid=(l+r)/2,ls=tree[x].ls,rs=tree[x].rs,al=0,bl=0,ar=0,br=0;
	tree[x].ma=tree[x].mb=tree[x].ans=0;
	if(ls){
		al=tree[ls].ma,bl=tree[ls].mb;
		tree[x].ans=max(tree[ls].ans,tree[x].ans);
	}
	else bl=query(l,mid);
	if(rs){
		ar=tree[rs].ma,br=tree[rs].mb;
		tree[x].ans=max(tree[rs].ans,tree[x].ans);
	}
	else br=query(mid+1,r);
	if(al>0&&br>0) tree[x].ans=max(tree[x].ans,al+br);
	tree[x].ma=max(ar,al);
	tree[x].mb=max(br,bl);
}
void build(int &x,int l,int r,int k){
	x=++cnt;
	if(l==r){
		tree[x]={0,0,a[k],0,0};
		return ;
	}
	int mid=(l+r)/2;
	if(k<=mid) build(tree[x].ls,l,mid,k);
	else build(tree[x].rs,mid+1,r,k);
	push_up(x,l,r);
}
int merge(int x,int y,int l,int r){
	if(x==0||y==0) return x+y;
	int mid=(l+r)/2;
	tree[x].ls=merge(tree[x].ls,tree[y].ls,l,mid);
	tree[x].rs=merge(tree[x].rs,tree[y].rs,mid+1,r);
	push_up(x,l,r);
	return x;
}
signed main(){
	cin>>cid>>n>>typ;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++){
		if(i==1) lg[i]=0;
		else lg[i]=lg[i>>1]+1;
		cin>>b[i];
		st[i][0]=b[i];
		fa[i]=i;
	}
	for(int j=1;1<<j<=n;j++)
		for(int i=1;i+(1<<j)-1<=n;i++){
			st[i][j]=max(st[i][j-1],st[i+(1<<(j-1))][j-1]);
		}
	for(int i=1;i<=n;i++)build(rt[i],1,n,i);
	for(int i=1,z=0;i<n;i++){
		int x,y,xx,yy;
		cin>>x>>y;
		x=x^(z*typ),y=y^(z*typ);
		xx=find(x),yy=find(y);
		rt[xx]=merge(rt[xx],rt[yy],1,n);
		fa[yy]=xx;
		z=max(tree[rt[xx]].ans,0);
		cout<<z<<"\n";
	}
	return 0;
}
```
