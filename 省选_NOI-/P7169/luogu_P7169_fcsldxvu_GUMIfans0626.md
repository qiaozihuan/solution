我们先将一般问题特殊化，观察到题目中  Subtask 4   中  A  数列中的数各不同，我们不妨从  Sub 4   入手分析：

首先让我们来思考这样一件事，是通过从 B 数组找 A 数组这种方式得到答案比较简单，还是通过从 A 数组找 B 数组这种方式比较简单？

显然是前者，原因在于 B 数组不变， A 数组是变化的。

而如果想要对答案产生贡献（即 $ A_i  =  B_i$  ），显然 $ A_i$ 是要进行变化的，如何变化？需要一个与 $B_i$ 相等的 $A_j$ ，且需要满足 $ i-j $ 这个子区间 $A_j$ 是最大的，不然会被其他更大的值覆盖掉。

所以，将每种等可能会产生贡献的操作抽象为一条条线段，让它们以  B  数组的某个元素为起点，并以  A  数组的某个元素为重点，这样，我们就把问题转化为了：

给出一些从  B  到  A  的线段，要求删掉一些线段，使保留下来的线段互不相交，注意我们此时讨论的情况是  A  中的数各不相同，这就是一个经典的LIS问题，用struct记录线段的下标（在  A  的哪号元素结束，从  B  的哪号元素出发）以终点为第一关键字，起点为第二关键字升序排序，求起点的  LIS  即可。

想通了特殊化的问题，一般化的问题就是顺水推舟。

**此时  A    数组中的数可能会出现相同的情况，这意味着我们需要对线段的终点位置进行思考，不难发现，如果从最优性考虑，终点位置需要尽可能的距离起点近，这样我们可以避免污染更多的值，增大对答案的贡献。**

不妨令 $L_i$ 这个位置为从 $i$ 往左数距离最近的，子区间中数值最大的，且满足 $A_{Li}=B_i$ 的下标， $R_i$ 同理，再设 $dp_{i,j}$ 为在 $B$ 数组中的前 $i$ 个数， $A$ 数组中所有对答案产生贡献的线段中，指向最大编号的点是 $j$ ，我们有转移方程:

 $dp_{i,L_i}=max(dp_{i-1,j})+1,1 \le j \le L_i.$

 $dp_{i,R_i}=max(dp_{i-1,j})+1,1 \le j \le R_i.$

不难发现  $dp_{i,j}$  的值只与 $i-1$ 有关，所以将 $i$ 这一维用滚动数组滚掉， $dp$ 被优化为了**一维**，且可以用**线段树求最大值**来优化。

而关于 $L_i$  和   $R_i$ 的求法，我用的是   set+STL  去求，好了，来看代码：
```cpp
#include<bits/stdc++.h>
#define lc p<<1
#define rc p<<1|1
using namespace std;
const int MAXN=1e5+25;
int n;
struct Node{
	int num,id;
}a[MAXN<<1];
bool cmp(Node n1,Node n2){
	if(n1.num==n2.num) return n1.id>n2.id;
	return n1.num>n2.num;
}
set<int>st;
int L[MAXN],R[MAXN],nm[MAXN];
struct Tree{
	int l,r,mx;
}tree[MAXN<<2];
void build(int p,int l,int r){
	tree[p]={l,r,0};
	if(l==r) return ;
	int mid=l+r>>1;
	build(lc,l,mid);build(rc,mid+1,r);
}
void change(int p,int x,int k){
	if(tree[p].l==tree[p].r){
		tree[p].mx=k;
		return ;
	}
	int mid=tree[p].l+tree[p].r>>1;
	if(x<=mid) change(lc,x,k);
	else change(rc,x,k);
	tree[p].mx=max(tree[lc].mx,tree[rc].mx);
}
int query(int p,int x,int y){
	if(x>y) return 0;
	if(x<=tree[p].l && tree[p].r<=y){
		return tree[p].mx;
	}
	int mid=tree[p].l+tree[p].r>>1;
	int tot=-2000000000;
	if(x<=mid) tot=max(tot,query(lc,x,y));
	if(y>mid) tot=max(tot,query(rc,x,y));
	return tot;
}
int main(){
	scanf("%d",&n); 
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i].num);
		a[i].id=i;
	}
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i+n].num);
		a[i+n].id=-i;
	}
	sort(a+1,a+1+2*n,cmp);
	for(int i=1;i<=n<<1;i++) {
		if(a[i].id>0) nm[a[i].id]=a[i].num;
	}
	build(1,1,n);
	st.insert(0);
	st.insert(2*n+1);
	for(int i=1;i<=2*n;i++){
		if(a[i].id>0){
			st.insert(a[i].id);
		}else{
			int l=*st.lower_bound(-a[i].id);
			if(nm[l]==a[i].num){
				R[-a[i].id]=l;
			}
			int r=*--st.upper_bound(-a[i].id);
			if(nm[r]==a[i].num){
				L[-a[i].id]=r;
			}
		}
	}
	for(int i=1;i<=n;i++){
		int l=query(1,1,L[i]);
		int r=query(1,1,R[i]);
		
		if(L[i]) change(1,L[i],l+1);
		if(R[i]) change(1,R[i],r+1);
	}
	printf("%d",query(1,1,n));
	return 0;
}
```

题解结束，希望能帮到你！
