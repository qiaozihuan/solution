## 前言

考试原题，老师搬的联考题。（话说这种复杂度分析题还挺有意思的）

## 正文

如果不考虑第二个操作，线段树维护好做的，因为我们有懒标记。但是第二个操作的特殊性导致我们没办法直接下传，所以我们就需要用**标记永久化**的思想。

首先对于每个线段树节点我们可以开一个优先队列，用于维护节点懒标记。对于加入操作和查询操作都是好做的，在对应节点直接处理即可，这一步复杂度没有什么问题，均为 $O(m \log n^2)$。同时我们也知道了数的总数在 $O(m \log n)$ 量级。

由于总数限制，只要我们的删除操作能够做到精确删除，那么均摊复杂度就有保障。类比吉司机线段树的修改操作，我们在遇到最大值小于修改值 $x$ 的节点直接退出，否则就继续递归查找。这样我们每找一个数所需要的时间复杂度约为 $O(\log n)$，所以还是 $O(m \log n^2)$。

但是实际上一些标记就算被删除了它会影响子节点，这一部分我们需要做到实时维护。在递归下传标记的过程中我们只添加与修改无关节点的标记，因为有关的就直接删除了。不难发现由于某次插入操作是连续的，然后其对应删除操作等价把其分成了至多两个区间，我们要做的就是下传它们的标记，在不超过常数次递归下它就会变成一段前缀形式，拆成有限个标记。这里总量还是 $O(m \log n^2)$ 的。

## 实现细节

首先，我们发现在删除操作时更新节点信息的时候有可能会访问到叶子节点。如果不想特判的话就开 $8$ 倍空间，然后注意同时需要处理叶子节点更新的情况。具体而言，访问空节点是最大值为 $-1$ 而不是 $0$，这样修改就不会导致错把节点信息更新为 $0$ 了。

下面提供代码，加了防抄袭细节。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+10;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
int n,m,l,r,op,k,c[N<<3];
priority_queue <int,vector<int>,less<int> > tag[N<<3];
void updata(int x){
	c[x]=max(max(c[x<<1],c[x<<1|1]),tag[x].top());//如果x是叶节点，你x<<1没清空赋-1，那么你将会得到30tps的好成绩 
}
void build(int x,int l,int r){
	c[x]=-1,tag[x].push(-1);
	if(l==r)return;int mid=(l+r)>>1;
	build(x<<1,l,mid),build(x<<1|1,mid+1,r);
}
void pushdown(int x,int y){
	c[x]=max(c[x],y),tag[x].push(y);
}
void change(int x,int l,int r,int s,int t,int k){
	if(l>=s&&r<=t){
		pushdown(x,k);
		return;
	}int mid=(l+r)>>1;
	if(s<=mid)change(x<<1,l,mid,s,t,k);
	if(t>mid)change(x<<1|1,mid+1,r,s,t,k);updata(x);
}
void down(int x,int l,int r,int s,int t,int k){
	if(l>=s&&r<=t)return;int mid=(l+r)>>1;
	if(s>mid)pushdown(x<<1,k),down(x<<1|1,mid+1,r,s,t,k);
	else{
		if(t<=mid)pushdown(x<<1|1,k),down(x<<1,l,mid,s,t,k);
		else down(x<<1,l,mid,s,t,k),down(x<<1|1,mid+1,r,s,t,k);
	}updata(x);
}
void xg(int x,int l,int r,int s,int t,int k){
	if(k==-1)return;
	if(c[x]<k)return;
	if(tag[x].top()==k){
		tag[x].pop();
		down(x,l,r,s,t,k),updata(x);
		return;
	}int mid=(l+r)>>1;
	if(s<=mid)xg(x<<1,l,mid,s,t,k);
	if(t>mid)xg(x<<1|1,mid+1,r,s,t,k);updata(x);
}
int query(int x,int l,int r,int s,int t){
	if(l>=s&&r<=t)return c[x];int mid=(l+r)>>1;
	if(s>mid)return max(tag[x].top(),query(x<<1|1,mid+1,r,s,t));
	else{
		if(t<=mid)return max(tag[x].top(),query(x<<1|1,l,mid,s,t));
		return max(query(x<<1,l,mid,s,t),max(query(x<<1|1,mid+1,r,s,t),tag[x].top()));
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n >> m;build(1,1,n);memset(c,-1,sizeof(c));//注意看，这句代码叫赋-1 
	for(int i = 1;i <= m;i++){
		cin >> op >> l >> r;
		if(op==1){
			cin >> k;
			change(1,1,n,l,r,k);
		}else if(op==2)xg(1,1,n,l,r,query(1,1,n,r,l));
		else cout << query(1,1,n,l,r) << "\n";
	}
	return 0;
}


```
