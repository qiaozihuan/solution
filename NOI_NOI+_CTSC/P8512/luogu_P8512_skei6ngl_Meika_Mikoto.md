[戳](https://www.luogu.com.cn/article/skei6ngl)

# Solution

题目涉及区间推平操作和求和操作，且区间操作是独立的。因此我们考虑珂朵莉树和离线处理。

区间推平为珂朵莉树基本操作，不会珂朵莉树的右转 [珂朵莉树简介](https://www.luogu.com.cn/article/9hnol0ou)。

会珂朵莉树的大佬请跳过。

### part $1$ 节点定义

```cpp
struct node{
	long long l,r;
	mutable long long val;
	node(ll l,ll r=-1,ll val=0):l(l),r(r),val(val){}
	friend bool operator<(node x,node y){
		return x.l<y.l;
	}
};
```

对于每个颜色块，定义其左端点 $l$ 与右端点 $r$，和块的颜色 $val$。

`mutable` 是 `const` 的反义词，若变量被 `mutable` 修饰的话，则可以修改。我们把节点丢入一个 `set` 后按左端点排序。

如下图序列：![](https://cdn.luogu.com.cn/upload/image_hosting/k0yised6.png?x-oss-process=image/resize,m_lfit,h_1700,w_2250)

经过处理后变为：

![](https://cdn.luogu.com.cn/upload/image_hosting/bynx5iog.png?x-oss-process=image/resize,m_lfit,h_1700,w_2250)

### part $2$ split 操作

随着推平操作的进行，有一些位置被合并到了一个结构体里面，但是也有可能一个结构体要被拆开，其中的一部分要被改变值。

`split` 操作就是干这个用的，参数是一个位置 $pos$，以 $pos$ 去做切割，找到一个包含 $pos$ 的区间，把它分成 $[l,pos-1]$,$[pos,r]$ 两半。当然，如果 $pos$ 本身就是一个区间的开头，就不用切割了，直接返回这个区间。

```cpp
set<node>::iterator split(int pos){
	set<node>::iterator it=s.lower_bound(node(pos));
	if(it!=s.end()&&it->l==pos){
		return it;
	}
	it--;
	if(it->r<pos){
		return s.end();
	}
	long long l=it->l;
	long long r=it->r;
	long long val=it->val;
	s.erase(it);
	s.insert(node(l,pos-1,val));
	return s.insert(node(pos,r,val)).first;
}
```

那么我们按照 $pos$ 创建一个结构体，然后用库函数 `lower_bound` 去查询，就找到了 $it$ 这个位置。

- 第一种情况是，我们正好找到了一个以 $pos$ 开头的区间，直接返回这个区间的迭代器 $it$。

- 第二种情况是，我们找到的这个区间是正好比包含 $pos$ 的区间大一点点的，或者 $pos$ 太大了，超过了最后一个区间的右端点。不管怎样先把 $it$ 往前挪一个格，然后这时候看看 $it$ 的右端点，如果比 $pos$ 小，说明是 $pos$ 太大了，就直接返回 $s$ 的 `end()` 迭代器。

- 否则的话，现在 $it$ 就是应该包含了 $pos$ 的那个区间。这时候，我们要把它一分为二，把原来的那个区间删掉，然后插入两个新区间，分别是 $[l,pos-1]$ 和 $[pos,r]$。

`insert` 函数是有返回值的，它返回的是一个 `pair`，`pair` 的第一个字段正好是新插入的那个结构体的位置的迭代器，所以 `return pair.first` 即可。

### part $3$ assign 操作

`assign` 即为区间推平赋值操作，与 `split` 相反。将要推平重构的区间从 `set` 中删除后将新的区间丢入 `set` 中。

![](https://cdn.luogu.com.cn/upload/image_hosting/n53foa33.png?x-oss-process=image/resize,m_lfit,h_1700,w_2250)

如图，若我们想将区间 $[2,8]$ 赋值为 $666$ 或别的数，先将区间 $[1,2]$ 与 $[8,10]$ 拆开，在将 `node(2,8,666)` 丢入 `set` 中，把 $[2,8]$ 之间的的所有结构体都从 `set` 里面删掉，再重新插入一个 $[2,8]$ 区间。删除某个范围内的元素使用用 `set` 的 `erase` 函数。

```cpp
void assign(ll l,ll r,ll x){
	set<node>::iterator itr=split(r+1),itl=split(l);
	s.erase(itl,itr);
	s.insert(node(l,r,x));
}
```

回到本题，考虑维护时间戳。每次操作就是在对应的时间上单点修改，查询就是区间查询。使用常数小的树状数组。

珂朵莉树原来维护的是三元组 $(l,r,val)$，在本题要添加时间戳，维护四元组 $(l,r,t,val)$。每次 `assign` 操作把每个颜色修改时间等信息在树状数组上修改。

```cpp
void assign(ll l,ll r,ll t,ll x){
	set<node>::iterator itr=split(r+1),itl=split(l);
	for(set<node>::iterator it=itl;it!=itr;++it){
		update(it->t,-(it->r-it->l+1)*it->val);
	}
	s.erase(itl,itr);
	s.insert(node(l,r,t,x));
	update(t,(r-l+1)*x);
}
```
询问时离线用树状数组维护区间和，从左往右扫一遍即可。
```cpp
for(int i=1;i<=n;i++){
    assign(upd[i].l,upd[i].r,i,upd[i].x);
    for(auto j:vec[i]){
        ans[j.id]=query(i)-query(j.l-1);
    }
}
```
# Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define int long long
inline long long read(){
	long long x=0;
	short f=1;
	char c=getchar();
	while(c>57||c<48){
		if(c==45) f=-1;
		c=getchar();
	}
	while(c<58&&c>47){
		x=(x<<1)+(x<<3)+(c^48);
		c=getchar();
	}
	return x*f;
}
inline void write(long long x){
	if(x<0ll) putchar(45),x=~x+1;
	if(x>9ll) write(x/10);
	putchar(x%10|48);
}
const int mod=1e9+7;
int n,m,q;
struct node{
	long long l,r,t;
	mutable long long val;
	node(ll l,ll r=0,ll t=0,ll val=0):l(l),r(r),t(t),val(val){}
	friend bool operator<(node x,node y){
		return x.l<y.l;
	}
};
ll tree[1000001];
int lowbit(int x){
	return x&(-x);
}
void update(int x,int d){
	if(x<=0){
		return;
	}
	while(x<=n){
		tree[x]+=d;
		x+=lowbit(x);
	}
}
int query(int x){
	int res=0;
	while(x){
		res+=tree[x];
		x-=lowbit(x);
	}
	return res;
}
set<node> s;
set<node>::iterator split(int pos){
	set<node>::iterator it=s.lower_bound(node(pos));
	if(it!=s.end()&&it->l==pos){
		return it;
	}
	it--;
	if(it->r<pos){
		return s.end();
	}
	long long l=it->l;
	long long r=it->r;
	long long t=it->t;
	long long val=it->val;
	s.erase(it);
	s.insert(node(l,pos-1,t,val));
	return s.insert(node(pos,r,t,val)).first;
}
void assign(ll l,ll r,ll t,ll x){
	set<node>::iterator itr=split(r+1),itl=split(l);
	for(set<node>::iterator it=itl;it!=itr;++it){
		update(it->t,-(it->r-it->l+1)*it->val);
	}
	s.erase(itl,itr);
	s.insert(node(l,r,t,x));
	update(t,(r-l+1)*x);
}
struct qquery{
	int l,id;
};
struct updated{
	int l,r,x;
}upd[500001];
vector<qquery> vec[500001];
int ans[500001];
signed main(){
	n=read();
	m=read();
	q=read();
	s.insert(node(1,m,0,0));
	for(int i=1;i<=n;i++){
		upd[i].l=read();
		upd[i].r=read();
		upd[i].x=read();
	}
	for(int i=1;i<=q;i++){
		int l=read();
		int r=read();
		vec[r].push_back({l,i});
	}
	for(int i=1;i<=n;i++){
		assign(upd[i].l,upd[i].r,i,upd[i].x);
		for(auto j:vec[i]){
			ans[j.id]=query(i)-query(j.l-1);
		}
	}
	for(int i=1;i<=q;i++){
		write(ans[i]);
		printf("\n");
	}
	return 0;
}
```
