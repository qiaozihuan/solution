题意写的有点难看了，这里总结一份：

你需要处理 $N$ 个事件，事件一共有三种类型：

- 事件 $1$：将 $[l,r]$ 中的每个元素和 $k$ 取 $\max$。

- 事件 $2$：撤销先前的一个事件 $1$。

- 事件 $3$：查询 $[l,r]$ 中元素的最小值。

上述元素的下标为实数。

---

首先无论怎么做都肯定要把看起来很诡异的“实数”的限制消掉。 

直接去想怎么消是困难的，我们可以先把“实数”当成“整数”，看这样为什么会错，然后再去修复。

稍微找一下会有这样一个反例：

构造几个操作如下图所示：

- $[1,4]$ 和 $10$ 取 $\max$。

- $[1,2]$ 和 $11$ 取 $\max$。

- $[3,4]$ 和 $11$ 取 $\max$。

- 查询 $[1,4]$ 的最小值。

显然我们可以通过取 $(2,3)$ 的任意一个值，其仍然为 $10$。

换而言之，我们需要通过一些操作，使得 $\forall i$，我们可以显式的表现出 $(i,i+1)$ 中的一个实数。

体现到代码上，我们给每一个数都 $\times 2$ 即可。

---

现在这个题目长的就比较正常了，我们开始考虑如何处理。

撤销操作启示我们想到线段树分治。

那我们就需要实现一个“可撤销，支持区间取 $\max$，求区间 $\min$” 的数据结构。

去实现一个线段树，然后把所有被更改的节点全部丢入栈内去撤销就可以了。

这里介绍一个写起来稍微优秀一点的写法：我们进行另类的 `pushdown` 操作，在进入每个点的时候再去继承父亲的懒标记。

这样我们每次修改就只会修改访问到的节点，而不会因为 `pushdown` 多出更多点了！

我写代码的时候喜欢写注释和空行，所以可能不是很好看。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define fa(p) (p>>1)
#define ls(p) (p<<1)
#define rs(p) ((p<<1)|1)
#define mid ((l+r)>>1)
#define ll long long
using namespace std;

const int N=2e5+5,M=4e5+5,P=4e6+5,Q=1e7+5;
int t[N],b[M],idx,len,cnt;
struct node{int x,y;}c[N];
struct edge{char ch;int x,y,k;}a[N];
struct item{int x,y,k;};vector<item> v[P];
struct Segment_Tree{//支持区间取 max，求区间 min 和回滚
	struct Node{int minn;}tr[P];
	struct Edge{int id;Node tx;}st[Q];int top;
	//minn 需要同时维护最小值和懒标记
	
	inline void change(int p,int l,int r,int x,int y,int k){//将 [x,y] 与 k 取 max
		st[++top]={p,tr[p]};//记录当前点的状态
		tr[p].minn=max(tr[p].minn,tr[fa(p)].minn);//继承父亲的懒标记
		if(x<=l && r<=y){tr[p].minn=max(tr[p].minn,k);return;}//打上标记是取 max
		if(x<=mid) change(ls(p),l,mid,x,y,k);
		if(y>mid) change(rs(p),mid+1,r,x,y,k);
		tr[p].minn=max(tr[p].minn,min(tr[ls(p)].minn,tr[rs(p)].minn));
	}

	inline int ask(int p,int l,int r,int x,int y){//求 [x,y] 的最小值
		st[++top]={p,tr[p]};//记录当前点的状态
		tr[p].minn=max(tr[p].minn,tr[fa(p)].minn);//继承父亲的懒标记
		if(x<=l && r<=y) return tr[p].minn;
		int ans=2e9;
		if(x<=mid) ans=min(ans,ask(ls(p),l,mid,x,y));
		if(y>mid) ans=min(ans,ask(rs(p),mid+1,r,x,y));
		return ans;
	}

	inline void clear(int tmp){while(top!=tmp) tr[st[top].id]=st[top].tx,top--;}//回滚至 tmp
}tr;
/*
b 和 idx 用来离散化
c 记录每个操作的生效时间
a 存储操作以离散化并记录每个操作的时间
*/

inline int read(){
	int s=0,f=1;char ch=getchar();
	while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
	while(isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
	return s*f;
}

inline void change(int p,int l,int r,int x,int y,int xx,int yy,int k){//[x,y] 时刻将 [xx,yy] 区间加 k
	if(x<=l && r<=y){v[p].push_back({xx,yy,k});return;}
	if(x<=mid) change(ls(p),l,mid,x,y,xx,yy,k);
	if(y>mid) change(rs(p),mid+1,r,x,y,xx,yy,k);
}

inline void solve(int p,int l,int r){
	int tmp=tr.top;
	//执行当前位置的操作
	for(auto tmp:v[p]){
		int x=tmp.x,y=tmp.y,k=tmp.k;
		tr.change(1,1,len,x,y,k);
	}
	//处理当前询问或继续往下，因为要撤销修改，所以不 return
	if(l==r){
		if(a[l].ch=='?'){
			int x=a[l].x,y=a[l].y;
			cout<<tr.ask(1,1,len,x,y)<<"\n";
		}
	}else{
		solve(ls(p),l,mid);
		solve(rs(p),mid+1,r);
	}
	//撤销所有修改
	tr.clear(tmp);
}

signed main(){
	int n;cin>>n;
	//离线处理，离散化，得到每一个操作的生效时间
	for(int i=1;i<=n;i++){
		char ch;cin>>ch;
		if(ch=='+'){
			int x=read(),y=read(),k=read();
			a[i]={ch,x,y,k};b[++idx]=x,b[++idx]=y;
		}else if(ch=='-'){
			int x=read();
			a[i]={ch,x};
		}else{
			int x=read(),y=read();
			a[i]={ch,x,y};b[++idx]=x,b[++idx]=y;
		}
	}
	sort(b+1,b+idx+1);len=unique(b+1,b+idx+1)-b-1;
	/*
	关于下面的一堆 ×2
	题目所述的 “实数” 其实是假的
	其能卡的东西其实很有限，只有这种：
		[1,4] 和 10 取 max
		[1,2] 和 11 取 max
		[3,4] 和 11 取 max
		查询 [1,4] 的最小值
	因为有位置 2.5，答案应该为 10
	所以我们直接给每一个点的坐标都 ×2，就可以处理这个问题了！ 
	*/
	for(int i=1;i<=n;i++){
		char ch=a[i].ch;
		if(ch=='+'){
			a[i].x=2*(lower_bound(b+1,b+len+1,a[i].x)-b);
			a[i].y=2*(lower_bound(b+1,b+len+1,a[i].y)-b);
			c[i]={i,n},t[++cnt]=i;//默认全部生效，记录“标识符”
		}else if(ch=='-') c[t[a[i].x]].y=i;//标记结束生效的时间
		else{
			a[i].x=2*(lower_bound(b+1,b+len+1,a[i].x)-b);
			a[i].y=2*(lower_bound(b+1,b+len+1,a[i].y)-b);
		}
	}
	//把每一个操作的生效时间打进线段树中
	for(int i=1;i<=n;i++){
		if(a[i].ch=='+'){
			int x=c[i].x,y=c[i].y,xx=a[i].x,yy=a[i].y,k=a[i].k;
			change(1,1,n,x,y,xx,yy,k);
		}
	}
	//进行线段树分治，求解答案
	len*=2;solve(1,1,n);
	return 0;
}
```
:::
