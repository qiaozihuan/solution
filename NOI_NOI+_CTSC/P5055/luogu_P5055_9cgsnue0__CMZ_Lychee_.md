注：这篇题解用于和我一样初学可持久化数据结构的人。
## 前置芝士
* [可持久化线段树](https://oi-wiki.org/ds/persistent-seg/)
* [FHQ Treap](https://oi-wiki.org/ds/treap/)
## 思路
面对这样一道题，看到~~标题~~插入删除、反转区间、区间查询这些操作，再加上强制在线的限制，我们想到了一个非常熟悉的高级数据结构——**平衡树**。

接着，我们看到在平衡树板子的基础上加入了一个“版本”，于是，我们不由地联想到一位老朋友——**可持久化线段树**。

但是线段树实现起插入删除反转操作也太麻烦了吧！能不能把平衡树也持久化呢？

于是，我们结合线段树复制节点的想法，**可持久化平衡树** 就这么诞生了。

---
那么可持久化平衡树该用有旋平衡树还是 FHQ 平衡树呢？由于有旋平衡树需要时刻记录父亲节点，而旋转会破坏它；而 FHQ 只需要不断的分解与合并，每次只需要把我们需要的那段区间截取出来就行了，况且还需要处理区间反转，果断选择 FHQ（好吧虽然它的代码对于我来说又臭又长）。

确定下来可持久化平衡树是哪一种平衡树之后（Splay：我呢？），我们就可以开始酷酷写代码了。

---
正常的 FHQ Treap 的 pushup 是这样的，和~~不正常的~~可持久化平衡树相同。
```cpp
inline void pushup(int i){
    tree[i].sz=tree[tree[i].lson].sz+tree[tree[i].rson].sz+1;//左子树大小+右子树大小+自己这个点=自己这棵子树的大小
    tree[i].sum=tree[tree[i].lson].sum+tree[tree[i].rson].sum+tree[i].val;//左子树和+右子树和+自己这个点的值=自己这棵子树的子树和
}
```
然后，我们需要写一个新的函数 copynode，用于复制节点产生新的版本。
```cpp
inline int copynode(int i){
	tree[++cnt]=tree[i];//直接把整个节点复制过去，结构体优势区
	return cnt;
}
```
我们还需要要写一个下传懒标记的操作。
```cpp
inline void pushdown(int i){//线段树后遗症
	if(tree[i].laz){
		if(tree[i].lson)tree[i].lson=copynode(tree[i].lson);//重点！别忘了复制一份，不然交换的就成了原本版本的左儿子和右儿子了！
		if(tree[i].rson)tree[i].rson=copynode(tree[i].rson);
        //后面和普通 FHQ 相同
		swap(tree[i].lson,tree[i].rson);
		if(tree[i].lson)tree[tree[i].lson].laz^=1;
		if(tree[i].rson)tree[tree[i].rson].laz^=1;
		tree[i].laz=0;
	}
}
```

接着就是 FHQ 的核心——**分解（拆掉）** 和 **合并（粘贴）** 操作了，基本和普通 FHQ 一样，只是加入了新建版本操作。
```cpp
inline void split(int now,int size,int &x,int &y){
	if(!now){x=y=0;return;}
	now=copynode(now);//先复制一份
	pushdown(now);//在新的版本上 pushdown
	if(tree[tree[now].lson].sz+1>size){//这里判断条件这样写纯属个人习惯，但是请不要写错
		split(tree[now].lson,size,x,tree[now].lson);
        y=now;
	}else{
		split(tree[now].rson,size-tree[tree[now].lson].sz-1,tree[now].rson,y);
        x=now;
	}
	pushup(now);
}
inline int merge(int x,int y){
	if(!x||!y)return x+y;
    pushdown(x);pushdown(y);
	if(tree[x].p<tree[y].p){
        int r=copynode(x);//拷贝
		rs(r)=merge(rs(r),y);
		pushup(r);
		return r;
	}else{
        int r=copynode(y);
		ls(r)=merge(x,ls(r));
		pushup(r);
		return r;
	}
}
```

---
然后，我们依次拆解每一个操作。

操作一，插入节点，因为题目给定了一个位置，我们直接以该位置为分界线拆开，然后把目标放上，再粘上就行。
```cpp
inline void insert(int v,int val,int p){
	int x,y,z;
	x=y=z=0;
	split(rt[v],p,x,y);//从头到 p 给它拆下来
	z=newnode(val);//新建节点
	rt[++rt_cnt]=merge(merge(x,z),y);//给你粘回去，同时创建新版本
}
```
操作二，删除节点，因为题目还是给定了一个位置，所以我们直接把这个位置拿出来扔了，剩下的部分粘上就行。
```cpp
inline void dlt(int v,int p){
	int x,y,z;
	split(rt[v],p,x,z);//拆左半边
    split(x,p-1,x,y);//拆右半边
    rt[++rt_cnt]=merge(x,z);//合起来创建新版本
}
```
操作三，反转区间，因为题目还还是给定了一个区间，所以我们直接把这个区间给拿出来，打完了标记再放回去。
```cpp
inline void rev(int v,int l,int r){
	int xa,ya,xb,yb;
	xa=ya=xb=yb=0;
    split(rt[v],l-1,xa,ya);//拆了
    split(ya,r-l+1,xb,yb);//拆了
    tree[xb].laz^=1;//打标记
    rt[++rt_cnt]=merge(xa,merge(xb,yb));//合回去，创建新版本
}
```
操作四，查询区间，因为题目还还还是给定了一个区间，所以我们和反转一样把这个区间拿出来输出子树和然后放回去即可。
```cpp
void query(int v,int l,int r){
	int xa,ya,xb,yb;
	xa=ya=xb=yb=0;
    split(rt[v],l-1,xa,ya);//拆
    split(ya,r-l+1,xb,yb);
    lastans=sum(xb);//别忘了存这玩意儿
    cout<<lastans<<endl;
    rt[++rt_cnt]=merge(xa,merge(xb,yb));
}
```
## 完整代码
:::info[奇丑码风预警！]
```cpp
#include <bits/stdc++.h> 
using namespace std;
#define int long long//懒虫一枚
#define ls(x) tree[x].l
#define rs(x) tree[x].r
#define sz(x) tree[x].sz
#define laz(x) tree[x].rev
#define sum(x) tree[x].sum
const int maxn=2e5+5;
int n,rt[maxn],rt_cnt,cnt,lastans;
int v,op,p,x,l,r;
struct TREE{
	int l,r,v,p,sz,rev,sum;
}tree[maxn*100];//别开太小了，会 RE
inline void pushup(int i){
	sz(i)=sz(ls(i))+sz(rs(i))+1;
	sum(i)=sum(ls(i))+sum(rs(i))+tree[i].v;
}
inline int newnode(int v){//新建节点
	++cnt;
	ls(cnt)=rs(cnt)=laz(cnt)=0;
	tree[cnt].v=tree[cnt].sum=v;
	tree[cnt].p=rand();//rand 够用了
	sz(cnt)=1;
	return cnt;
}
inline int copynode(int i){
	tree[++cnt]=tree[i];
	return cnt;
}
inline void pushdown(int i){
	if(laz(i)){
		if(ls(i))ls(i)=copynode(ls(i));//一定要拷贝
		if(rs(i))rs(i)=copynode(rs(i));
		swap(ls(i),rs(i));
		if(ls(i))laz(ls(i))^=1;
		if(rs(i))laz(rs(i))^=1;
		laz(i)=0;
	}
}
inline void split(int now,int size,int &x,int &y){
	if(!now){x=y=0;return;}
	now=copynode(now);
	pushdown(now);
	if(sz(ls(now))+1>size){//别写成了 >=
		split(ls(now),size,x,ls(now));
        y=now;
	}else{
		split(rs(now),size-sz(ls(now))-1,rs(now),y);//别写成其他乱七八糟的东西了
        x=now;
	}
	pushup(now);
}
inline int merge(int x,int y){
	if(!x||!y)return x+y;
    pushdown(x);pushdown(y);
	if(tree[x].p<tree[y].p){//别写成了 <=
        int r=copynode(x);
		rs(r)=merge(rs(r),y);
		pushup(r);
		return r;
	}else{
        int r=copynode(y);
		ls(r)=merge(x,ls(r));
		pushup(r);//别忘了 pushup
		return r;
	}
}
inline void insert(int v,int val,int p){
	int x,y,z;
	x=y=z=0;
	split(rt[v],p,x,y);
	z=newnode(val);
	rt[++rt_cnt]=merge(merge(x,z),y);
}
inline void dlt(int v,int p){
	int x,y,z;
	split(rt[v],p,x,z);
    split(x,p-1,x,y);
    rt[++rt_cnt]=merge(x,z);
}
inline void rev(int v,int l,int r){
	int xa,ya,xb,yb;
	xa=ya=xb=yb=0;
    split(rt[v],l-1,xa,ya);
    split(ya,r-l+1,xb,yb);
    laz(xb)^=1;
    rt[++rt_cnt]=merge(xa,merge(xb,yb));
}
void query(int v,int l,int r){
	int xa,ya,xb,yb;
	xa=ya=xb=yb=0;
    split(rt[v],l-1,xa,ya);
    split(ya,r-l+1,xb,yb);
    lastans=sum(xb);//别忘了记录这玩意儿
    cout<<lastans<<endl;
    rt[++rt_cnt]=merge(xa,merge(xb,yb));
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	srand(time(NULL));//别忘了这个
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>v>>op;
		if(op==1){
			cin>>p>>x;
			p^=lastans;//别忘了解密
			x^=lastans;
			insert(v,x,p);
		}
		if(op==2){
			cin>>p;
			p^=lastans;
			dlt(v,p);
		}
		if(op==3){
			cin>>l>>r;
			l^=lastans;
			r^=lastans;
			rev(v,l,r);
		}
		if(op==4){
			cin>>l>>r;
			l^=lastans;
			r^=lastans;
			query(v,l,r);
		}
	}
	return 0;
}
```
:::
[我的提交记录](https://www.luogu.com.cn/record/list?pid=P5055&user=1420090)  
这道题细节还是很多的，大家可以看看我代码里的注释，都是我踩过的坑。
