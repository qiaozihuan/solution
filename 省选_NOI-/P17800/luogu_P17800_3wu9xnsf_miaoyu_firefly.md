# P17800 [CXOI R7-D] 使一颗心不免哀伤

记 $\oplus$ 为异或。下文记

$$
S=1\oplus2\oplus\cdots\oplus n,
$$

并设 $M$ 是严格大于 $n$ 的最小 $2$ 的幂，即 $M=2^{\lfloor\log_2 n\rfloor+1}$。

---

## 必要条件

先看两个很直接的限制。

所有点的编号都小于 $M$，若干个小于 $M$ 的数异或后仍然小于 $M$，因此必须有

$$
x<M.
$$

再考虑 $n=2^k$ 的情况。第 $k$ 位只在编号 $n$ 中出现。树中任意一个点都属于某条根到叶路径，所以一定存在一条路径经过 $n$。这条路径的异或和第 $k$ 位为 $1$，故 $x$ 的第 $k$ 位也必须为 $1$，也就是

$$
n=2^k,\ x<n\quad\Longrightarrow\quad\text{无解}.
$$

还有一个构造时容易忽略的性质：一个点不可能同时有两个叶子儿子。设这两个叶子是 $a,b$，从根到该点的异或和为 $q$，则

$$
q\oplus a=q\oplus b=x,
$$

从而 $a=b$，矛盾。

小数据单独处理即可。$n=2$ 时树只能是一条链，答案只能是 $1\oplus2=3$；$n=3$ 时若根取中点会出现两个叶子儿子，所以仍只能取链，答案为 $1\oplus2\oplus3=0$。

最后的判定为

$$
\text{有解}\iff
\begin{cases}
x=S, & n\le3,\\[4pt]
x<M\text{ 且 }(n\text{ 不是 }2\text{ 的幂或 }x\ge n), & n\ge4.
\end{cases}
$$

下面给出构造，也说明这些条件充分。

---

## 构造

设根为 $r$。如果在某个点下面接上一条链，而接入位置之前的路径异或和为 $p$，那么这条链上所有编号的异或和必须是

$$
x\oplus p.
$$

这就是后面不断使用的条件。令

$$
y=r\oplus x.
$$

那么直接挂在根下面的链，编号异或和应当为 $y$。

### $x=S$

这一种最简单，直接输出

```text
1 -> 2 -> 3 -> ... -> n
```

唯一一条根到叶路径经过所有点，其异或和就是 $S$。

### $S\in[1,n]$

取 $S$ 作为根，令 $y=S\oplus x$。在 $[1,n]\setminus\{S\}$ 中找一个非空真子集 $A$，满足

$$
\bigoplus_{a\in A}a=y.
$$

其余点记为 $B$。由于除根外所有点的异或和为 $S\oplus S=0$，有

$$
\bigoplus_{b\in B}b=\bigoplus_{a\in A}a=y.
$$

把 $A,B$ 分别按任意顺序连成两条链，链头都接到根上。任意一条叶子路径的异或和均为

$$
S\oplus y=S\oplus(S\oplus x)=x.
$$

### $S\notin[1,n]$

此时不能只在根下面并列挂若干条链。设这些链的异或和都为 $y$，若一共有 $g$ 条，则所有点的异或和只能是 $r$ 或 $x$，与当前的 $S$ 不符。因此需要让其中一个分支继续分叉。

使用下面这个形状。其中 $y$ 这条叶边和中间的 $w$ 都可以不存在：

```text
r -- y(叶，可选)
|
w(可选) -- v -- 链 A
              |
              └-- 链 B
```

设从 $r$ 到 $v$ 之间（不含 $r$）的编号异或为 $T$。若两条分支链的异或和都为 $z$，则全体编号的异或为

$$
S=r\oplus[y]\oplus T.
$$

代码枚举根 $r$，以及中间是否插入一个点 $w$。这样 $T$、$z$ 都能确定：

- 有 $y$ 叶子时，$y=r\oplus x$，$T=S\oplus x$，$z=r\oplus S$；
- 没有 $y$ 叶子时，$T=S\oplus r$，$z=S\oplus x$。

之后令 $v=T$，或者选一个未使用的 $w$ 并令 $v=T\oplus w$。只要所有编号不冲突，就在剩余点中找一条异或和为 $z$ 的链 $A$，其他点全部放进 $B$。

这是合法的，因为 $r\oplus[y]\oplus T=S$，故 $A,B$ 的总异或为 $0$。既然 $\bigoplus A=z$，自然也有 $\bigoplus B=z$。另外，$v$ 下方两条链的目标异或都是 $z$，而可选叶子 $y$ 也满足 $r\oplus y=x$。

### 有关 get(w,a)

在尚未使用的编号中找一个异或和为 $w$ 的非空真子集。找到的编号写入数组 `a`，返回集合大小；找不到则返回 `0`。代码只需尝试两种：

1. 若 $w$ 可用，直接取 $\{w\}$；
2. 否则枚举 $a$，取 $\{a,a\oplus w\}$。

第二种能用时两个数一定不同，因为这里 $w\ne0$。映射 $a\mapsto a\oplus w$ 在 $[0,M)$ 上成对出现；再结合外层对 $r,w$ 的枚举，就能避开已经占用的常数个编号。

---

## 正确性和复杂度

构造中每个点只会被放入一条链，且除根外每个点只连接一次父亲，所以得到的是一棵树。所有编号恰好被分到主链、可选叶子和两条分支链中，不会重复或遗漏。

上面的推导已经验证了所有叶子路径的异或和都是 $x$。同时，两个分支若都只含一个点，就会要求两个不同编号都等于同一个 $z$；因此不会出现一个点拥有两个叶子儿子的情况。

每次尝试和 `get` 都是线性的，外层枚举次数为常数，因此单组复杂度为 $O(n)$，空间复杂度为 $O(n)$。

---

## 四、参考代码
:::success[AC代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,x,s,fa[N],cnt;
bool vis[N];

int xo(int n){
	int t=n&3;
	return t==0?n:t==1?1:t==2?n+1:0;
}
bool ok(int x){
	return x>=1&&x<=n&&!vis[x];
}
void add(int x){
	if(!vis[x]) vis[x]=1,--cnt;
}
void del(int x){
	if(vis[x]) vis[x]=0,++cnt;
}

int get(int x,int a[]){
	if(cnt<2) return 0;
	if(ok(x)) return a[0]=x,1;
	if(cnt<3) return 0;
	for(int i=1;i<=n;i++) if(!vis[i]){
		int j=i^x;
		if(i!=j&&ok(j)) return a[0]=i,a[1]=j,2;
	}
	return 0;
}

void clr(){
	for(int i=0;i<=n;i++) fa[i]=vis[i]=0;
	vis[0]=1,cnt=n;
}
void link(int a[],int m,int f){
	fa[a[0]]=f;
	for(int i=1;i<m;i++) fa[a[i]]=a[i-1];
}
void path(){
	fa[1]=0;
	for(int i=2;i<=n;i++) fa[i]=i-1;
}

bool work1(){
	int r=s,y=s^x,a[3],b[N],la,lb=0;
	add(r);
	if(!(la=get(y,a))) return del(r),0;
	for(int i=0;i<la;i++) add(a[i]);
	for(int i=1;i<=n;i++) if(!vis[i]) b[lb++]=i;
	if(!lb){
		del(r);
		for(int i=0;i<la;i++) del(a[i]);
		return 0;
	}
	fa[r]=0,link(a,la,r),link(b,lb,r);
	return 1;
}

bool work2(){
	int R=max(n,40),W=max(n,10);
	for(int o=1;o>=0;o--){
		int cr=0;
		for(int r=1;r<=n&&cr<R;r++){
			int y=-1,t,z;
			if(o){
				y=r^x;
				if(y<1||y>n||y==r) continue;
				t=s^x,z=r^s;
			}else t=s^r,z=x^s;
			cr++;
			int cw=0;
			for(int w=0;w<=n&&cw<W;w++){
				if(w){
					if(w==r||(o&&w==y)||(t^w)<1||(t^w)>n) continue;
				}else if(t<1||t>n) continue;
				cw++;
				int v=w?(t^w):t;
				if(v==r||(o&&v==y)||(w&&v==w)) continue;
				add(r); if(o) add(y); add(v); if(w) add(w);
				int a[3],b[N],la=get(z,a),lb=0;
				if(la){
					for(int i=0;i<la;i++) add(a[i]);
					for(int i=1;i<=n;i++) if(!vis[i]) b[lb++]=i;
					if(lb){
						fa[r]=0;
						if(o) fa[y]=r;
						int p=r;
						if(w) fa[w]=r,p=w;
						fa[v]=p,link(a,la,v),link(b,lb,v);
						return 1;
					}
					for(int i=0;i<la;i++) del(a[i]);
				}
				del(r); if(o) del(y); del(v); if(w) del(w);
			}
		}
	}
	return 0;
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	int T;
	cin>>T;
	while(T--){
		cin>>n>>x;
		s=xo(n);
		int m=1;
		while(m<=n) m<<=1;
		bool p=(n&(n-1))==0;
		bool f=n<=3?x==s:x<m&&!(p&&x<n);
		if(!f){
			cout<<"No\n";
			continue;
		}
		clr();
		bool g=0;
		if(x==s) path(),g=1;
		if(!g&&s>=1&&s<=n) g=work1();
		if(!g) g=work2();
		if(!g){
			cout<<"No\n";
			continue;
		}
		cout<<"Yes\n";
		for(int i=1;i<=n;i++) cout<<fa[i]<<" \n"[i==n];
	}
	return 0;
}
```
