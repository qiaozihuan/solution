# P11831 [省选联考 2025] 追忆 题解

----------------

[题目传送门](https://www.luogu.com.cn/problem/P11831)。

**本篇题解代码删缺省原后百行以内，压行少，带注释，思路清晰好想，有多种版本的代码。**

update on 2025-03-05：修改了之前不正确的时间复杂度计算，并且对应地修改了块长，使其理论上最优。感谢 [_determination_](https://www.luogu.com.cn/user/530468) 大佬。

话说我从来没有想过 bitset 能成为正解，一般来讲它都是用来乱搞的。

> 我常常追忆过去。

-----------------

## 题意

请略去题目背景，然后看题目描述，非常简洁，我就不概括了。

-----------------

## 思路

借鉴了[这篇题解](https://www.luogu.com.cn/article/zp7kytuw)的思路，但略有不同。如侵权请联系删除相关表述。

-----------------

### $\texttt{step 1:init}$

首先我们要知道题目给的是 DAG，我考场的时候就没看到，还像奶龙一样傻乎乎地缩点。

然后发现我们居然做不出来，所以可以考虑用 bitset 乱搞。

然后注意到 DAG 的任意两点可达性我们是需要知道的。

我们**设集合 $f_i$ 表示 $i$ 能到达的点集**。

按照拓扑排序的倒序（即**做反图的拓扑排序**）用 bitset 递推即可。

时间复杂度 $O(\dfrac{nm}w)$。

---------------

### $\texttt{step 2:query}$

原题的查询变为 $\max_{i\in f_x\cap A}b_i$，其中 $A=\{i|a_i\in[l,r]\}$。

为了求出 $A$，我们对值域分块，设块长为 $B$，每一个块就是 $[iB,(i+1)B)$。

我们**设集合 $fa_i=\{j|a_j\in[iB,n]\}$**，这样的集合有 $\dfrac n B$ 个，故可以用 $O(n\times\dfrac n B)$ 的时间复杂度推出，可能需要维护一下 $a$ 数组的逆来更方便地处理（“逆”部分具体看代码）。

然后 $[l,r]$ 就被分为整块和散块，整块的部分由两个 $fa$ **异或**可以得到，散块的部分枚举整个块**暴力加入**，这样得到了 $A$。

得到一次 $A$ 的时间复杂度是 $O(B+\dfrac n w)$。

我们需要找出 $ans=\max_{i\in f_x\cap A}b_i$。

由于我们对值域分块，我们**考虑求出 $ans$ 在哪个块**，然后在这个块内**暴力查找**每一个元素的 $i$（即输入时的编号）看是否在 $f_x\cap A$ 中。

考虑怎么找到 $ans$ 在哪一个块。我们**找到最大的 $p$，使得 $\{j|b_j\in[pB,n]\}\cap(f_x\cap A)\not=\varnothing$**。

所以我们同样要用相同的方法维护 $fb$。

然后**二分 $p$ 即可**，此时 $[pB,(p+1)B)$ 一定包含答案，证明显然：若 $[(p+1)B,(p+2)B)$ 中存在答案，那么 $p+1>p$，不满足 $p$ 最大。

暴力在这个块找即可，所以求出 $ans$ 的总时间复杂度为 $O(\dfrac n w\log \dfrac n B+B+\dfrac n w)$。

-------------

### $\texttt{step 3:modify}$

考虑修改，由于 $fa,fb$ 一共才 $\dfrac n B$ 个，**暴力修改**每一个就好了，时间复杂度 $\dfrac n B$。

----------------

### $\texttt{summary}$

总时间复杂度最坏大约是 $O(\dfrac{nm}w+\dfrac{2n^2}B+q\cdot\max(\dfrac n B,3B+3\dfrac n w+\dfrac n w\log \dfrac n B))$，我们加上了常数方便更精确地确定 $B$ 的大小。分类讨论，然后随便求个导（~~其实是问 AI~~）就知道了 $B=\dfrac{n}{6w\ln2}(1+\sqrt{1+\dfrac{24w^2(\ln2)^2}{q}})$ 的时候上述表达式大约是最小的。

但实际上因为代码常数上还是有一定的区别，**经过测试上述并不一定最小，只是理论最小，但是也能过**。找到使其最小的 $B$ 的读者可以评论一下。

忽略常数项，空间复杂度是 $O(\dfrac{n^2+\dfrac{n^2}B}w+n+m)$ 的。

------------------

## 代码（非赛时）

```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
int in()
{
	int k=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
	return k*f;
}
void out(int x)
{
	if(x<0)putchar('-'),x=-x;
	if(x<10)putchar(x+'0');
	else out(x/10),putchar(x%10+'0');
}
void clear(int,int); // 多测清空，在 main 下面
const int N=1e5+5,M=350;
vector<int>e[N];int deg[N];
int a[N],b[N],ida[N],idb[N]; // a,b 数组和 a,b 数组的逆
void input(int &n,int &m,int &q,int &B) // 输入
{
	n=in(),m=in(),q=in();
	long double ln2=0.693,w=64;
	B=n/(6*w*ln2)*(1+sqrt(1+24*w*w*ln2*ln2/q));
	B=max(B,1),B=min(B,n),clear(n,B);
	// update on 2025-03-05 修改了 B 的大小
	for(int i=1;i<=m;i++)
	{
		int u=in(),v=in();
		e[v].push_back(u),deg[u]++; // 建反图跑拓扑
	}
	for(int i=1;i<=n;i++)a[i]=in(),ida[a[i]]=i;
	for(int i=1;i<=n;i++)b[i]=in(),idb[b[i]]=i; // “逆”是这个意思
}
bitset<N>f[N];
void topo(const int n) // 跑拓扑
{
	queue<int>q;
	for(int i=1;i<=n;i++)if(!deg[i])q.push(i);
	while(!q.empty())
	{
		int u=q.front();q.pop();
		for(int v:e[u])
		{
			f[v]|=f[u]; // 递推 f
			if(--deg[v]==0)q.push(v);
		}
	}
}
int n,m,q,B;
void init(bitset<N>(&fa)[M],int (&ida)[N]) // 求出 fa 和 fb
{
	for(int i=0;i<=n/B+1;i++)
		for(int j=max(i*B,1);j<=n;j++)fa[i].set(ida[j]);
}
void modify(bitset<N>(&s)[M],int (&a)[N],const int x,const int y) // 修改
{
	for(int i=0;i<=a[x]/B;i++)s[i].reset(x);
	for(int i=0;i<=a[y]/B;i++)s[i].reset(y);
	for(int i=0;i<=a[x]/B;i++)s[i].set(y);
	for(int i=0;i<=a[y]/B;i++)s[i].set(x); // 注意要把 reset 和 set 分开写，或者新建备份再操作，不要一边删除一边加入。就像交换 a,b，不能 a=b,b=a，而是要 t=a,a=b,b=t。我就因为这个调了半天
}
bitset<N>fa[M],fb[M];
int find(int l,int r,bitset<N>&A) // 二分查找 p
{
	int ans=-1;
	while(l<=r)
	{
		int mid=(l+r)>>1;
		if((fb[mid]&A).any())ans=mid,l=mid+1;
		else r=mid-1;
	}
	return ans;
}
int query(const int x,const int l,const int r) // 查询
{
	int bl=l/B,br=r/B;
	bitset<N>A,tmp;
	if(bl<br)
	{
		A=fa[bl+1]^fa[br]; // 整块
		for(int i=l;i<(bl+1)*B;i++)A.set(ida[i]);
		for(int i=br*B;i<=r;i++)A.set(ida[i]); // 散块
	}
	else for(int i=l;i<=r;i++)A.set(ida[i]);
	A&=f[x];int p=find(0,n/B+1,A); // 先找到 A 和 p
	if(p==-1)return 0; // 没有
	tmp=(fb[p]^fb[p+1])&A;
	for(int i=min((p+1)*B-1,n);i>=p*B;i--)if(tmp.test(idb[i]))return i; // 在块内暴力找
	return 0; // 理论上不会进入这里
}
void work()
{
	input(n,m,q,B),topo(n),init(fa,ida),init(fb,idb);
	while(q--)
	{
		int op=in();
		if(op==1){int x=in(),y=in();modify(fa,a,x,y),swap(ida[a[x]],ida[a[y]]),swap(a[x],a[y]);} // 先交换“逆”再交换原，下同
		if(op==2){int x=in(),y=in();modify(fb,b,x,y),swap(idb[b[x]],idb[b[y]]),swap(b[x],b[y]);}
		if(op==3){int x=in(),l=in(),r=in();out(query(x,l,r)),putchar('\n');}
	}
}
int main()
{
	in();int T=in();
	while(T--)work();
	return 0;
}
void clear(int n,int B) // 清空
{
	for(int i=1;i<=n;i++)
	{
		e[i].clear(),deg[i]=0;
		f[i].reset(),f[i].set(i); // 刚开始 f_i 要放入一个 i
	}
	for(int i=0;i<=n/B+1;i++)fa[i].reset(),fb[i].reset();
}
```

放一个格式化后的[代码](https://www.luogu.com.cn/record/205935980)，放一个带调试信息的[代码](https://www.luogu.com.cn/record/205934758)。

update on 2025-03-05：注意：由于之前算错了复杂度，所以以上两个版本的代码的块长为 $B=\sqrt n$ ，不是最优。

再放一个[调代码记录](https://www.luogu.com.cn/record/list?pid=P11831&user=865625)。

---------------

### 后记

本来想放游记的，但是考太差了，不想放在这里出丑了，有兴趣的往我专栏找吧。

如果代码有误或讲述不清，欢迎评论。

--------------

> 我该在哪里停留？我问我自己。

续：

> 我不再执念于具象的停驻之地，只因每一回对回忆的深情回溯，皆是心灵的停留。此刻，回忆已不再是羁绊，而是化作熠熠星辰，镶嵌在我灵魂的夜幕之上。它们用或柔和、或炽热的光芒，将前路雕琢成一条闪耀着生命华彩的通途，正书写一部独属于我的、波澜壮阔的人生史诗！
