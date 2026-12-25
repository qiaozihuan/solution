[传送门](https://www.luogu.com.cn/problem/P6707)

~~随机跳题，居然有一个野生的没人写题解的平衡树板子，捡大漏了。~~

来一篇不用指针的 FHQ Treap 的题解。

题目总共有四个操作，分别是插入，区间求和，区间推平，区间加等差数列。

#### 1. 插入

直接将平衡树**按大小**分裂即可。再把要插入的数放中间，最后合并一下就行。

```cpp
void Split(int p,int xx,int &L,int &R){
	if(!p){L=R=0;return;}
	pushdown(p);
	if(size[ls[p]]+1<=xx){L=p,Split(rs[p],xx-size[ls[p]]-1,rs[p],R);}
	else{R=p,Split(ls[p],xx,L,ls[p]);}
	pushup(p);
}
int Merge(int X,int Y){
	if(!X||!Y)return X|Y;
	pushdown(X);pushdown(Y);
	if(val[X]<=val[Y]){rs[X]=Merge(rs[X],Y);pushup(X);return X;}
	else{ls[Y]=Merge(X,ls[Y]);pushup(Y);return Y;}
}
void Insert(int inx,int xx){
	Split(root,inx-1,A,B);
	root=Merge(Merge(A,New(xx)),B);
}
```

#### 2. 区间求和

也是比较简单的。

我们在平衡树上维护子树权值和。查询的时候将区间对应的子树分裂出来，将树根的权值和输出即可。

```cpp
long long SumRange(int L,int R){
	Split(root,L-1,A,T);
	Split(T,R-L+1,T,B);
	long long ret=sum[T];//sum:子树权值和。 
	root=Merge(A,Merge(T,B));
	return ret;
}
```

#### 3. 推平和区间加等差数列

像 [P1253](https://www.luogu.com.cn/problem/P1253) 一样，推平标记下来时清空所有加标记和以前的推平标记，加标记下来时和推平标记共存，表示先推平再加。

比较重要的是这里的区间加等差数列怎么搞。

我们用“首项”和“公差”两个量来描述一个等差数列。

在代码里，我们用 `addv1`，`addv2` 分别表示首项和公差。

先看怎么打上标记。区间推平不用管。对于原来的加标记，直接让首项和公差对应相加即可。

像这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/p924npbg.png)

下面是给结点打上标记的代码：

```cpp
void AddSet(int p,long long xx){
	//任何懒标记，终将入口即化
	dat[p]=xx;setv[p]=xx;sum[p]=(long long)size[p]*xx;
	assert(sum[p]>=0);
	addv1[p]=addv2[p]=0;
}
void AddAdd(int p,long long from,long long dx){
	long long inxp=size[ls[p]]+1;
	dat[p]+=from+(inxp-1)*dx;
	//不需要维护setv
	long end=from+1LL*(size[p]-1)*dx;
	sum[p]+=((from+end)*(long long)size[p])>>1;
	assert(sum[p]>=0);
	//重要的地方：两个等差数列的混合 
	addv1[p]+=from;addv2[p]+=dx;
}
```

然后是标记的下传。推平的标记不重要，重要的是等差数列标记的下传。

假设我们以 $inx$ 为中点将等差数列裂成两半。左边的首项和公差都不变。右边的公差也不变。只有右边的首项变了。

变成多少了？变成了 $\text{首项}+\text{公差} \times (\text{左边的序列的项数}+1)$。

为什么要加一？因为中间还有一个中点 $inx$。

下面是下传标记的代码。

```cpp
void pushdown(int p){
	if(setv[p]!=-1){
		AddSet(ls[p],setv[p]);AddSet(rs[p],setv[p]);
		setv[p]=-1;
	}
	if(addv2[p]!=0){
		AddAdd(ls[p],addv1[p],addv2[p]);
		AddAdd(rs[p],addv1[p]+addv2[p]*(long long)(size[ls[p]]+1),addv2[p]);
		addv1[p]=addv2[p]=0;
	}
}
```

#### 4. 一些细节

+ 注意要随地大小 long long。

+ 空间要开双倍，因为除了原来的数以外还要插入很多数。

下面是[ AC ](https://www.luogu.com.cn/record/155846903)代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef int LL;
const int maxn=1e5+7;
int N,Q;
int ls[maxn<<1],rs[maxn<<1];
long long size[maxn<<1],val[maxn<<1],tot;
long long addv1[maxn<<1],addv2[maxn<<1],sum[maxn<<1],dat[maxn<<1],setv[maxn<<1];//首项，公差。 
//dat,setv,sum,addv1,addv2 
int root,A,B,T;
int New(int xx){
	size[++tot]=1;val[tot]=rand();
	dat[tot]=xx;sum[tot]=xx;
	addv1[tot]=addv2[tot]=0;setv[tot]=-1;
	return tot;
}
void pushup(int p){
	sum[0]=size[0]=0;
	sum[p]=sum[ls[p]]+sum[rs[p]]+dat[p];
	size[p]=size[ls[p]]+size[rs[p]]+1;
}
void AddSet(int p,long long xx){
	//任何懒标记，终将入口即化
	dat[p]=xx;setv[p]=xx;sum[p]=(long long)size[p]*xx;
	assert(sum[p]>=0);
	addv1[p]=addv2[p]=0;
}
void AddAdd(int p,long long from,long long dx){
	long long inxp=size[ls[p]]+1;
	dat[p]+=from+(inxp-1)*dx;
	//不需要维护setv
	long end=from+1LL*(size[p]-1)*dx;
	sum[p]+=((from+end)*(long long)size[p])>>1;
	assert(sum[p]>=0);
	//重要的地方：两个等差数列的混合 
	addv1[p]+=from;addv2[p]+=dx;
}
void pushdown(int p){
	if(setv[p]!=-1){
		AddSet(ls[p],setv[p]);AddSet(rs[p],setv[p]);
		setv[p]=-1;
	}
	if(addv2[p]!=0){
		AddAdd(ls[p],addv1[p],addv2[p]);
		AddAdd(rs[p],addv1[p]+addv2[p]*(long long)(size[ls[p]]+1),addv2[p]);
		addv1[p]=addv2[p]=0;
	}
}
void Split(int p,int xx,int &L,int &R){
	if(!p){L=R=0;return;}
	pushdown(p);
	if(size[ls[p]]+1<=xx){L=p,Split(rs[p],xx-size[ls[p]]-1,rs[p],R);}
	else{R=p,Split(ls[p],xx,L,ls[p]);}
	pushup(p);
}
int Merge(int X,int Y){
	if(!X||!Y)return X|Y;
	pushdown(X);pushdown(Y);
	if(val[X]<=val[Y]){rs[X]=Merge(rs[X],Y);pushup(X);return X;}
	else{ls[Y]=Merge(X,ls[Y]);pushup(Y);return Y;}
}
void prt(LL p){if(!p)return;pushdown(p);prt(ls[p]);cout<<dat[p]<<' ';prt(rs[p]);}
void Insert(int inx,int xx){
	Split(root,inx-1,A,B);
	root=Merge(Merge(A,New(xx)),B);
}
void InsertEnd(int xx){root=Merge(root,New(xx));}
void SetRange(int L,int R,int xx){
	Split(root,L-1,A,T);
	Split(T,R-L+1,T,B);
	AddSet(T,xx);
	root=Merge(A,Merge(T,B));
}
void AddRange(int L,int R,long long xx){
	Split(root,L-1,A,T);
	Split(T,R-L+1,T,B);
	AddAdd(T,xx,xx);
	root=Merge(A,Merge(T,B));
}
long long SumRange(int L,int R){
	Split(root,L-1,A,T);
	Split(T,R-L+1,T,B);
	long long ret=sum[T];//sum:子树权值和。 
	root=Merge(A,Merge(T,B));
	return ret;
}
void TEST(){
	//DeBug 
}
int main(){
	srand(time(0));
	//TEST();
	scanf("%d %d",&N,&Q);
	for(int i=1;i<=N;i++){int t;scanf("%d",&t);InsertEnd(t);}
	while(Q--){
		int op,a,b,c;
		scanf("%d %d %d",&op,&a,&b);
		if(op==1){
			scanf("%d",&c);
			SetRange(a,b,c);
		}else if(op==2){
			scanf("%d",&c);
			AddRange(a,b,c);
		}else if(op==3){
			Insert(a,b);
		}else if(op==4){
			long long ret=SumRange(a,b);
			assert(ret>=0);
			printf("%lld\n",ret);
		}
	}
	return 0;
}
```
