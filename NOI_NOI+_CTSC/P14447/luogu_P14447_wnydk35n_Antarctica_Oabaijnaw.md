好神的题啊，赛时以为是神秘图论然后直接暴毙 20 分走人。

## 思路

显然我们完全可以挑出来攻击力最高的区然后用这个区攻击防御力比他低的其他的区，设这个区的攻击力为 $a_m$，防御力为 $b_m$，能被这个区击败的区的数量为 $c$。然后我们发现如果某个不能被这个区击败的区能击败这个区那么就可以消灭 $c+1$ 个区，否则只能消灭 $c$ 个区。另外，如果 $a_m<b_m$，那么这个攻击力最高的区就完全是马奇诺防线根本打不穿，也是只能消灭 $c$ 个区。

但很可惜，在**不能被这个区击败的区都不能击败这个区**的情况下，还有别的可能。如果我们可以找到一只能被攻击力最高的区击败的区，让这个区先不被击败，然后如果这个区能击败攻击力最高的区，那么就可以让这个区击败攻击力最高的区，再找另外一个区击败这个区。

如此往复，如果我们可以在能被攻击力最高的区击败的区里找到 $k$ 个区 $x_1,x_2,x_3,\cdots,x_k$，再在不能被攻击力最高的区击败的区里找到另外一个区 $x$ 满足：

- $a_{x_1}>b_m$
- $a_{x_2}>b_{x_1}$
- $\cdots$
- $a_x>b_{x_n}$

那么我们就可以通过这种旁敲侧击的方式消灭总共 $c+1$ 个区。否则就是 $c$ 个区。

对于 $x$，肯定是找不能被攻击力最高的区击败的区里攻击力最高的区，也就是确保 $a_x$ 最大。

随后我们又发现：对于往复中的那 $k$ 个区中的任意一个，都必须满足 $a_{x_i}>b_{x_i}$。原因很简单，在循环往复的过程中，如果 $a_{x_i}<b_{x_i}$，那么后面的 $a_{x_{i+1}}$ 反而需要更大，一定不优。（很抽象，感性理解）

另外，显然 $a_x$ 一定小于 $b_m$。因为**不能被这个区击败的区都不能击败这个区**。

于是我们画一下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/ydpzcti8.png?)

这就很直观了：如果往复中的 $k$ 个区组成的区间的并能够覆盖 $a_x$ 到 $b_m$ 的区间，那么就可以。

换一种说法，就是 $(b_{x_i},a_{x_i}]$ 这 $k$ 个区间的并可以覆盖 $(a_x,b_m]$。（为了便于写代码统一左开右闭，左闭右开应该也行，但是左闭右闭肯定不行，后面写线段树的时候就知道了）

现在对于每一次查询，流程很明确了：

- 找到攻击力最高的区 $m$。
- 确定 $a_m>b_m$（否则走人）。
- 确定这个区能击败的区的个数 $c$。
- 确定这个区不能击败的区里攻击力最高的区 $x$。
- 确定 $x$ 无法击败 $m$（否则走人）。
- 确定 $(a_x,b_m]$ 是否能被完全覆盖。

## 实现

喜闻乐见的线段树和并不怎么喜闻乐见的 `multiset`。

#### 找到攻击力最高的区 $m$

开一个 `multiset<pair<int,int>>s` 维护所有的 $(a,b)$ 对。然后直接找 `s.rbegin()` 即可。

#### 确定 $a_m>b_m$

同上。

#### 确定这个区能击败的区的个数 $c$

对 $b_i$ 开一棵权值线段树（这需要事先把 $a_i$ 和 $b_i$ 都离散化），每个节点维护区的个数。直接区查 $[1,a_m]$ 即可。

#### 确定这个区不能击败的区里攻击力最高的区 $x$

权值线段树上再维护一下区间最大值。区查 $[a_m+1,\text{inf}]$ 即可。

#### 确定 $x$ 无法击败 $m$

这个就不用给了。

#### 确定 $(a_x,b_m]$ 是否能被完全覆盖

这就很好玩了。

我们还得再开一棵线段树维护区间。对于所有 $a_i>b_i$ 把 $(b_i,a_i]$ 拍到线段树上，查询时查询 $(a_x,b_m]$ 是否完全非空就行了。

### 修改

这题得应付修改操作。

对于第一棵线段树，为了搞删除操作，我们被迫在每一个叶子结点上再开一个 `multiset` 维护这个节点上有哪些 $a$ 值（**这个值不能是离散化后的，必须是原来的值**），然后单点修改时就可以很方便地通过读取 `rbegin()` 搞到最大值了。

对于第二棵线段树，我们完全可以把区间变化视作区间加减，查询是否完全非空可以转化为查询区间最小值是否非零，区修区查板子。

### 其他需要注意的

`multiset` 肯定不能直接 `erase`，不然一个值就全删完了。

两棵线段树千万不要搞混，不然就会出现一堆奇奇怪怪的错误。（不过如果是统一封装在结构体里当我没说）

---

随后你就可以静静地调代码了，在经过一上午的奋战之后，你得到这坨区一样的代码：

```cpp
#include<bits/stdc++.h>
#define ls (id<<1)
#define rs (id<<1|1)
using namespace std;
int n,q;
int a[400005],b[400005],ap[400005],bp[400005];
struct qry{
	int id,a,b;
}qs[400005];
vector<int>l;
inline int find(int x){
	return lower_bound(l.begin(),l.end(),x)-l.begin()+1;
}
multiset<pair<int,int>>s;
multiset<int>lsts[2000005];
int siz;
struct segment1{
	int l,r,mx,cnt;
}t[7000000];
inline void pushup(int id){
	t[id].cnt=t[ls].cnt+t[rs].cnt;
	t[id].mx=max(t[ls].mx,t[rs].mx);
}
void build(int id,int l,int r){
	t[id].l=l,t[id].r=r;
	if(t[id].l==t[id].r){
		t[id].cnt=lsts[l].size();
		if(lsts[l].empty())t[id].mx=0;
		else t[id].mx=(*lsts[l].rbegin());
		return;
	}
	int mid=(l+r)>>1;
	build(ls,l,mid);
	build(rs,mid+1,r);
	pushup(id);
}
void add(int id,int x,int k){
	if(t[id].l>x||t[id].r<x)return;
	if(t[id].l==t[id].r){
		t[id].cnt++;
		lsts[x].insert(k);
		t[id].mx=(*lsts[x].rbegin());
		return;
	}
	add(ls,x,k);
	add(rs,x,k);
	pushup(id);
}
void erase(int id,int x,int k){
	if(t[id].l>x||t[id].r<x)return;
	if(t[id].l==t[id].r){
		t[id].cnt--;
		lsts[x].erase(lsts[x].lower_bound(k));
		if(lsts[x].empty())t[id].mx=0;
		else t[id].mx=(*lsts[x].rbegin());
		return;
	}
	erase(ls,x,k);
	erase(rs,x,k);
	pushup(id);
}
int querycnt(int id,int l,int r){
	if(t[id].l>r||t[id].r<l)return 0;
	if(t[id].l>=l&&t[id].r<=r)return t[id].cnt;
	return querycnt(ls,l,r)+querycnt(rs,l,r);
}
int querymx(int id,int l,int r){
	if(t[id].l>r||t[id].r<l)return 0;
	if(t[id].l>=l&&t[id].r<=r)return t[id].mx;
	return max(querymx(ls,l,r),querymx(rs,l,r));
}
struct segment2{
	int l,r;
	int minn,tag;
}t2[7000005];
void build2(int id,int l,int r){
	t2[id].l=l,t2[id].r=r;
	if(t2[id].l==t2[id].r)return;
	int mid=(l+r)>>1;
	build2(ls,l,mid);
	build2(rs,mid+1,r);
}
void pushdown(int id){
	if(t2[id].tag){
		t2[ls].tag+=t2[id].tag;
		t2[ls].minn+=t2[id].tag;
		t2[rs].tag+=t2[id].tag;
		t2[rs].minn+=t2[id].tag;
		t2[id].tag=0;
	}
}
void add2(int id,int l,int r){
	if(t2[id].l>r||t2[id].r<l)return;
	if(t2[id].l>=l&&t2[id].r<=r){
		t2[id].tag++;
		t2[id].minn++;
		return;
	}
	pushdown(id);
	add2(ls,l,r);
	add2(rs,l,r);
	t2[id].minn=min(t2[ls].minn,t2[rs].minn);
}
void erase2(int id,int l,int r){
	if(t2[id].l>r||t2[id].r<l)return;
	if(t2[id].l>=l&&t2[id].r<=r){
		t2[id].tag--;
		t2[id].minn--;
		return;
	}
	pushdown(id);
	erase2(ls,l,r);
	erase2(rs,l,r);
	t2[id].minn=min(t2[ls].minn,t2[rs].minn);
}
int querymin(int id,int l,int r){
	if(t2[id].l>r||t2[id].r<l)return 1e9;
	if(t2[id].l>=l&&t2[id].r<=r)return t2[id].minn;
	pushdown(id);
	return min(querymin(ls,l,r),querymin(rs,l,r));
}
inline int ask(){
	int mxa=(*s.rbegin()).first,mb=(*s.rbegin()).second;
	int pa=find(mxa),pb=find(mb);
	int c=querycnt(1,1,pa);
	if(mxa>=mb)c--;
	if(c==n-1)return c;
	if(mxa<mb)return c;
	int ak=querymx(1,pa+1,siz);
	if(ak>=mb)return c+1;
	if(!querymin(1,find(ak)+1,pb))return c;
	else return c+1;
}
int main(){
	//freopen("3.in","r",stdin);
	//freopen("3.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0); 
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i]>>b[i],s.insert({a[i],b[i]}),l.emplace_back(a[i]),l.emplace_back(b[i]);
	for(int i=1;i<=q;i++){
		cin>>qs[i].id>>qs[i].a>>qs[i].b;
		l.emplace_back(qs[i].a);
		l.emplace_back(qs[i].b);
	}
	sort(l.begin(),l.end());
	l.erase(unique(l.begin(),l.end()),l.end());
	siz=l.size();
	for(int i=1;i<=n;i++)ap[i]=find(a[i]),bp[i]=find(b[i]),lsts[bp[i]].insert(a[i]);
	build(1,1,siz);
	build2(1,1,siz);
	for(int i=1;i<=n;i++){
		if(a[i]>b[i])add2(1,bp[i]+1,ap[i]);
	}
	cout<<n-ask()<<'\n';
	for(int i=1;i<=q;i++){
		int id=qs[i].id,x=qs[i].a,y=qs[i].b;
		erase(1,bp[id],a[id]);
		if(a[id]>b[id])erase2(1,bp[id]+1,ap[id]);
		s.erase(s.lower_bound({a[id],b[id]}));
		a[id]=x,b[id]=y,ap[id]=find(x),bp[id]=find(y);
		add(1,bp[id],x);
		if(x>y)add2(1,bp[id]+1,ap[id]);
		s.insert({x,y});
		cout<<n-ask()<<'\n';
	}
}
```

**端午快乐！！**
