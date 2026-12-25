## 题目含义

维护一个序列 $a$，支持以下操作：

- 操作 1，查询 $\max\{0,\text{区间最大值}-a_1\}$
- 操作 2，交换两个元素
- 操作 3，让一段区间加上一个等差数列

## 解题思路

先考虑在没有操作 2 是该如何写。假定所有操作都是全局操作，考虑哪些点可能成为最大值。

设此前所有操作 3 的 $t$ 值的和为 $T$，初始值为 $b_i$，当前值为 $a_i=b_i+T\times i$。

定义可能成为最大值的点 $a_i$ 为存在一个 $T$，使得 $\max_{j=1}^n a_j=a_i$。

考虑对于一个下标为 $l_2$ 的点，设下标小于 $l_2$ 的第一个可能成为最大值的点的下标为 $l_1$，下标大于 $l_2$ 的第一个第一个可能成为最大值的点的下标为 $l_3$。

$l_2$ 可能成为最大值的条件是存在一个 $T$ 使得 $a_{l_2}>a_{l_1}$ 且 $a_{l_2}>a_{l_3}$，即：
$$
\begin{cases}
b_{l_2}+T\times l_2>b_{l_1}+T\times l_1\\
b_{l_2}+T\times l_2>b_{l_3}+T\times l_3
\end{cases}
$$

$$
\begin{cases}
T>\frac{b_{l_1}-b_{l_2}}{l_2-l_1}\\
T<\frac{b_{l_3}-b_{l_2}}{l_2-l_3}
\end{cases}
$$

这个不等式组有解的充要条件是：

$$
\frac{b_{l_1}-b_{l_2}}{l_2-l_1}<\frac{b_{l_3}-b_{l_2}}{l_2-l_3}
$$

$$
\frac{b_{l_2}-b_{l_1}}{l_2-l_1}>\frac{b_{l_3}-b_{l_2}}{l_3-l_2}
$$

通过这个式子可以发现若将每序列中的每个点对应二维平面上坐标为 $(i,b_i)$ 的点，则可能成为最大值的点应当是一个上凸包，使用单调队列维护凸包即可。

考虑将这个操作扩展到区间，传统的数据结构难以维护，考虑分块。

对于一个块，有两个标记，$u,v$。$u$ 对应在覆盖这一块的操作 3 的 $t$ 值的和，$v$ 为一个偏移量，块内元素的实际值为 $a_i=b_i+u\times i+v$。

对于操作 3，被完全覆盖的块直接修改标记 $u$ 和 $v$，然后更新块内的单调队列即可。由于习惯，更新单调队列之一步放置操作 1 统计前。

对于没有被完全覆盖的块，我们会发现之前得到的性质都会被破坏，但由于不被完全覆盖的块数是 $O(1)$ 级别的，所以我们可以对这个块进行暴力重构，复杂度为 $O(\text{块长})$。

```cpp
void modify(int l,int r,int v){
	int bl=b[l],br=b[r];//b[i]为i所在的块
	if(q[bl].l!=l)bl++;
	if(q[br].r!=r)br--;
	if(bl>br&&b[l]==b[r]){
		q[b[l]].init();
		for(int i=l;i<=r;i++)a[i]+=v*(i-l+1);
		q[b[l]].build();
		return;
	}
	q[b[l]].init();//放下标记
	for(int i=l;b[i]!=bl;i++)a[i]+=v*(i-l+1);
	q[b[l]].build();//重新处理上凸包
	q[b[r]].init();
	for(int i=r;b[i]!=br;i--)a[i]+=v*(i-l+1);
	q[b[r]].build();
	for(int i=bl;i<=br;i++)q[i].k+=v,q[i].b+=(1-l)*v;//k对应u，b对应v
	return;
}
```

操作 2 与操作 3 没有被完全覆盖的块的处理方法相同，交换后暴力重构两个点所在的块即可。

```cpp
void Swap(int l,int r){
	int bl=b[l],br=b[r];
	if(bl==br){
		q[bl].init();
		swap(a[l],a[r]);
		q[bl].build();
		return;
	}
	q[bl].init(),q[br].init();
	swap(a[l],a[r]);
	q[bl].build(),q[br].build();
	return;
}
```

操作 1 与操作 3 类似，被完全覆盖的块直接统计答案，不被完全覆盖的块暴力统计答案。

```cpp
int getMax(int l,int r){
	int bl=b[l],br=b[r],ans=Ins;
	if(q[bl].l!=l)bl++;
	if(q[br].r!=r)br--;
	if(bl>br&&b[l]==b[r]){
		for(int i=l;i<=r;i++)ans=max(ans,a[i]+i*q[b[i]].k+q[b[i]].b);
		return ans;
	}
	for(int i=l;b[i]!=bl;i++)ans=max(ans,a[i]+i*q[b[i]].k+q[b[i]].b);
	for(int i=r;b[i]!=br;i--)ans=max(ans,a[i]+i*q[b[i]].k+q[b[i]].b);
	for(int i=bl;i<=br;i++)ans=max(ans,q[i].getMax());//q[i].getMax()调用同时更新单调队列
	return ans;
}
```

可以通过势能分析法，得到总复杂度为 $O(n+m(\text{块长}+\text{块数}))$，当块长取 $\sqrt n$ 时总复杂度为 $O(n+m\sqrt n)$ 最优。

## AC 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 100000
#define M 1000
#define Inf (1ll*INT_MAX*N)
#define Ins (1ll*INT_MIN*N)
using namespace std;
double const eps=1e-12;
int n,m,a[N+5],b[N+5],block,opt,ux,uy,uz;
struct Blcok{
	struct Node{int x,y;};
	int top,tip,b,k,l,r;
	Node sta[M+5];
	double calc(Node x,Node y){return (x.y-y.y)*1.0/(x.x-y.x);}
	void modify(Node x){
		while(top>1&&calc(x,sta[top])-calc(sta[top],sta[top-1])>=eps)top--;
		tip=min(top,tip),sta[++top]=x;
		return;
	}
	Node query(){
		while(tip<top&&calc(sta[tip],sta[tip+1])+k>=eps)tip++;
		return sta[tip];
	}
	void init(){
		for(int i=l;i<=r;i++)a[i]+=i*k+b;
		b=k=0,top=tip=1,sta[1]={l-1,0};
		return;
	}
	void build(){
		for(int i=l;i<=r;i++)modify({i,a[i]});
		return;
	}
	int getMax(){return query().y+query().x*k+b;}
}q[M+5];
int read(){
	int f=1,g=0;
	char ch=getchar();
	while(ch<'0'||ch>'9'){
		if(ch=='-')f=-1;
		ch=getchar();
	}
	while('0'<=ch&&ch<='9'){
		g=g*10+ch-'0';
		ch=getchar();
	}
	return f*g;
}
void print(int x){
	if(x<0){
		putchar('-');
		x*=-1;
	}
	if(x>9)print(x/10);
	putchar(x%10+'0');
	return;
}
int getMax(int l,int r){
	int bl=b[l],br=b[r],ans=Ins;
	if(q[bl].l!=l)bl++;
	if(q[br].r!=r)br--;
	if(bl>br&&b[l]==b[r]){
		for(int i=l;i<=r;i++)ans=max(ans,a[i]+i*q[b[i]].k+q[b[i]].b);
		return ans;
	}
	for(int i=l;b[i]!=bl;i++)ans=max(ans,a[i]+i*q[b[i]].k+q[b[i]].b);
	for(int i=r;b[i]!=br;i--)ans=max(ans,a[i]+i*q[b[i]].k+q[b[i]].b);
	for(int i=bl;i<=br;i++)ans=max(ans,q[i].getMax());
	return ans;
}
void modify(int l,int r,int v){
	int bl=b[l],br=b[r];
	if(q[bl].l!=l)bl++;
	if(q[br].r!=r)br--;
	if(bl>br&&b[l]==b[r]){
		q[b[l]].init();
		for(int i=l;i<=r;i++)a[i]+=v*(i-l+1);
		q[b[l]].build();
		return;
	}
	q[b[l]].init();
	for(int i=l;b[i]!=bl;i++)a[i]+=v*(i-l+1);
	q[b[l]].build();
	q[b[r]].init();
	for(int i=r;b[i]!=br;i--)a[i]+=v*(i-l+1);
	q[b[r]].build();
	for(int i=bl;i<=br;i++)q[i].k+=v,q[i].b+=(1-l)*v;
	return;
}
void Swap(int l,int r){
	int bl=b[l],br=b[r];
	if(bl==br){
		q[bl].init();
		swap(a[l],a[r]);
		q[bl].build();
		return;
	}
	q[bl].init(),q[br].init();
	swap(a[l],a[r]);
	q[bl].build(),q[br].build();
	return;
}
main(){
	n=read(),m=read(),block=ceil(sqrt(n));
	for(int i=1;i<=n;i++)a[i]=read(),b[i]=(i-1)/block+1;
	for(int i=1;i<=(n-1)/block+1;i++){
		q[i].k=q[i].b=0,q[i].l=(i-1)*block+1,q[i].r=min(n,i*block);
		q[i].init();
        q[i].build();
	}
	for(int i=1;i<=m;i++){
		opt=read();
		if(opt==1){
			ux=read(),uy=read();
			print(max(0ll,getMax(ux,uy)-(a[1]+q[b[1]].k*1+q[b[1]].b))),putchar('\n');
		}
		else if(opt==2){
			ux=read(),uy=read();
			Swap(ux,uy);
		}
		else if(opt==3){
			ux=read(),uy=read(),uz=read();
			modify(ux,uy,uz);
		}
	}
	return 0;
}
```
