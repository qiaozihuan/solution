# 题解：P3081 [USACO13MAR] Hill Walk G
## 思路
一眼模拟，难点在于每次下落会到哪里。发现一个突兀的条件**线段都没有任何交点**和**线段从左下到右上**所以说我们可以利用这些与李超线段树实现快速查找下落后的下一个线段。考虑按照线段最左端的 $x$ 坐标升序排序。我们用双指针将满足以下三点：

- 左端点比当前所在线段的右端点小的。
- 在当前线段右端点的地方比当前线段低。
- 右端点大于当前右端点。

满足以上条件的放入线段树。每次当前线段走完查询当前右端点位置最高的线段。

发现第一个条件的是否成立在当前排过序的线段上符合单调性。所以以它为指针条件。这个时候与其他条件不冲突，主要注意第三条，发现无论怎么讲所经过的线段右端点必然递增所以小于的以后都不会作为候选的线段。
## 实现细节
我们发现这样的线段树的 $x , y$ 都太大了无法用线段树直接存这么大的值域。所以考虑两种方法

- 直接使用离散化，初始就离散化最开始的所有线段左右端点的 $x$ 坐标。
- 使用动态开点。

第一个随便过但是第二个存在空间极限的问题。我们选择有挑战的第二个。我们必须实现时注意代码写法。控制空间。

## 复杂度
排序加李超线段树所以时间复杂度为 $O(n\log n+n\log^2 V)$ 。

李超线段树动态开点总共只有 $n$ 条线段所以是 $O(n\log^2 V)$ 。
感觉空间飞了，但是实际上很多都跑不满。
## 代码1
```cpp
#include<bits/stdc++.h>
using namespace std;
struct SS{
	int ls,rs,s;
}tr[6000005];//其实够了
struct SSS{
	int x,y,x_,y_;
}li[100005];//存储线段对于编号0代表没有
struct lichaoxianduanshu{
	int tot=0;
	/*
	double f(int id,int x){
		if(id==0)return -1000000000;
		return 1.0*(x-li[id].x)*(li[id].y-li[id].y_)/(li[id].x-li[id].x_)+li[id].y;
	}
	原本使用f的值比较改为int128相乘比较感觉稳一点  原式子作为参考 
  double也是可以的
	*/
	int pmax(int a,int b,int c){
		if(!a)return b;//无效
		if(!b)return a;//无效
		__int128 wa=(__int128)(c-li[a].x)*(li[a].y-li[a].y_)*(li[b].x-li[b].x_)+(__int128)li[a].y*(li[a].x-li[a].x_)*(li[b].x-li[b].x_);
		__int128 wb=(__int128)(c-li[b].x)*(li[b].y-li[b].y_)*(li[a].x-li[a].x_)+(__int128)li[b].y*(li[a].x-li[a].x_)*(li[b].x-li[b].x_);
		if(wa>wb)return a;
		return b;
	}
	/*
	p为线段树节点
	l为当前左端点
	r为当前右端点
	qlqr为查询区间
	id为用来更新的线段编号 
	*/ 
	int modify(int p,int l,int r,int ql,int qr,int id){ 
		if(r<ql||l>qr)return p;//无效 
		if(!p){//动态开 
			p=++tot;
		}
		int mid=(l+r)>>1;
		if(l>=ql&&r<=qr){//内层 
			if(tr[p].s==0){//下面没有了不需要更新完 
				tr[p].s=id;
				return p;
			}
			if(pmax(id,tr[p].s,mid)==id){//更新判断 
				swap(id,tr[p].s);
			}
			if(pmax(id,tr[p].s,l)==id){//左边更新 
				tr[p].ls=modify(tr[p].ls,l,mid,ql,qr,id);
			}
			if(pmax(id,tr[p].s,r)==id){//右边更新 
				tr[p].rs=modify(tr[p].rs,mid+1,r,ql,qr,id);
			}
			return p;
		}
		tr[p].ls=modify(tr[p].ls,l,mid,ql,qr,id);//向下 
		tr[p].rs=modify(tr[p].rs,mid+1,r,ql,qr,id);//向下 
		return p;
	}
	/*
	p为线段树节点
	l为当前左端点
	r为当前右端点
	x为查询点 
	*/
	int query(int p,int l,int r,int x){
		if(!p)return 0;//没有答案 
		if(l==r)return tr[p].s;
		int mid=(l+r)>>1;
		if(x<=mid)return pmax(tr[p].s,query(tr[p].ls,l,mid,x),x);
		return pmax(tr[p].s,query(tr[p].rs,mid+1,r,x),x);
	}
}t;
int n,p=1,cnt,root;
struct S{
	int a,b,c,d;
	bool flag;
	bool operator <(const S &x)const{//左端点排序 
		return a<x.a;
	}
}z[100005];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>z[i].a>>z[i].b>>z[i].c>>z[i].d;
		z[i].flag=(i==1);
		if(z[i].a>z[i].c)swap(z[i].a,z[i].c),swap(z[i].b,z[i].d);//取反判断 
	}
	sort(z+1,z+n+1);//排序 
	for(int i=1;i<=n;i++){
		if(z[i].flag)p=i;
		li[i]={z[i].a,z[i].b,z[i].c,z[i].d};//线段处理 
	}
	int nxt=p;
	while(1){
		while(nxt<=n&&z[nxt].a<=z[p].c){//双指针保证当前的nxt至少可以跟新p
			int i=nxt++;
			if(z[p].c<z[i].c&&t.pmax(i,p,z[p].c)==p)//保证线段有效且在下方 条件对应左右两个 
				root=t.modify(root,0,1000000000,z[i].a,z[i].c-1,i);//放入线段树 
		}
		p=t.query(root,0,1000000000,z[p].c);//查询掉在哪根线上 
		cnt++;//统计 
		if(p==0)break;//没找到掉入虚空 
	}
	cout<<cnt; 
	return 0;
}
```

## 其他代码
**接下来的部分是进阶的讲解，主要关于其他写法在特定版本的错误**

对于这个题目我们可能想过使用 `vector` 维护线段树。这个时候你或许写出了以下代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
struct SS{
	int ls,rs,s;
};
vector<SS> tr;
struct SSS{
	int x,y,x_,y_;
}li[100005];
struct lichaoxianduanshu{
	int tot=0;
	int pmax(int a,int b,int c){
		if(!a)return b;
		if(!b)return a;
		__int128 wa=(__int128)(c-li[a].x)*(li[a].y-li[a].y_)*(li[b].x-li[b].x_)+(__int128)li[a].y*(li[a].x-li[a].x_)*(li[b].x-li[b].x_);
		__int128 wb=(__int128)(c-li[b].x)*(li[b].y-li[b].y_)*(li[a].x-li[a].x_)+(__int128)li[b].y*(li[a].x-li[a].x_)*(li[b].x-li[b].x_);
		if(wa>wb)return a;
		return b;
	}
	int modify(int p,int l,int r,int ql,int qr,int id){
		if(r<ql||l>qr)return p;
		if(!p){
			tr.push_back({0,0,0});
			p=++tot;
		}
		int mid=(l+r)>>1;
		if(l>=ql&&r<=qr){
			if(tr[p].s==0){
				tr[p].s=id;
				return p;
			}
			if(pmax(id,tr[p].s,mid)==id){
				swap(id,tr[p].s);
			}
			if(pmax(id,tr[p].s,l)==id){
				tr[p].ls=modify(tr[p].ls,l,mid,ql,qr,id);
			}
			if(pmax(id,tr[p].s,r)==id){
				tr[p].rs=modify(tr[p].rs,mid+1,r,ql,qr,id);
			}
			return p;
		}
		tr[p].ls=modify(tr[p].ls,l,mid,ql,qr,id);
		tr[p].rs=modify(tr[p].rs,mid+1,r,ql,qr,id);
		return p;
	}
	int query(int p,int l,int r,int x){
		if(!p)return 0;
		if(l==r)return tr[p].s;
		int mid=(l+r)>>1;
		if(x<=mid)return pmax(tr[p].s,query(tr[p].ls,l,mid,x),x);
		return pmax(tr[p].s,query(tr[p].rs,mid+1,r,x),x);
	}
}t;
int n,p=1,cnt,root;
struct S{
	int a,b,c,d;
	bool flag;
	bool operator <(const S &x)const{
		return a<x.a;
	}
}z[100005];
int main(){
	tr.push_back({0,0,0});
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>z[i].a>>z[i].b>>z[i].c>>z[i].d;
		z[i].flag=(i==1);
		if(z[i].a>z[i].c)swap(z[i].a,z[i].c),swap(z[i].b,z[i].d);
	}
	sort(z+1,z+n+1);
	for(int i=1;i<=n;i++){
		if(z[i].flag)p=i;
		li[i]={z[i].a,z[i].b,z[i].c,z[i].d};
	}
	int nxt=p;
	while(1){
		while(nxt<=n&&z[nxt].a<=z[p].c){
			int i=nxt++;
			if(z[p].c<z[i].c&&t.pmax(i,p,z[p].c)==p)
				t.modify(root,0,1000000000,z[i].a,z[i].c-1,i);
		}
		p=t.query(root,0,1000000000,z[p].c);
		cnt++;
		if(p==0)break;
	}
	cout<<cnt;
	return 0;
}
```
我们几乎只改了存储，但是你会发现编译选择为 C++14 居然错了。

关键就在于这里：
```cpp
tr[p].ls=modify(tr[p].ls,l,mid,ql,qr,id);
tr[p].rs=modify(tr[p].rs,mid+1,r,ql,qr,id);
```
这里面调用了好几次，在 C++14 下有一个特性就是 **C++14 不规定赋值先算左边还是先算右边**，这个本身在大多数场景没有问题。但是我们在下一层递归里面有可能改变了 `vector` 的大小。所以对于存储可能会出现"搬家"具体的就是系统发现 `vector` 预先的内存不够必须新开一块内存然后搬过去。

合在一起我们发现在先算左边的情况下会出错，这个时候右边 `modify` 后进行了"搬家"导致了返回之后的 `tr[p]` 已经被搬走了储存之后没有了效果。所以答案就随机了，主要看系统怎么分地址和前后的先后运行。这样就会答案错误和运行错误。

对于 C++17 以上就有了规定**赋值时先算右边**所以就不会出错了。

然后该怎么解决，简单的就是预先给 `vector` 空间，或者是这么写：
```cpp
int rt=modify(tr[p].ls,l,mid,ql,qr,id);
tr[p].ls=rt;
rt=modify(tr[p].rs,mid+1,r,ql,qr,id);
tr[p].rs=rt;
```
这样就可以保证左边的不会被"搬家"搬到其他地方。这样就可以在 C++14 使用这个 `vector` 写法。
## 最终代码
```cpp
#include<bits/stdc++.h>
using namespace std;
struct SS{
	int ls,rs,s;
};
vector<SS> tr;
struct SSS{
	int x,y,x_,y_;
}li[100005];
struct lichaoxianduanshu{
	int tot=0;
	int pmax(int a,int b,int c){
		if(!a)return b;
		if(!b)return a;
		__int128 wa=(__int128)(c-li[a].x)*(li[a].y-li[a].y_)*(li[b].x-li[b].x_)+(__int128)li[a].y*(li[a].x-li[a].x_)*(li[b].x-li[b].x_);
		__int128 wb=(__int128)(c-li[b].x)*(li[b].y-li[b].y_)*(li[a].x-li[a].x_)+(__int128)li[b].y*(li[a].x-li[a].x_)*(li[b].x-li[b].x_);
		if(wa>wb)return a;
		return b;
	}
	int modify(int p,int l,int r,int ql,int qr,int id){
		if(r<ql||l>qr)return p;
		if(!p){
			tr.push_back({0,0,0});
			p=++tot;
		}
		int mid=(l+r)>>1;
		if(l>=ql&&r<=qr){
			if(tr[p].s==0){
				tr[p].s=id;
				return p;
			}
			if(pmax(id,tr[p].s,mid)==id){
				swap(id,tr[p].s);
			}
			if(pmax(id,tr[p].s,l)==id){
				int rt=modify(tr[p].ls,l,mid,ql,qr,id);//防止搬家
				tr[p].ls=rt;
			}
			if(pmax(id,tr[p].s,r)==id){
				int rt=modify(tr[p].rs,mid+1,r,ql,qr,id);//防止搬家
				tr[p].rs=rt;
			}
			return p;
		}
		int rt=modify(tr[p].ls,l,mid,ql,qr,id);//防止搬家
		tr[p].ls=rt;
		rt=modify(tr[p].rs,mid+1,r,ql,qr,id);//防止搬家
		tr[p].rs=rt;
		return p;
	}
	int query(int p,int l,int r,int x){
		if(!p)return 0;
		if(l==r)return tr[p].s;
		int mid=(l+r)>>1;
		if(x<=mid)return pmax(tr[p].s,query(tr[p].ls,l,mid,x),x);
		return pmax(tr[p].s,query(tr[p].rs,mid+1,r,x),x);
	}
}t;
int n,p=1,cnt,root;
struct S{
	int a,b,c,d;
	bool flag;
	bool operator <(const S &x)const{
		return a<x.a;
	}
}z[100005];
int main(){
	tr.push_back({0,0,0});
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>z[i].a>>z[i].b>>z[i].c>>z[i].d;
		z[i].flag=(i==1);
		if(z[i].a>z[i].c)swap(z[i].a,z[i].c),swap(z[i].b,z[i].d);
	}
	sort(z+1,z+n+1);
	for(int i=1;i<=n;i++){
		if(z[i].flag)p=i;
		li[i]={z[i].a,z[i].b,z[i].c,z[i].d};
	}
	int nxt=p;
	while(1){
		while(nxt<=n&&z[nxt].a<=z[p].c){
			int i=nxt++;
			if(z[p].c<z[i].c&&t.pmax(i,p,z[p].c)==p)
				root=t.modify(root,0,1000000000,z[i].a,z[i].c-1,i);
		}
		p=t.query(root,0,1000000000,z[p].c);
		cnt++;
		if(p==0)break;
	}
	cout<<cnt;
	return 0;
}
```
## 总结
这个东西感觉只是学到了一个冷知识，但是在很多比赛都是 C++14 关键的时候这个知识可以救命。
