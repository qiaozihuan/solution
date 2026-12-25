# 前置知识
此做法需要用到**线段树合并**和**可持久化线段树**。

可以以做做模板题。

线段树合并：[P4556](https://www.luogu.com.cn/problem/P4556)。

可持久化线段树：[P3919](https://www.luogu.com.cn/problem/P3919)和[P3834](https://www.luogu.com.cn/problem/P3834)。

# 题目分析
这个题就是将相连的两个点求并集，再次赋给这两个点。

我们很轻松就能想到**线段树合并**。但是如果单纯用线段树合并，他能给你的空间卡成 $O(n^2\log{n})$。这都是血的教训啊。

但是算法肯定是没问题的，那么想该如何优化。

**可持久化线段树**就可以帮我们解决这个问题。可持久化正好可以帮助我们减少空间消耗，大概是 $O(n\log{n})$。十分充裕。

但是可持久化线段树合并在 merge 函数中有些改变。合并时需要更新版本。具体代码如下：

```cpp
int merge(int x,int y,int l,int r){
	if(!x||!y)return x|y;
	int v=newnode(); //需要重开点进行持久化更新版本
	if(l==r){
		tree[v].s=tree[x].s+tree[y].s;
		return v;
	}
	int mid=(l+r)>>1;
	tree[v].ls=merge(tree[x].ls,tree[y].ls,l,mid);
	tree[v].rs=merge(tree[x].rs,tree[y].rs,mid+1,r);
	pushup(v);
	return v;
}
```
那么现在操作 $1$ 和操作 $2$ 就很好进行维护了，就是纯模板。

那么现在思考操作 $3$，它也可以被看作是每个数据块拥有那些点来进行计算。但是我们直接正着来遍历一遍发现是有问题的，这个拥有点的集合就会无法传递。

正难则反，我们看一下倒着合并是否可以。惊奇的发现倒着合并竟然刚好可以得到正确的集合！但是查询顺序有先后，我们按照点值域来作为下标的话无法区分时间顺序进行回答询问。

所以我们考虑用时间作为下标进行维护。如果在 $t$ 时间发生合并那么当前数据块的集合至少增加 $1$。所以我们就在当前时间 $t$ 处加 $1$。在与要合并的数据块的集合取并集。就能把增加量传递过来。最后的答案就是 $1$ 至查询时间 $t$ 的前缀和。

这样分析完了思路就很清晰了。有不懂的可以自己画画图理解一下，毕竟文字确实没有图像直观。

# Code
```cpp
#include <bits/stdc++.h>
using namespace std;
const int maxn=3e5+10;
char opt[maxn];int x[maxn],y[maxn],ans[maxn];
int idx[maxn],tot;
struct node{
	int ls,rs;
	int s;
}tree[maxn*400];
int rt[maxn],cnt;
int newnode(){
	int v=++cnt;
	tree[v].ls=tree[v].rs=tree[v].s=0;
	return v;
}
void pushup(int v){
	tree[v].s=tree[tree[v].ls].s+tree[tree[v].rs].s;
}
void update(int pre,int &v,int l,int r,int x,int k){
	v=newnode();
	tree[v]=tree[pre];
	if(l==r){
		tree[v].s+=k;
		return ;
	}
	int mid=(l+r)>>1;
	if(x<=mid)update(tree[pre].ls,tree[v].ls,l,mid,x,k);
	else update(tree[pre].rs,tree[v].rs,mid+1,r,x,k); 
	pushup(v);
}
int merge(int x,int y,int l,int r){
	if(!x||!y)return x|y;
	int v=newnode();
	if(l==r){
		tree[v].s=tree[x].s+tree[y].s;
		return v;
	}
	int mid=(l+r)>>1;
	tree[v].ls=merge(tree[x].ls,tree[y].ls,l,mid);
	tree[v].rs=merge(tree[x].rs,tree[y].rs,mid+1,r);
	pushup(v);
	return v;
}
int ask(int v,int l,int r,int x){
	if(l==r)return tree[v].s;
	int mid=(l+r)>>1;
	if(x<=mid)return ask(tree[v].ls,l,mid,x);
	else return ask(tree[v].rs,mid+1,r,x);
}
int ask_sum(int v,int l,int r,int x,int y){
	if(x>y)return 0;
	if(!v)return 0;
	if(l>y||r<x)return 0;
	if(l>=x&&r<=y)return tree[v].s;
	int mid=(l+r)>>1;
	return ask_sum(tree[v].ls,l,mid,x,y)+ask_sum(tree[v].rs,mid+1,r,x,y);
}
int main(){
	int n,m;
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)update(rt[0],rt[i],1,n,i,1);
	for(int i=1;i<=n+m-1;i++){
		scanf("\n%c%d",&opt[i],&x[i]);
		if(opt[i]=='S'){
			scanf("%d",&y[i]);
			rt[x[i]]=merge(rt[x[i]],rt[y[i]],1,n);
			rt[y[i]]=rt[x[i]];
		}else if(opt[i]=='Q'){
			scanf("%d",&y[i]);
			ans[i]=ask(rt[x[i]],1,n,y[i]);
		}else{
			idx[++tot]=i;
		}
	}
	for(int i=1;i<=cnt;i++){
		tree[i].ls=tree[i].rs=tree[i].s=0;//这个地方不初始化会有问题
	}
	cnt=0;
	for(int i=1;i<=n;i++)rt[i]=++cnt;
	for(int i=n+m-1;i>=1;i--){
		if(opt[i]=='S'){
			update(rt[x[i]],rt[x[i]],1,n+m-1,i,1);
			rt[x[i]]=merge(rt[x[i]],rt[y[i]],1,n+m-1);
			rt[y[i]]=rt[x[i]];
		}
	}
	for(int i=1;i<=n+m-1;i++){
		if(opt[i]=='Q'){
			if(ans[i])puts("yes");
			else puts("no");
		}else if(opt[i]=='C'){
			printf("%d\n",ask_sum(rt[x[i]],1,n+m-1,1,i)+1);
		}
	}

	return 0;
}


```
