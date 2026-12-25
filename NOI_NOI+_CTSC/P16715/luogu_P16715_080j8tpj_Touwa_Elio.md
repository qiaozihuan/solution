~~赛时柿子推错可还行。~~

本文中 $\Delta A$ 和 $\Delta B$ 指造成的影响。

定义 $d_i$ 为没有被选的数。

## 题意

给定长度为 $n$ 的序列 $a$ 与 $b(1 \leq b_i \leq i)$ 定义 $c_i$ 表示 $a$ 的前 $i$ 个元素中最大的 $b_i$ 个数的和。

$q$ 次独立单点操作，将 $a_x$ 更改为 $w$，将 $b_y$ 更改为 $k$，回答 $\sum_{i=1}^n c_i$。

## 弱化

我们考虑一下没有修改，我们可以发现题目为快速查询任意前缀中前 $k$ 小的元素和。

主席树做一下就行了。

对每个 $i$，以值域 $[0,10^6]$ 建一棵线段树，记录前缀中每个值的出现次数及总和。

第 $i$ 棵树由第 $i-1$ 棵树插入 $a_i$。

查询等价于在第 $i$ 棵树上找到第 $k$ 小的位置，并累加前面的所有和。

然后总和减一下得出的答案，容斥一下。

那么我们将 $a_i$ 插入，计算 $c_i$，累加可以得到答案。

## 拆修改贡献

每次询问修改两个位置 $a_x$ 和 $b_y$。由于是临时修改，我们可以在原始答案的基础上加上变化量。变化由两部分独立构成：修改 $a$ 造成的影响和修改 $b$ 造成的影响。

### 修改 $a$ 的影响

旧值 $v = a_x$，新值 $w$。这个变化只会影响那些下标 $\ge x$ 的前缀 $i$，因为只有这些前缀包含 $a_x$。

对某个 $i \ge x$，它的 $d_i = i - b_i$ 个最小元素的选择可能因为 $a_x$ 改变而发生变化。我们需要一种高效方法统计所有 $i \ge x$ 的 $c_i$ 的变化总和。

定义阈值：
对前缀 $i$，若只考虑原数组，记：

$X_i$ 为第 $d_i+1$ 小的元素（也就是第一个被选入 $top \ b_i$ 的最大元素中的最小值为阈值）。其中 $top\ b_i$ 表示满足最大的前 $b_i$ 个。

$Y_i$ 为第 $d_i$ 小的元素（最大的被丢弃元素）。

因为 $b_i=i-d_i$，所以前 $d_i$ 小的被丢弃，$X_i$ 是分界线。

分情况讨论 $a_x$ 从 $v$ 变为 $w$：

#### 情况 1 : 值变大

若某前缀的 $X_i\le v$，意味着旧值 $v$ 原本在选中的最大值集合里。当 $v$ 增至 $w$，该前缀的 $top$ 和增加 $w-v$。

若某前缀的 $v<X_i<w$，则旧值 $v$ 原本没被选中（或不在 $top$ 内，因为阈值比它大，被排除了），但新值 $w$ 变得大于阈值，于是替换掉了原来的 $X_i$，$top$ 和变为原和 $-X_i+w$，影响为 $w-X_i$。若 $X_i\ge w$，新旧都不被选中，无影响。

总结：对于 $i\ge x$：

$\Delta_i=
\begin{cases}w-v, &if \ X_i\le v\\w-X_i,& if \ v<X_i<w\\0,&if \ X_i\ge w\end{cases}$

我们需累加所有 $i\ge x$ 的 $\Delta_i$。

#### 情况 2：值变小

类似地，用 $Y_i$ 分析：

若 $Y_i\ge v$：旧值 $v$ 原本在丢弃集合，降低后仍在丢弃集合，无影响。

若 $w\le Y_i<v$：旧值在选中集合，新值 $w$ 小于 $Y_i$，导致新值被丢弃，而原本的 $Y_i$ 被提升到 $top$ 集合。净增量 $Y_i-v$。

若 $Y_i<w$：新旧值都在选中集合，但因为值变小，增量为 $w-v$（负值）。

总结：

$\Delta_i=\begin{cases}0,& if\ Y_i\ge v\\Y_i-v,&if\ w\le Y_i<v\\w-v,&if \ Y_i<w\end{cases}$

。

#### 批量统计

我们不可能依次枚举每个 $i\ge x$（我赛时推影响时推错了，只写了个 $O(NQ)$ 的暴力，就是枚举修改）。我们可以将 $X_i$ 和 $Y_i$ 按位置顺序插入到两棵以值域为区间的线段树中：

$rootsX$ 在第 $i$ 个版本插入 $X_i$。

$rootsY$ 在第 $i$ 个版本插入 $Y_i$。

那么区间 $[x, n]$ 内的 $X_i$ 和 $Y_i$ 的分布就可以通过版本 $n$ 与版本 $x-1$ 的线段树差分得到。我们只需在对应的树上查询落在某值域区间内的元素个数与总和，可一次求出上述三类情况的贡献。$w > v$ 时：

查询 $rootsX$ 在 $[x,n]$ 中值 $\le v$ 的个数 $cnt1$，贡献为 $cnt1 (w-v)$。

查询值在 $[v+1,w-1]$ 的个数 cnt2 及它们的总和 $sum2$，贡献为 $cnt2 \cdot w-sum2$。

$w<v$ 时在 $rootsY$ 上查询 $[0,w-1]$ 和 $[w,v-1]$ 即可。

这样，每次计算 $\Delta A$ 只需 $O(\log V)$ 的时间。

### $b$ 修改的影响

对于 $b_y$ 的修改，注意到它只作用于第 $y$ 项本身。因此，我们只需对比：

原本 $b_y$ 下第 $y$ 项的值 $c_y$，和改成 $k$ 后第 $y$ 项的新值。

差就是 $b_y$ 修改对答案的贡献。

计算新的 $c_y$ 时，必须考虑另一个修改的影响：
注意到每次询问是同时修改 $a_x$ 和 $b_y$，所以计算新的 $c_y$ 时，必须把 $a_x$ 临时变成了 $w$ 这个条件考虑进去。

这里要分两种情况：

$y<x$ 时：

前缀 $y$ 位于 $a_x$ 之前，它根本看不到 $a_x$ 的改变。
所以，我们只需要用原来数组的可持久化线段树，对前缀 $y$ 查询前 $k$ 大之和。这就是新的 $c_y$。

$y \ge x$ 时：

前缀 $y$ 包含了 $a_x$，因此 $a_x$ 的临时修改会影响到第 $y$ 项的答案。

我们可以这样做：
先假装 $a_x$ 没变，仍用原数组的线段树算出在 $b_y=k$ 时的旧答案 $F_{\mathrm{old}}$。

然后，看 $a_x$ 这个元素从 $v$ 变成 $w$ 之后，对这个具体的前缀 $y$ 会产生什么影响。

这个影响的判断逻辑，与前面计算 $\Delta A$ 时对单个前缀的分析是一样的：
如果 $w>v$，就看门槛 $X_y$（原数组中第 $y-k+1$ 小的数）与新、旧值的关系，决定是增加 $w-v$、还是替换 $X_y$ 得到 $w-X_y$，还是不变。

如果 $w<v$，则看 $Y_y$（原数组中第 $y-k$ 小的数，若存在）判断是取消 $v$ 并补入 $Y_y$，还是纯减值 $w-v$，还是不变。

最终 $c_y=F_{\mathrm{old}}+$ 修正量。

### 如何计算贡献

我们用函数 $\operatorname{get\_f}(y, k)$ 表示在同时存在 $a_x$ 临时修改的前提下，位置 $y$ 取前 $k$ 大时的值。

那么，$b_y$ 修改带来的变化就是：

$\Delta B=\operatorname{get\_f}(y,k)-\operatorname{get\_f}(y,b_y)$

其中 $b_y$ 是原来的值（未修改时）。

因为 $\operatorname{get\_f}$ 内部已经根据 $y$ 与 $x$ 的大小关系，以及 $w$ 与 $v$ 的大小关系，处理了 $a_x$ 变动的影响，相减就能得到 $b_y$ 修改贡献，这里要细节点，我卡样例在这 10 分钟。

### 整个的答案

这样，整个询问的答案就是原始总和 $S+\Delta A+\Delta B$。

## 代码实现

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int lc[7000000],rc[7000000],cnt[7000000];
int sum[7000000];
int tot=0;
int newn(int pre=0){
	lc[++tot]=lc[pre];
	rc[tot]=rc[pre];
	cnt[tot]=cnt[pre];
	sum[tot]=sum[pre];
	return tot;
}
int insert(int pre,int l,int r,int v){
	int neww=newn(pre);
	sum[neww]+=v,cnt[neww]++;
	if(l==r){return neww;}
	int mid=l+r>>1;
	if(v<=mid){lc[neww]=insert(lc[pre],l,mid,v);}
	else{rc[neww]=insert(rc[pre],mid+1,r,v);}
	return neww;
}
pair<int,int> query(int u,int v,int l,int r,int ql,int qr){
	if(ql>qr){return {0,0};}
	if(ql<=l&&r<=qr){return {cnt[u]-cnt[v],sum[u]-sum[v]};}
	int mid=l+r>>1;
	pair<int,int> res={0,0};
	if(ql<=mid){
		auto lres=query(lc[u],lc[v],l,mid,ql,qr);
		res.first+=lres.first;
		res.second+=lres.second;
	}
	if(qr>mid){
		auto rres=query(rc[u],rc[v],mid+1,r,ql,qr);
		res.first+=rres.first;
		res.second+=rres.second;
	}
	return res;
}
int kth(int u,int l,int r,int k){
	if(l==r){return l;}
	int mid=l+r>>1,lcnt=cnt[lc[u]];
	if(k<=lcnt){return kth(lc[u],l,mid,k);}
	else{return kth(rc[u],mid+1,r,k-lcnt);}
}
int ssmall(int u,int l,int r,int k){
	if(k==0){return 0;}
	if(l==r){return l*k;}
	int mid=l+r>>1,lcnt=cnt[lc[u]];
	if(k<=lcnt){return ssmall(lc[u],l,mid,k);}
	else{return sum[lc[u]]+ssmall(rc[u],mid+1,r,k-lcnt);}
}
int n,q,a[100001],b[100001],rta[100001],rtx[1000001],rty[100001];
int suma[100001],x[100001],y[100001];
int getf(int x,int y,int w,int v,int kk){
	if(y<x){
		int d=y-kk;
		int smallsum=(d==0?0:ssmall(rta[y],0,1000000,d));
		return suma[y]-smallsum;
	}
	else{
		int d=y-kk;
		int smallsum=(d==0?0:ssmall(rta[y],0,1000000,d));
		int oldf=suma[y]-smallsum;
		if(w>v){
			int Xy=kth(rta[y],0,1000000,d+1);
			if(Xy<=v){return oldf+w-v;}
			else if(Xy<w){return oldf+w-Xy;}
			else {return oldf;}
		}
		else if(w<v){
			int Yy=(d>=1?kth(rta[y],0,1000000,d):0);
			if(Yy>=v){return oldf;}
			else if(Yy>=w){return oldf+Yy-v;}
			else {return oldf+w-v;}
		}
		else{return oldf;}
	}
}
signed main(){
	cin>>n>>q;
	for(int i=1;i<=n;i++){cin>>a[i];}
	for(int i=1;i<=n;i++){cin>>b[i];}
	int S=0;
	for(int i=1;i<=n;i++){
		suma[i]=suma[i-1]+a[i];
		rta[i]=insert(rta[i-1],0,1000000,a[i]);
		int d=i-b[i],smallsum=(d==0?0:ssmall(rta[i],0,1000000,d));
		int ci=suma[i]-smallsum;
		S+=ci;
		x[i]=kth(rta[i],0,1000000,d+1);
		y[i]=(d==0?0:kth(rta[i],0,1000000,d));
		rtx[i]=insert(rtx[i-1],0,1000000,x[i]);
		rty[i]=insert(rty[i-1],0,1000000,y[i]);
	}
	while(q--){
		int x,w,y,k;
		cin>>x>>w>>y>>k;
		int v=a[x],pianyiA=0;
		if(w>v){
			auto[cnt1,sum1]=query(rtx[n],rtx[x-1],0,1000000,1,v);
			auto[cnt2,sum2]=query(rtx[n],rtx[x-1],0,1000000,v+1,w-1);
			pianyiA=(w-v)*cnt1+w*cnt2-sum2;
		}
		else if(w<v){
			auto[cnt1,sum1]=query(rty[n],rty[x-1],0,1000000ll,0,w-1);
			auto[cnt2,sum2]=query(rty[n],rty[x-1],0,1000000ll,w,v-1);
			pianyiA=(w-v)*cnt1+sum2-v*cnt2;
		}
		int f_y_k=getf(x,y,w,v,k);
		int f_y_by=getf(x,y,w,v,b[y]);
		int pianyiB=f_y_k-f_y_by;
		cout<<S+pianyiA+pianyiB<<endl;
	}
}
```
:::
:::info[注意]
$d_i$ 只是方便表述，像您这样的巨佬肯定会实现最大 $k$ 值的。
:::

~~其实这题的推式子还是很典的~~
