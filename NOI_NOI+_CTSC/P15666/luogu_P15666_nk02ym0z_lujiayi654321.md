## 思路
观察两个操作，容易发现最终状态一定是所有筹码都集中在最右列，且除最后一行外每格至多 $1$ 个筹码。  
形象地，如下所示：
$$
\begin{matrix}
0 & 0 & \cdots & 0 & 0/1 \\
0 & 0 & \cdots & 0 & 0/1 \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
0 & 0 & \cdots & 0 & 0/1 \\
0 & 0 & \cdots & 0 & x
\end{matrix}
$$
### 静态问题
先不考虑修改，如何去解决？

注意到下移是可以丢弃筹码的，而右移不改变筹码数量。一个自然的想法是先尽可能最大化下移的次数，使更多的筹码中途就被丢弃，而不用浪费右移的次数。

如何得知在某一行最多能下移多少筹码？  
一个来自机房大佬的巧妙方法（[%%%](https://www.luogu.com.cn/user/469087)）：注意到 $N$ 很小（$1\le N\le5$），于是考虑二进制压缩。

这样做有什么好处呢？我们发现下移筹码的操作类似于**二进制加法中的进位**——两个筹码，丢弃一个，下移一个，恰好使下一行增加一个筹码。

因为行越靠上，下移到最后一行的过程中丢弃的筹码越多，即越靠上最后剩下的筹码越少，可知靠下的筹码占的**权重**是大于靠上的筹码的。  
举例来说，第 $N-1$ 行两个筹码就能下移到最后一行，而第 $N-2$ 行需要四个才行，第 $N-1$ 的两个筹码等价于第 $N-2$ 行的四个筹码，这一点就靠**权重**来体现。

于是，定义 $b_j=\sum_{i=1}^N A_{i,j}\cdot2^{i-1}$ 表示第 $j$ 列的筹码加权总和。同时维护一个前缀和 $p_j=\sum_{k=1}^j b_k$ 记录前 $j$ 列所有筹码在行维度上的加权总和。

有了这个就可以解决上面的问题了：  
定义 $f(x)=\lfloor\frac x{2^{N-1}}\rfloor+\operatorname{popcount}(x\bmod2^{N-1})$。
- $\lfloor\frac x{2^{N-1}}\rfloor$：能完整地下移到最后一行形成的筹码数（包含原本就在最后一行的）；
- $\operatorname{popcount}(x\bmod2^{N-1})$：尽可能下移合并之后分散在各行（非最后一行）的零散筹码数，因为每行只剩下 $0$ 个或 $1$ 个而无法继续。

那么将这两种筹码右移到下一列的代价即为 $f(b_j)$。  
同理，如果是多行的情况下，$f(p_j)$ 表示将前面 $j-1$ 列所有的筹码集中到第 $j$ 列之后，再往右移动到下一列的最小次数（注意：**只是这次右移的代价**，不含之前的和下移的）。

最后，
$$\text{Ans}=S-f(p_M)+\sum_{j=1}^{M-1}f(p_j)$$
还是拆成两部分理解：
- $S-f(p_M)$：$S$ 表示棋盘上初始筹码总数，$f(p_M)$ 表示 $M$ 行“完全下移”之后在最后一行剩下的筹码数，即最终筹码数。两者相减得丢弃的筹码数，即**总下移次数**；
- $\sum_{j=1}^{M-1}f(p_j)$：每一列集中前面的所有筹码之后右移，加和得到**总右移次数**。

*至此，静态问题解决。*
### 动态维护
每次修改是在 $(X,Y)$ 增加 $W$ 个筹码，这会使得 $b_Y$ 增加 $W\cdot2^{X-1}$，进而 $p_{Y\dots M}$ 区间增加相同的值。

我们需要快速求出所有 $f(p_j)$ 的和，并支持区间加法的数据结构。不难想到线段树。

回归 $f(x)$ 的定义，发现可以拆分成商和余数两部分，用线段树分别维护即可。具体实现见代码。

*The End.*
## 代码
:::success[[AC](https://www.luogu.com.cn/record/291078112) Code]
```cpp
#include <cstdio>
#include <cstring>
#define re register
#define int unsigned int
typedef unsigned long long LL;
inline int read() {
	re int x=0; re char c;
	while((c=getchar())<'0');
	do x=(x<<1)+(x<<3)+(c^48);
	while((c=getchar())>'-');
	return x;
}
void write(LL x) {
	if(x>9) write(x/10);
	putchar(x%10|48);
}
const int N=1e5+5;
LL B,b[N],p[N],popcnt[16],qut[N<<2],rmd[N<<2][16],tag[N<<2];
//qut: quotient, sum
//rmd: remainder, cnt
#define lson k<<1
#define rson k<<1|1
#define M int mid=l+r>>1
inline void pushup(int k) {
	qut[k]=qut[lson]+qut[rson];
	for(re int i=0;i!=B;++i)
		rmd[k][i]=rmd[lson][i]+rmd[rson][i];
}
void build(int k,int l,int r) {
	M;
	if(l==r) {
		qut[k]=p[l]/B,rmd[k][p[l]%B]=1;
		return ;
	}
	build(lson,l,mid),build(rson,mid+1,r);
	pushup(k);
}
inline void add_tag(int k,int len,LL v) {
	int r=v%B; LL new_rmd[B]={0};
	qut[k]+=v/B*len;  // v 本身的进位
	for(re int i=0;i!=B;++i)
		if(rmd[k][i]) {
			if(i+r>=B)  //余数相加产生的进位
				qut[k]+=rmd[k][i],
				new_rmd[i+r-B]+=rmd[k][i];
			else new_rmd[i+r]+=rmd[k][i];
		}
	memcpy(rmd[k],new_rmd,sizeof new_rmd);
	tag[k]+=v;
}
inline void pushdown(int k,int l,int r) {
	if(tag[k])
		add_tag(lson,l,tag[k]),add_tag(rson,r,tag[k]),
		tag[k]=0;
}
void update(int k,int l,int r,int x,int y,LL v) {
	M;
	if(x<=l && y>=r) return add_tag(k,r-l+1,v);
	pushdown(k,mid-l+1,r-mid);
	if(x<=mid) update(lson,l,mid,x,y,v);
	if(y>mid) update(rson,mid+1,r,x,y,v);
	pushup(k);
}
LL query(int k,int l,int r,int x,int y) {
	M; LL res=0;
	if(x<=l && y>=r) {
		res=qut[k];  //下移到最后一行的筹码
		for(re int i=0;i!=B;++i) res+=rmd[k][i]*popcnt[i];
		//非最后一行零散的筹码
		return res;
	}
	pushdown(k,mid-l+1,r-mid);
	if(x<=mid) res=query(lson,l,mid,x,y);
	if(y>mid) res+=query(rson,mid+1,r,x,y);
	return res;
}
signed main()
{
	int n,m,q,a; scanf("%u%u%u",&n,&m,&q);
	B=1<<n-1u;
	for(re int i=0;i!=B;++i) popcnt[i]=__builtin_popcount(i);
	LL S=0;
	for(re int i=0;i!=n;++i)
		for(re int j=0;j!=m;) {
			int a=read();
			b[++j]+=a<<i,S+=a;
		}
	for(re int j=1;j<=m;++j) p[j]=p[j-1]+b[j];
	build(1,1,m);
	while(q--) {
		int x=read(),y=read(),w=read(); S+=w;
		update(1,1,m,y,m,w<<x-1u);
		write(S+(m!=1u?query(1,1,m,1,m-1u):0)-query(1,1,m,m,m)),
		putchar(10);
	}
	return 0;
}
```
:::
## 闲话
:::info[Chips]  
![戒赌宣传图](https://cdn.luogu.com.cn/upload/image_hosting/ejlpkyum.png "Plinko")

~~何尝不是一种 Down Right Chips 呢？~~
:::
