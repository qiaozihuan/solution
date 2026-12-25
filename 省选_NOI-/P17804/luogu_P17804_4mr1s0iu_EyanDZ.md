[P17804 [ICPC 2019 Nanchang R] 9102 - 洛谷](https://www.luogu.com.cn/problem/P17804)

这类“基于某个版本继承”的题目，只要不要求强制在线，我们就可以把这道题拆成两部分：①可“删除”并查集；②时光树。

## 1.可“删除”并查集

我们先解决这道问题的“弱化版”：没有 $k$，**每个操作都基于上一次操作的结果**。

但是直接做这道题仍然有点没头绪，并查集不好直接维护，所以可以解决一个更加弱化的版本：

+ 没有操作 $3$.

注意到操作 $1$、操作 $4$、操作 $5$，都是常规并查集可做的任务；而操作 $2$ 看似并查集不能直接维护，实则也可以维护：

+ 在 $a$ 被删除的时候，设置 `del[a]=1`；
+ 同时给 $a$ 原来所在的集合的 `siz` 减去 $1$。

> 你可能会问，如果 $a$ 就是它所在集合的“代表元素”/“祖宗节点”（即 `getf` 函数的结果），直接删掉，要不要**换成集合里的另外元素**？其实没有必要。我判断一个节点 $x$ 是否被删除直接判断 `del[x]` 就行了，我集合的大小只需要取 `siz[getf(x)]` 就行了，因此，我**不需要**在意这个集合的**代表元素是否被删除**。

至此，非持久化的操作 $1,2,4,5$ 全部解决。接下来来看操作 $3$ 怎么处理。

注意到，操作 $3$ 相当于做一次操作 $2$，再创建一个新的节点，再做一次操作 $1$。于是把流程写得更加具体一点：

+ 删除节点 $id[a]$（即进行操作 $2$）；
+ 新建节点（`++node_cnt`，以此为新节点的编号）
+ 把 $id[a]$ 直接映射到新节点，即设 $id[a]=node\_cnt$。
+ 然后再合并新节点和 $b$ 对应的节点。

此时你可能会问，咦，这里的 $id[a]$ 是什么？定义上，就是题目操作中家族编号 $a$ 所**映射**到的**实际并查集节点编号**。

因为操作 $3$ 的影响，所以从这里开始，你的前面的操作 $1,2,4,5$ 里面，涉及的家族编号 $a,b$，它们对应的并查集内节点编号就是 $id[a],id[b]$。初始化的时候 $id[x]=x$，但是就是因为操作 $3$，所以 $id[a]$ 有可能会不断变化。

那么我们就解决了操作 $3$。

至此，并查集在我们以上的操作下，支持了题目中两种“删除”方式。

## 2.时光树

我们解决了这个问题的非可持久化版本，原题目**又看似可持久化**，而题目**允许离线**。那么就使用“时光树”的套路。

显然，数据版本之间构成了一棵树，于是考虑用 DFS 遍历各个数据版本。

不需要可持久化数据结构。我们只需要保证这个并查集的操作**能撤回**就行了。

具体操作很简单，如下：

1. 保存还原数据池的还原点；
2. 直接执行当前节点 $x$ 对应的操作；
3. 继续 dfs 遍历进入 $x$ 的子节点；
4. 回溯，回溯之前还原这个数据池，直到 $x$ 对应的还原点。

这个操作 $1,4$ 看起来有点陌生，实际上我们不需要构思什么高深的回撤操作机制，只需要开个栈就可以存储所有的修改信息并且回撤。

如果你看懂了时光树，但是还对这一结构不够熟悉，可以用这一算法解决 [P3402](https://www.luogu.com.cn/problem/P3402)和[P3919](https://www.luogu.com.cn/problem/P3919) 再熟悉一下。

## 3.代码结构解释

解释写在注释里了。

```cpp
#include<bits/stdc++.h>
using namespace std;using I=int;using LL=long long;
const I N=1e6+10,MSIZE=2e7+10;
I n,m,hd[N],nx[N],ey[N],ec;
void conn(I x,I y){
	ey[++ec]=y;nx[ec]=hd[x];hd[x]=ec;}
struct opt{
	I oid,lastver,a,b,ans;
}op[N];//存操作
struct rbnum{
	I*pos,num;
}rb[MSIZE];
//这就是上述的“修改信息栈”，第一个为内存地址指针，第二个为内存数据
I rbcnt;
void rollback(I pos){
    //这里的 pos 就是我说的还原点
	for(;rbcnt>pos;--rbcnt)
		*(rb[rbcnt].pos)=rb[rbcnt].num;
}
//回滚操作，这里的 rbcnt 一直递减直到还原点
void chg(I*poi,I num){
	rb[++rbcnt]={poi,*poi};
    //记录原来的内存数据
	*poi=num;
	if(rbcnt>=MSIZE)
		assert(-1);
}
//相当于：修改信息栈插入一个新修改，不仅修改内存地址，也记录原来的内存数据
I fa[N*2],siz[N*2],nc,id[N*2];
void nwnd(I a){
	chg(id+a,++nc);
	chg(siz+nc,1);
	chg(fa+nc,nc);
}//我们现在不能随便直接赋值了，必须要用 chg 操作以方便回滚
I getf(I x){
	if(x==fa[x])return x;
	I res=getf(fa[x]);
	if(fa[x]!=res)
		chg(fa+x,res);//也是这样
	return res;
}
void mrg(I x,I y){
	if(!x||!y)return;
//	printf("mrg %d %d\n",x,y);
	x=getf(x);y=getf(y); 
	if(x==y)return;
    //这里没判断，自己 VP 时候 wa on #4 
	if(siz[x]<siz[y])swap(x,y);
    //可以直接交换，没问题的，因为 x 和 y 也可以
	chg(siz+x,siz[x]+siz[y]),
	chg(siz+y,0),
	chg(fa+y,x);
    //这里使用了按秩合并和路径压缩，不过稍微有点小问题，能看出来吗
}void del(I x){
	if(!x)return;
	x=getf(x);
	chg(siz+x,siz[x]-1);
	if(siz[x]<0)assert(-1);
    //操作2
}void process(I x){
	I opid=op[x].oid,a=op[x].a,b=op[x].b;
    //坑 1：a,b 是否被删除？
    //坑 2：a,b 是否在同一个连通块（即操作 3）
	if(opid==1&&((id[a]>0)&&(id[b]>0))){
		mrg(id[a],id[b]);
	}else if(opid==2&&id[a]){
		del(id[a]);
		chg(id+a,0);
        //实际上，我在做操作 2 的时候，不采用 del[id[a]]；
        //而是 id[a]=0 即可
	}else if(opid==3&&id[a]&&id[b]&&getf(id[a])!=getf(id[b])){
		del(id[a]);
		nwnd(a);
		mrg(id[a],id[b]);
	}else if(opid==4){
		if(!id[a]||!id[b])
			op[x].ans=0;
		else op[x].ans=(getf(id[a])==getf(id[b]))?1:0;
	}else if(opid==5){
		if(!id[a])op[x].ans=0;
		else op[x].ans=siz[getf(id[a])];
	}
}
void dfs(I x){
	I dcnt=rbcnt;
    //创建还原点
	if(x)process(x);
    //执行操作
	for(I i=hd[x];i;i=nx[i]){
		dfs(ey[i]);}
   	//遍历子节点
	rollback(dcnt);
    //操作还原与回滚
}
I main(){
	ios::sync_with_stdio(0);
	cin>>n>>m;nc=n;
	for(I i=1;i<=n;++i)
		fa[i]=i,siz[i]=1,id[i]=i;
	for(I i=1;i<=m;++i){
		cin>>op[i].oid>>op[i].lastver>>op[i].a;
		if(op[i].oid==1||op[i].oid==3||op[i].oid==4)
			cin>>op[i].b;
		conn(op[i].lastver,i);	}
	dfs(0);
	for(I i=1;i<=m;++i){
		if(op[i].oid==4){
            puts(op[i].ans?"Yes":"No");
		}else if(op[i].oid==5){
			if(op[i].ans<0)assert(-1);
			printf("%d\n",op[i].ans);
		}
	}
	return 0;
}
```
