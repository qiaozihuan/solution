学长出的公开赛题，然后今天被拿来当模拟赛 t2 了。

这种标记比较多的一般用线段树+矩阵维护吧。

我们考虑把封锁标记拆分成加锁标记和拆锁标记分别维护。

不妨设这样一个矩阵：

$$
\left[\begin{matrix}
sum_0\\
sum_1\\
len
\end{matrix}\right]
$$

其中，$sum_0$ 表示未被封锁的数的和，$sum_1$ 表示被封锁的数的和，$len$ 表示区间未被封锁的数的数量。

我们标记某一个区间为封锁之后，对于一个区间的加操作，我们肯定不能直接加区间长度，而是未被封锁的数的数量。对于乘操作，我们只需要对于未被封锁的数乘上这个值即可。

矩阵的优点就在于，你并不需要考虑下传标记的顺序，思路比较暴力，可以直接暴力下传。

于是我们不难列出乘操作矩阵：

$$
\left[\begin{matrix}
x & 0 & 0\\
0 & 1 & 0\\
0 & 0 & 1
\end{matrix}\right]
$$

加操作矩阵：

$$
\left[\begin{matrix}
1 & 0 & x\\
0 & 1 & 0\\
0 & 0 & 1
\end{matrix}\right]
$$

然后对于下传标记的时候就直接暴力下传就好了。然后记得判断一下这个标记是否已经被全部封锁，如果全部封锁了那显然是不能下传的，否则先下传，传给没被封锁的（至于谁没被封锁直接交给儿子处理即可）。

对于上传标记，如果当前区间被全部封锁，那么也是不可以上传标记的，因为当前的标记都是被封锁的，那么 $sum_0$ 是不能被记入的。

然后最后最难实现的还是封锁标记了。对于封锁标记，这个东西显然是很难下传的。因为对于一个下传封锁标记，你就要把目前的 $sum_0$ 转移到 $sum_1$ 里去，这样就是要把一个区间换成另一个权值不相等的区间，是不可能在 $O(\log n)$ 内转移完的。所以我们考虑不下传封锁标记。

当我们遇到封锁标记的时候，我们直接上传标记。对于一个区间全部被封锁标记覆盖，那么我们就不用继续往下走了（没意义），标记也自然不用往下打。

当然还有一个标记是解锁标记。当遇到解锁标记的时候，我们只要直接到叶子节点然后慢慢上传标记就好了。但是我们在封锁标记的时候根本没有封锁叶子节点啊？这是没关系的，因为在叶子节点上传的时候，总会通过某两个子区间合并然后直接把这个封锁标记冲掉，成为一个未被覆盖的区间。

因为用了矩阵，所以自带一个 $27$ 的常数，对于常规的矩阵撰写，需要进行 $27\times 2=54 $ 次取模操作。

考虑将循环展开，对于每一个相等的数组下标，我们可以统一不取模直接加，因为每次两个东西都是小于 $10^9+7$ 的，然后两个东西相乘是 $10^{18}$ 左右。然而 `long long` 上界是 $9\times 10^{18}$，可以容纳九次取模。

然后再进行一些小优化就可以优化成只需要 $9$ 次取模了。在加上超级快读+氧气的情况下，我们可以八百多毫秒卡过去。

然而这是不够的。我们发现对于 $sum_1$ 完全没用。所以矩阵完全是可以优化成 $2\times 2$ 的，大大减少常数。

于是不难把矩阵修改成这样：

乘操作矩阵：

$$
\left[\begin{matrix}
x & 0\\
0 & 1
\end{matrix}\right]
$$

加操作矩阵：

$$
\left[\begin{matrix}
1 & x\\
0 & 1
\end{matrix}\right]
$$

开了氧气后竟然只用了两百多毫秒，我们矩阵玩家真的太牛了！

```cpp
#include<bits/stdc++.h>
#define ls (rt<<1)
#define rs (rt<<1|1)
#define pb push_back
using namespace std;
const int mod=1e9+7;
const int maxn=2e5+5;
inline char gc() {
	static char ibuf[1 << 22], *is = ibuf, *ie = ibuf;
	if (is == ie) 
		is = ibuf, ie = ibuf + fread(ibuf, 1, 1 << 22, stdin);
	return is == ie ? EOF : *is++;
}
#define getchar gc
inline void read(int &x){
	x=0;int ff=1;char ch=getchar();
	while(ch<'0'||ch>'9')<%if(ch=='-')ff=-1;ch=getchar();%>
	while('0'<=ch&&ch<='9')x=x*10+ch-'0',ch=getchar();
	x*=ff;}
struct tree{
	int a[2][2],tms,lp;//0 hav 1 nhav 2 havlen
	inline void debug(){
		for(int i=0;i<2;i++){
			for(int j=0;j<2;j++)
				printf("%d ",a[i][j]);
			printf("\n");
		}
	}
	inline void cl(){
		for(int i=0;i<2;i++)
			for(int j=0;j<2;j++)
				a[i][j]=0;
		tms=0;lp=0;
	}
	inline void my(){
		for(int i=0;i<2;i++)
			for(int j=0;j<2;j++)
				a[i][j]=0;
		for(int i=0;i<2;i++)a[i][i]=1;
	}
	inline void addtag(int x){
		cl();
		a[0][0]=1,a[1][1]=1,a[0][1]=x;
	}
	inline void muitag(int x){
		cl();
		a[0][0]=x,a[1][1]=1;
	}
	friend tree operator * (tree x,tree y){
		tree z;
		z.cl();
		z.a[0][0]=(z.a[0][0]+1ll*y.a[0][0]*x.a[0][0]+1ll*y.a[0][1]*x.a[1][0])%mod;
		z.a[0][1]=(z.a[0][1]+1ll*y.a[0][0]*x.a[0][1]+1ll*y.a[0][1]*x.a[1][1])%mod;
		z.a[1][0]=(z.a[1][0]+1ll*y.a[1][0]*x.a[0][0]+1ll*y.a[1][1]*x.a[1][0])%mod;
		z.a[1][1]=(z.a[1][1]+1ll*y.a[1][0]*x.a[0][1]+1ll*y.a[1][1]*x.a[1][1])%mod;
		z.lp=x.lp,z.tms=x.tms;
		return z;
	}
}tr[maxn*4],lz[maxn*4],ad,mu;
struct node{
	int l,r;
};
vector<node>de[maxn];
int n,m,a[maxn];
inline void pushup(int rt){
	if(tr[rt].tms)return ;
	tr[rt].a[0][0]=(tr[ls].a[0][0]+tr[rs].a[0][0])%mod;
	tr[rt].lp=(tr[ls].lp+tr[rs].lp)%mod;
	tr[rt].a[1][0]=tr[ls].a[1][0]+tr[rs].a[1][0];
}
inline void build(int rt,int l,int r){
	lz[rt].my();tr[rt].cl();
	if(l==r){
		tr[rt].a[0][0]=a[l];
		tr[rt].a[1][0]=1;
		return ;
	}
	int mid=l+r>>1;
	build(ls,l,mid),build(rs,mid+1,r);
	pushup(rt);
}
inline void pushdown(int rt){
	if(tr[ls].tms==0)
		tr[ls]=tr[ls]*lz[rt],lz[ls]=lz[ls]*lz[rt];
	if(tr[rs].tms==0)
		tr[rs]=tr[rs]*lz[rt],lz[rs]=lz[rs]*lz[rt];
	lz[rt].my();
}
inline void modify(int rt,int l,int r,int ql,int qr,tree x){//op1 + op2 *
	if(tr[rt].tms)return ;
	if(ql<=l&&r<=qr){
		tr[rt]=tr[rt]*x,lz[rt]=lz[rt]*x;
		return ;
	}
	pushdown(rt);
	int mid=l+r>>1;
	if(ql<=mid)modify(ls,l,mid,ql,qr,x);
	if(qr>mid)modify(rs,mid+1,r,ql,qr,x);
	pushup(rt);
}
inline int query(int rt,int l,int r,int ql,int qr){
	if(ql<=l&&r<=qr)return (tr[rt].a[0][0]+tr[rt].lp)%mod;
	pushdown(rt);
	int mid=l+r>>1,ans=0;
	if(ql<=mid)ans+=query(ls,l,mid,ql,qr);
	if(qr>mid)(ans+=query(rs,mid+1,r,ql,qr))%=mod;
	return ans;
}
inline void tagadd(int rt,int l,int r,int ql,int qr){
	if(ql<=l&&r<=qr){
		if(l<r)pushdown(rt);
		if((tr[rt].tms)==0){
			
			(tr[rt].lp+=tr[rt].a[0][0])%=mod;
			tr[rt].a[0][0]=0;
			tr[rt].a[1][0]=0;
		}
		++tr[rt].tms;
		return ;
	}
	pushdown(rt);
	int mid=l+r>>1;
	if(ql<=mid)tagadd(ls,l,mid,ql,qr);
	if(qr>mid)tagadd(rs,mid+1,r,ql,qr);
	pushup(rt);
}
inline void tagdel(int rt,int l,int r,int ql,int qr){
	if(ql<=l&&r<=qr){
		if((--tr[rt].tms)==0){
			if(l==r)
				swap(tr[rt].a[0][0],tr[rt].lp),
				tr[rt].a[1][0]=1;
			else pushup(rt);
		}
		return ;
	}
	pushdown(rt);
	int mid=l+r>>1;
	if(ql<=mid)tagdel(ls,l,mid,ql,qr);
	if(qr>mid)tagdel(rs,mid+1,r,ql,qr);
	pushup(rt);	
}
inline void debug(int rt,int l,int r){
	if(l==r){printf("%d:\n",l);tr[rt].debug();printf("\n");return ;}
	pushdown(rt);
	int mid=l+r>>1;
	debug(ls,l,mid),debug(rs,mid+1,r);
}
int main(){
	read(n),read(m);
	for(int i=1;i<=n;i++)read(a[i]);
	build(1,1,n);
	ad.addtag(0),mu.muitag(0);
	
	for(int op,x,y,z,i=1;i<=m;i++){
		read(op),read(x),read(y);
		if(op==1)
			read(z),ad.a[0][1]=z,
			modify(1,1,n,x,y,ad);
		if(op==2)
			read(z),mu.a[0][0]=z,
			modify(1,1,n,x,y,mu);
		if(op==3)
			read(z),
			de[i+z].pb((node){x,y}),
			tagadd(1,1,n,x,y);
		if(op==4)
			printf("%d\n",query(1,1,n,x,y));
		for(int j=0;j<de[i].size();j++)
			tagdel(1,1,n,de[i][j].l,de[i][j].r);
	}
	return 0;
} 
/*
某篇题解的 hack 数据
5 13
6 2 9 1 7 
3 1 4 10
4 4 5 
2 4 4 6
2 3 3 6
4 3 4 
3 2 5 9
1 3 5 4
1 4 4 9
3 4 5 7
1 3 4 8
4 4 5 
1 1 5 1
4 1 5 
*/
```
