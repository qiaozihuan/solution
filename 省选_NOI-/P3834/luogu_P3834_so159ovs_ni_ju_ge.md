[题目传送门](https://www.luogu.com.cn/problem/P3834)。
## 主席树
前置知识：线段树、权值线段树。

主席树即可持久化线段树，“可持久化”的意思就是可以访问各个历史版本，那么版本该怎么存储呢？

简单的复制无论是时间还是空间上的复杂度都很高，所以需要进行优化。不难发现，从旧版本到新版本，有很大一部分点是不用改变的，所以就可以像这样：
![](https://cdn.luogu.com.cn/upload/image_hosting/cbgctzft.png)

可以看出来，主席树的特点是有很多的根节点，不同的根节点对应着不同的版本。

### 存储
对比线段树，访问子节点显然不能再用 $pos\times 2$ 和 $pos\times 2 + 1$，所以需要使用 $lc$ 和 $rc$ 来存储子节点，另外，因为节点是动态增加的，所以需要统计总结点数，还要开数组记录根节点编号。
```cpp
int ns,rs,root[1000001];//ns为节点总数，rs为根节点总数
struct node {
	int lc,rc,l,r,dat;
} tree[23000001];//23倍空间！
```
### 新建
非常简单，新节点的编号即为加入后的节点总数。
```cpp
void make(int pos) {
	tree[++ns]=tree[pos];//新节点编号的信息与编号为pos的节点一样
}
```
### 建树
与线段树类似，需要注意，要将该节点的父节点的 $lc$ 和 $rc$ 赋值。
```cpp
void build(int left,int right,int f) {;
	tree[++ns].l=left;
	tree[ns].r=right;
	if(tree[f].lc==0)tree[f].lc=ns;
	else tree[f].rc=ns;
	if(left==right) {
		tree[ns].dat=a[left];
		return;
	}
	int mid=(left+right)/2,nows=ns;
	build(left,mid,nows);
	build(mid+1,right,nows);
	tree[nows].dat=tree[tree[nows].lc].dat+tree[tree[nows].rc].dat;
}
```
### 单点修改
和线段树没太大的区别，在修改之前先建新版本即可。
```cpp
void tplus(int pos) {
	if(tree[pos].l==tree[pos].r) {
		make(pos);
		tree[ns].dat=val;
		return;
	}
	int mid=(tree[pos].l+tree[pos].r)/2;
	if(goal<=mid) {
		tplus(tree[pos].lc);
		make(pos);
		tree[ns].lc=ns-1;
	}
	if(goal>mid) {
		tplus(tree[pos].rc);
		make(pos);
		tree[ns].rc=ns-1;
	}
	tree[ns].dat=tree[tree[ns].lc].dat+tree[tree[ns].rc].dat;
	if(pos==root[loc])root[++rs]=ns;//注意将新的根节点存进root
}
```
### 懒标签
懒标签的下传其实和线段树没有什么区别。
```cpp
void pushdown(int pos) {
	if(tree[pos].lazy==0) return;
	tree[tree[pos].lc].dat=tree[tree[pos].lc].lazy=tree[pos].lazy;
	tree[tree[pos].rc].dat=tree[tree[pos].rc].lazy=tree[pos].lazy;
	tree[pos].lazy=0;
}
```
### 本题做法
建 $n+1$ 个版本的权值线段树，版本编号为 $0\sim n$，版本 $i$ 表示区间 $[1\sim i]$ 每个数出现的次数，特别的， $i=0$ 时的权值线段树为空。

这样区间 $[l\sim r]$ 中 $x$ 出现的次数就是区间 $[1\sim r]$ 中出现的次数减去区间 $[1\sim l-1]$ 中出现的次数，然后用类似平衡树的方式查找答案即可。

注意本题还需要离散化。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=8e6;//空间还是要开到很大的
int a[200001],root[200001],b[200001],n,m,ns,rs,loc,goal,val,le,ri;
struct node {
	int lc,rc,l,r,dat,lazy;
} tree[N];
struct ckid {
	int sit,dat;
} v[200001];
bool cmp(ckid x,ckid y) {
	return x.dat<y.dat;
}
int read() {
	int s=0,w=1;
	char ch=getchar();
	while(ch<'0'||ch>'9') {
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9')s=s*10+ch-'0',ch=getchar();
	return s*w;
}
void print(int x) {
	if(x<0) {
		putchar('-');
		x=-x;
	}
	if(x>9)print(x/10);
	putchar(x%10+'0');
}
void make(int pos) {
	tree[++ns]=tree[pos];
}
void build(int left,int right,int f) {//建初始树
	tree[++ns].l=left;
	tree[ns].r=right;
	if(tree[f].lc==0)tree[f].lc=ns;
	else tree[f].rc=ns;
	if(left==right) {
		tree[ns].dat=a[left];
		return;
	}
	int mid=(left+right)/2,nows=ns;
	build(left,mid,nows);
	build(mid+1,right,nows);
	tree[nows].dat=tree[tree[nows].lc].dat+tree[tree[nows].rc].dat;
}
void tplus(int pos) {
	if(tree[pos].l==tree[pos].r) {
		make(pos);
		tree[ns].dat+=val;
		return;
	}
	int mid=(tree[pos].l+tree[pos].r)/2;
	if(goal<=mid) {
		tplus(tree[pos].lc);
		make(pos);
		tree[ns].lc=ns-1;
	}
	if(goal>mid) {
		tplus(tree[pos].rc);
		make(pos);
		tree[ns].rc=ns-1;
	}
	tree[ns].dat=tree[tree[ns].lc].dat+tree[tree[ns].rc].dat;
	if(pos==root[loc])root[++rs]=ns;
}
int tfind(int pos,int sop) {
	if(tree[pos].l==tree[pos].r)return tree[pos].l;
	int k=tree[tree[sop].lc].dat-tree[tree[pos].lc].dat;
	if(k>=val)return tfind(tree[pos].lc,tree[sop].lc);
	else {
		val-=k;
		return tfind(tree[pos].rc,tree[sop].rc);
	}
}
void lsh() {//离散化
	sort(v+1,v+n+1,cmp);
	for(int i=1; i<=n; i++) {
		a[v[i].sit]=i;
		b[i]=v[i].dat;
	}
}
void updata() {//建树
	for(int i=0; i<n; i++) {
		goal=a[i+1];
		val=1;
		loc=i;
		tplus(root[i]);
	}
}
int main() {
	cin>>n>>m;
	for(int i=1; i<=n; i++) {
		cin>>v[i].dat;
		v[i].sit=i;
	}
	lsh();
	rs=0;
	root[0]=1;
	build(1,n,0);
	updata();
	for(int i=1; i<=m; i++) {
		cin>>le>>ri>>val;
		cout<<b[tfind(root[le-1],root[ri])]<<endl;
	}
}
```
