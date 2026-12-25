有意思的性质题。  

首先，我们不关心餐厅的标号，我们只关心数量。 

然后，一种推荐序列不合法，要么总推荐餐厅数不等于 $n-1$，要么推荐过程中列表空了，但是餐厅还没有被推荐完，无法进行下去。  

如果做前缀和 $s_r = \sum_{i=1}^{r}a_i$，从这个位置以后列表空了等价于 $s_r \lt i$，即总推荐餐厅数小于去过了的餐厅数。  

这里有一个常见的 trick，将前缀和 $s_r$ 和其下标 $r$ 比较大小，可以将原序列元素 $a_i$ 全部减 $1$，则等价于将 $s_r$ 和 $0$ 比较大小。  

那推荐序列合法就等价于前缀和非负，并且此时 $s_n = -1$，但我们可以忽略它，因为作为结尾本来列表就应为空。    

然后考虑位移条件，记 $f(i)$ 为 $s_i$ 位移后对应的前缀和，注意到位移 $x$ 位有：

$
f(i) = 
\begin{cases} 
s_n-s_x+s_i, & i \geq x \\  
s_i-s_x,  & x < i        
\end{cases}
$

不妨忽略 $f(x)$，因为其位于序列的最后一位。  

然后考虑前缀和非负的条件，由于 $s_n = -1$，所以 $f(i) = s_i-s_x-[i \geq x]$，那么前缀和非负等价于 $s_x$ 应该是所有前缀和中的最小值，并且对于所有右边的前缀和，它是严格最小值。  

即 $s_x$ 应该是多个最小值位置最左的。  

交换 $b_x$ 和 $b_y$（默认 $x \lt y$）等价于对区间 $[x,y-1]$ 加上 $b_y-b_x$，前缀区间和后缀区间的前缀和均不受影响。  

区间加和最左最小值可以用线段树维护。  

注意如果 $s_n \not= -1$ 那么直接按空集输出即可。  

代码：
```cpp
#include <cstdio>
#include <queue>
#include <vector>
#include <algorithm>
#define FOR(i,a,b) for(int i = (a);i <= (b);++i)
#define REP(i,a,b) for(int i = (a);i >= (b);--i) 
#define GO(x) for(int i = h[x],y = e[i];i;y = e[i=ne[i]])
static char stkk[200];
typedef long long ll;
inline void output(int x){
	if(!x)return putchar('0'),void();
	if(x<0)x = ~x+1,putchar('-');
	int top = 0;
	for(;x;stkk[++top]=x%10^48,x/=10);
	for(;top;putchar(stkk[top--]));
}
inline void readx(int &x){
	x = 0;int y = 1;char c = getchar();
	for(;c<48||c>58;c = getchar())if(c=='-')y = -1;
	for(;c>=48&&c<=58;c = getchar())x = (x<<1)+(x<<3)+(c^48);
	x *= y;
}
const int N = 5e5+10,nf = 1e9+10;
struct D{
	ll mi[N<<2],ad[N<<2];
	int pos[N<<2];
	#define ls (x<<1)
	#define rs (x<<1|1)
	#define mid ((l+r)>>1)
	inline void pushup(int x){
		if(mi[ls]<=mi[rs])mi[x] = mi[ls],pos[x] = pos[ls];
		else mi[x] = mi[rs],pos[x] = pos[rs];
	}
	void bd(int x,int l,int r){
		if(l==r)return pos[x]=l,void();
		bd(ls,l,mid),bd(rs,mid+1,r);
		pushup(x);
	}
	void add_ta(int x,int d){ad[x]+=d,mi[x]+=d;}
	inline void pushdown(int x){if(ad[x])add_ta(ls,ad[x]),add_ta(rs,ad[x]),ad[x] = 0;}
	void my(int x,int l,int r,int pl,int pr,int d){
		if(r<pl||l>pr)return;
		if(pl<=l&&r<=pr)return add_ta(x,d),void();
		pushdown(x);
		my(ls,l,mid,pl,pr,d),my(rs,mid+1,r,pl,pr,d);
		pushup(x);
	}
	#undef ls
	#undef rs
	#undef mid
}t;
static int a[N],n,m;
inline void P(){output(1),putchar(' '),output(t.pos[1]%n),putchar(10);}
signed main(){
	readx(n),readx(m);int sum = 0;
	t.bd(1,1,n);
	FOR(i,1,n)readx(a[i]),t.my(1,1,n,i,n,--a[i]),sum+=a[i];
	if(sum!=-1){
		FOR(i,1,m+1)puts("0 0");
		return 0;
	}
	P();
	int x,y;
	while(m--){
		readx(x),readx(y);
		if(++x>++y)std::swap(x,y);
		if(x!=y)t.my(1,1,n,x,y-1,a[y]-a[x]);
		std::swap(a[x],a[y]);
		P();
	}
	return 0;
}
````
