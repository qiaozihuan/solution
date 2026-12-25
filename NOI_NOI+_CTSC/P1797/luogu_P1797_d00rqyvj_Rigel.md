Stern-Brocot 树是一种维护**既约分数**的树状结构。

## 0x00 Stern-Brocot 树的构造

### 0x01 逐层构造

Stern-Brocot 树可以在构造第 $k$ 阶 Stern-Brocot 序列时得到。

第 $0$ 阶 Stern-Brocot 序列：$\dfrac{0}{1},\dfrac{1}{0}$，分别代表 $0,+\infin$。

在第 $k$ 阶 Stern-Brocot 序列每两个相邻的分数 $\dfrac{a}{b},\dfrac{c}{d}$ 之间加入分数 $\dfrac{a+c}{b+d}$，即可得到第 $(k+1)$ 阶 Stern-Brocot 序列。

前几次迭代的结果如下。

$$\frac{0}{1},\frac{1}{0}$$

$$\frac{0}{1},\textcolor{#3498db}{\frac{1}{1}},\frac{1}{0}$$

$$\frac{0}{1},\textcolor{#3498db}{\frac{1}{2}},\frac{1}{1},\textcolor{#3498db}{\frac{2}{1}},\frac{1}{0}$$

$$\frac{0}{1},\textcolor{#3498db}{\frac{1}{3}},\frac{1}{2},\textcolor{#3498db}{\frac{2}{3}},\frac{1}{1},\textcolor{#3498db}{\frac{3}{2}},\frac{2}{1},\textcolor{#3498db}{\frac{3}{1}},\frac{1}{0}$$

将每次迭代新生成的分数连成树状结构，就得到了 Stern-Brocot 树。

![](https://oi-wiki.org/math/number-theory/images/stern-brocot-tree.svg)


图片来自 [OI Wiki](https://oi-wiki.org/)。

---

### 0x02 三元组构造

以三元组 $\left(\dfrac{0}{1},\dfrac{1}{1},\dfrac{1}{0}\right)$ 为根结点。

在每个结点 $\left(\dfrac{a}{b},\dfrac{p}{q},\dfrac{c}{d}\right)$ 后分别添加 $\left(\dfrac{a}{b},\dfrac{a+p}{b+q},\dfrac{p}{q}\right),\left(\dfrac{p}{q},\dfrac{p+c}{q+d},\dfrac{c}{d}\right)$ 作为左右子结点，即可构造出 Stern-Brocot 树。

三元组构造与逐层构造等价。

---

### 0x03 矩阵表示

Stern-Brocot 树上的每个结点都对应一个矩阵 $S=\begin{bmatrix}b&d\\a&c\end{bmatrix}$。

其中，根结点对应单位矩阵 $I=\begin{bmatrix}1&0\\0&1\end{bmatrix}$。

向左子结点移动和向右子结点移动分别对应在当前矩阵的**右边**乘上矩阵：

$$L=\begin{bmatrix}1&1\\0&1\end{bmatrix},R=\begin{bmatrix}1&0\\1&1\end{bmatrix}.$$

每个矩阵对应的分数即为 $f(S)=\dfrac{a+c}{b+d}$。

## 0x10 Stern-Brocot 树的性质

### 0x11 单调性

Stern-Brocot 树上每一层的分数都是单调递增的。

:::info[证明]{open}

利用数学归纳法。

若 $\dfrac{a}{b}<\dfrac{c}{d}$，则有 $\dfrac{a}{b}<\dfrac{a+c}{b+d}<\dfrac{c}{d}$。

归纳起点是 $\dfrac{0}{1}<\dfrac{1}{0}$，单调性显然成立。

:::

---

### 0x12 最简性

Stern-Brocot 树上的分数均为既约分数。

:::info[证明]{open}

我们需要证明每一层相邻的分数 $\dfrac{a}{b},\dfrac{c}{d}$ 都满足：

$$bc-ad=\det\begin{bmatrix}b&d\\a&c\end{bmatrix}=1.$$

同样利用数学归纳法。

根结点处是单位矩阵 $I=\begin{bmatrix}1&0\\0&1\end{bmatrix}$，显然成立。

向下移动时，乘以的矩阵 $L,R$ 的行列式均为 $1$。根据行列式的性质，在下一层同样有：

$$\det\begin{bmatrix}b&b+d\\a&a+c\end{bmatrix}=\det\begin{bmatrix}b+d&d\\a+c&c\end{bmatrix}=1.$$

根据裴蜀定理，可知每个分数的分子与分母必然互素。

:::

---

### 0x13 完全性

Stern-Brocot 树包含了所有正的最简分数。

:::info[证明]{open}

首先 Stern-Brocot 树是二叉搜索树。

若一个正的最简分数 $\dfrac{p}{q}$ 不在 Stern-Brocot 树上，则搜索 $\dfrac{p}{q}$ 的过程无限长。因此我们需要证明任何正的最简分数 $\dfrac{p}{q}$ 均可在有限步骤内被搜索到。

假设现在已经知道 $\dfrac{a}{b}<\dfrac{p}{q}<\dfrac{c}{d}$，那么必然有：

$$\begin{cases}
bp-aq\ge 1,\\
cq-dp\ge 1.
\end{cases}$$

两式分别乘以 $(c+d)$ 与 $(a+b)$：

$$\begin{cases}
(c+d)(bp-aq)\ge c+d,\\
(a+b)(cq-dp)\ge a+b.
\end{cases}$$

两式相加，得：

$$(c+d)(bp-aq)+(a+b)(cq-dp)\ge a+b+c+d$$

$$(bc-ad)(p+q)\ge a+b+c+d.$$

而 $bc-ad=1$，于是：

$$p+q\ge a+b+c+d.$$

每次搜索更深入一层的时候，$a+b+c+d$ 至少增加 $1$，而 $p+q$ 保持不变，因此搜索必然在有限步内完成。

:::

## 0x20 本题思路

### 0x21 ENCODE_PATH

> 给定分数 $\dfrac{p}{q}$，求从 Stern-Brocot 树根走到 $\dfrac{p}{q}$ 的路径。

设现在要查找的分数 $\dfrac{p}{q}$ 落在 $\dfrac{a}{b}$ 与 $\dfrac{c}{d}$ 之间，即左边界为 $\dfrac{a}{b}$，右边界为 $\dfrac{c}{d}$。

向右子结点连续移动 $k$ 次后，右边界保持不动，左边界移至 $\dfrac{a+kc}{b+kd}$。

向左子结点连续移动 $k$ 次后，左边界保持不动，右边界移至 $\dfrac{ka+c}{kb+d}$。

因此，可以直接通过 $\dfrac{a+kc}{b+kd}<\dfrac{p}{q}$ 或 $\dfrac{p}{q}<\dfrac{ka+c}{kb+d}$ 确定向右子结点或左子结点连续移动的次数 $k$。

解得 $k<\dfrac{bp-aq}{cq-dp}$（向右子结点移动）或 $k<\dfrac{cq-dp}{bp-aq}$（向左子结点移动）。

初始时左边界为 $\dfrac{0}{1}$，右边界为 $\dfrac{1}{0}$。

```cpp line-numbers
vp ENC(int x,int y){
	vp ret; // 存储路径 
	ret.clear();
	int a=0,b=1,c=1,d=0; // 初始时左边界为 0/1，右边界为 1/0 
	bool f=1; // f 代表移动的方向，初始时先尝试向右子结点移动 
	while(!(x==a+c&&y==b+d)){ // 若 x==a+c 且 y==b+d，则搜索结束 
		if(f){ // 向右子结点连续移动 
			int k=(b*x-a*y-1)/(c*y-d*x); // k<(b*x-a*y)/(c*y-d*x)，这里取最大值 
			if(!k){f^=1;continue;} // 第一次可能无法向右子结点移动 
			ret.pb(mkp('R',k)); // 记录路径 
			a+=k*c; // 移动至 (a+k*c)/(b+k*d) 
			b+=k*d;
		}else{ // 向左子结点连续移动 
			int k=(c*y-d*x-1)/(b*x-a*y); // k<(c*y-d*x)/(b*x-a*y) 
			ret.pb(mkp('L',k)); // 记录路径 
			c+=k*a; // 移动至 (k*a+c)/(k*b+d) 
			d+=k*b;
		}
		f^=1; // 改变移动方向 
	}
	return ret;
}
```

---

### 0x22 DECODE_PATH

> 给定从 Stern-Brocot 树根出发的路径，求终点结点上的分数 $\dfrac{p}{q}$。

模拟即可。

```cpp line-numbers
pii DEC(vp tmp){
	int a=0,b=1,c=1,d=0; // 树根为 1/1 
	int n=tmp.size();
	for(int i=0;i^n;i++){
		char ch=tmp[i].fi; // 移动方向 
		int k=tmp[i].se; // 移动次数 
		if(ch=='R'){ // 向右子结点连续移动 
			a+=k*c; // 移动至 (a+k*c)/(b+k*d) 
			b+=k*d;
		}else{ // 向左子结点连续移动 
			c+=k*a; // 移动至 (k*a+c)/(k*b+d) 
			d+=k*b;
		}
	}
	return mkp(a+c,b+d); // (a+c)/(b+d) 即为所求 
}
```

---

### 0x23 LCA

> 给定 $\dfrac{a}{b},\dfrac{c}{d}$，求 $\dfrac{a}{b},\dfrac{c}{d}$ 的 LCA 上的分数 $\dfrac{p}{q}$。

分别将 $\dfrac{a}{b},\dfrac{c}{d}$ 进行 ENCODE_PATH 求出路径，再将两条路径的最长公共前缀进行 DECODE_PATH 即可求出 $\dfrac{p}{q}$。

```cpp line-numbers
if(s=="LCA"){
	int a=read(),b=read(),c=read(),d=read();
	vp tmp1=ENC(a,b),tmp2=ENC(c,d); // 分别求出 a/b 与 c/d 的路径 
	vp tt; // 存储两条路径的最长公共前缀 
	tt.clear();
	int n=min(tmp1.size(),tmp2.size());
	for(int i=0;i^n;i++){
		if(tmp1[i]==tmp2[i])tt.pb(tmp1[i]); // 若两条路径中两组移动的方向与次数均相同，则记录此组移动 
		else{
			if(tmp1[i].fi==tmp2[i].fi){ // 两条路径中两组移动的方向相同但次数不同 
				int k=min(tmp1[i].se,tmp2[i].se); // 取移动次数的较小值并记录路径 
				tt.pb(mkp(tmp1[i].fi,k));
			}
			break; // 公共前缀结束 
		}
	}
	pii ans=DEC(tt); // 将两条路径的最长公共前缀解码 
	printf("%lld %lld\n",ans.fi,ans.se);
}
```

---

### 0x24 ANCESTOR

> 给定 $\dfrac{a}{b},k$，求 $\dfrac{a}{b}$ 到根的链上深度为 $k$ 的结点所对应的分数 $\dfrac{p}{q}$。若不存在，输出 `-1`。

先将 $\dfrac{a}{b}$ 进行 ENCODE_PATH 求出路径，再将路径的前 $k$ 次移动进行 DECODE_PATH 即可求出 $\dfrac{p}{q}$。

```cpp line-numbers
if(s=="ANCESTOR"){
	int dep=read(),a=read(),b=read();
	vp tmp=ENC(a,b); // 求出 a/b 的路径 
	vp tt; // 存储路径的前 dep 次移动 
	tt.clear();
	int cnt=0; // 存储移动次数 
	int n=tmp.size();
	for(int i=0;i^n;i++){
		if(cnt+tmp[i].se<=dep){ // 完成这组移动后总移动次数 <= dep 
			cnt+=tmp[i].se; // 记录移动次数 
			tt.pb(tmp[i]); // 记录移动路径 
		}
		else{ // 完成这组移动后总移动次数 > dep 
			int k=dep-cnt; // 求出剩余移动次数 k 
			if(k)tt.pb(mkp(tmp[i].fi,k)); // 若 k>0，则记录移动路径 
			cnt=dep; 
			break;
		}
	}
	if(cnt<dep){ // 若 a/b 的路径长度 < dep，则无解 
		printf("-1\n");
		return;
	}
	pii ans=DEC(tt); // 将路径的前 dep 次移动解码 
	printf("%lld %lld\n",ans.fi,ans.se);
}
```

---

### 0x25 RANGE

> 给定 $\dfrac{p}{q}$，记在 Stern-Brocot 树中，$\dfrac{p}{q}$ 的子树中的所有分数构成的集合为 $S$，求 $\inf S=\dfrac{a}{b}$ 和 $\sup S=\dfrac{c}{d}$。
> 
> 特别地，对于 $0$，输出 `0 1`；对于 $+\infin$，输出 `1 0`。

$\inf S$ 与 $\sup S$ 实际上就是三元组构造中 $\dfrac{p}{q}$ 所对应的三元组 $\left(\dfrac{a}{b},\dfrac{p}{q},\dfrac{c}{d}\right)$ 中的 $\dfrac{a}{b}$ 与 $\dfrac{c}{d}$。

运用类似于 ENCODE_PATH 的方法即可求出 $\dfrac{a}{b}$ 与 $\dfrac{c}{d}$。

```cpp line-numbers
node RANGE(int x,int y){ // 原理同 ENC() 
	int a=0,b=1,c=1,d=0;
	bool f=1;
	while(!(x==a+c&&y==b+d)){
		if(f){
			int k=(b*x-a*y-1)/(c*y-d*x);
			if(!k){f^=1;continue;}
			a+=k*c;
			b+=k*d;
		}else{
			int k=(c*y-d*x-1)/(b*x-a*y);
			c+=k*a;
			d+=k*b;
		}
		f^=1;
	}
	return (node){a,b,c,d}; // a/b 与 c/d 即为所求 
}
```

## 0x30 Code

```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define pci pair<char,int>
#define vp vector<pci>
#define pb push_back
#define mkp make_pair
#define fi first
#define se second

using namespace std;

int T;

string s;

struct node{
	int a,b,c,d;
};

inline int read(){
	int ret=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9')ret=ret*10+(ch&15),ch=getchar();
	return ret*f;
}

inline char read1(){ // 保险的字符读入 
	char ch=getchar();
	while(ch!='L'&&ch!='R')ch=getchar();
	return ch;
}

vp ENC(int x,int y){
	vp ret; // 存储路径 
	ret.clear();
	int a=0,b=1,c=1,d=0; // 初始时左边界为 0/1，右边界为 1/0 
	bool f=1; // f 代表移动的方向，初始时先尝试向右子结点移动 
	while(!(x==a+c&&y==b+d)){ // 若 x==a+c 且 y==b+d，则搜索结束 
		if(f){ // 向右子结点连续移动 
			int k=(b*x-a*y-1)/(c*y-d*x); // k<(b*x-a*y)/(c*y-d*x)，这里取最大值 
			if(!k){f^=1;continue;} // 第一次可能无法向右子结点移动 
			ret.pb(mkp('R',k)); // 记录路径 
			a+=k*c; // 移动至 (a+k*c)/(b+k*d) 
			b+=k*d;
		}else{ // 向左子结点连续移动 
			int k=(c*y-d*x-1)/(b*x-a*y); // k<(c*y-d*x)/(b*x-a*y) 
			ret.pb(mkp('L',k)); // 记录路径 
			c+=k*a; // 移动至 (k*a+c)/(k*b+d) 
			d+=k*b;
		}
		f^=1; // 改变移动方向 
	}
	return ret;
}

pii DEC(vp tmp){
	int a=0,b=1,c=1,d=0; // 树根为 1/1 
	int n=tmp.size();
	for(int i=0;i^n;i++){
		char ch=tmp[i].fi; // 移动方向 
		int k=tmp[i].se; // 移动次数 
		if(ch=='R'){ // 向右子结点连续移动 
			a+=k*c; // 移动至 (a+k*c)/(b+k*d) 
			b+=k*d;
		}else{ // 向左子结点连续移动 
			c+=k*a; // 移动至 (k*a+c)/(k*b+d) 
			d+=k*b;
		}
	}
	return mkp(a+c,b+d); // (a+c)/(b+d) 即为所求 
}

node RANGE(int x,int y){ // 原理同 ENC() 
	int a=0,b=1,c=1,d=0;
	bool f=1;
	while(!(x==a+c&&y==b+d)){
		if(f){
			int k=(b*x-a*y-1)/(c*y-d*x);
			if(!k){f^=1;continue;}
			a+=k*c;
			b+=k*d;
		}else{
			int k=(c*y-d*x-1)/(b*x-a*y);
			c+=k*a;
			d+=k*b;
		}
		f^=1;
	}
	return (node){a,b,c,d}; // a/b 与 c/d 即为所求 
}

void _solve(){
	cin>>s;
	if(s=="ENCODE_PATH"){
		int p=read(),q=read();
		vp ans=ENC(p,q); // 求出 p/q 的路径 
		int n=ans.size();
		printf("%lld ",n);
		for(int i=0;i^n;i++)printf("%c %lld ",ans[i].fi,ans[i].se);
		printf("\n");
	}
	if(s=="DECODE_PATH"){
		vp tmp;
		tmp.clear();
		int n=read();
		for(int i=0;i^n;i++){
			char ch=read1();
			int k=read();
			tmp.pb(mkp(ch,k));
		}
		pii ans=DEC(tmp); // 将路径解码 
		printf("%lld %lld\n",ans.fi,ans.se);
	}
	if(s=="LCA"){
		int a=read(),b=read(),c=read(),d=read();
		vp tmp1=ENC(a,b),tmp2=ENC(c,d); // 分别求出 a/b 与 c/d 的路径 
		vp tt; // 存储两条路径的最长公共前缀 
		tt.clear();
		int n=min(tmp1.size(),tmp2.size());
		for(int i=0;i^n;i++){
			if(tmp1[i]==tmp2[i])tt.pb(tmp1[i]); // 若两条路径中两组移动的方向与次数均相同，则记录此组移动 
			else{
				if(tmp1[i].fi==tmp2[i].fi){ // 两条路径中两组移动的方向相同但次数不同 
					int k=min(tmp1[i].se,tmp2[i].se); // 取移动次数的较小值并记录路径 
					tt.pb(mkp(tmp1[i].fi,k));
				}
				break; // 公共前缀结束 
			}
		}
		pii ans=DEC(tt); // 将两条路径的最长公共前缀解码 
		printf("%lld %lld\n",ans.fi,ans.se);
	}
	if(s=="ANCESTOR"){
		int dep=read(),a=read(),b=read();
		vp tmp=ENC(a,b); // 求出 a/b 的路径 
		vp tt; // 存储路径的前 dep 次移动 
		tt.clear();
		int cnt=0; // 存储移动次数 
		int n=tmp.size();
		for(int i=0;i^n;i++){
			if(cnt+tmp[i].se<=dep){ // 完成这组移动后总移动次数 <= dep 
				cnt+=tmp[i].se; // 记录移动次数 
				tt.pb(tmp[i]); // 记录移动路径 
			}
			else{ // 完成这组移动后总移动次数 > dep 
				int k=dep-cnt; // 求出剩余移动次数 k 
				if(k)tt.pb(mkp(tmp[i].fi,k)); // 若 k>0，则记录移动路径 
				cnt=dep; 
				break;
			}
		}
		if(cnt<dep){ // 若 a/b 的路径长度 < dep，则无解 
			printf("-1\n");
			return;
		}
		pii ans=DEC(tt); // 将路径的前 dep 次移动解码 
		printf("%lld %lld\n",ans.fi,ans.se);
	}
	if(s=="RANGE"){
		int p=read(),q=read();
		node ans=RANGE(p,q);
		printf("%lld %lld %lld %lld\n",ans.a,ans.b,ans.c,ans.d);
	}
}

signed main(){
	T=read();
	while(T--)_solve();
	return 0;
}
```

## 0xFF 参考文献

本文参考了一篇资料 $^{\textup{\textmd{\textsf{[1]}}}}$。

[1] OI Wiki. Stern–Brocot 树与 Farey 序列[DB/OL]. (2025-08-11)[2025-12-17]. https://oi-wiki.org/math/number-theory/stern-brocot/.

---

**版权声明**：本文中 **0x00 Stern-Brocot 树的构造**、**0x10 Stern-Brocot 树的性质**与 **0x21 ENCODE_PATH** 参考自 [OI Wiki](https://oi-wiki.org/)，其内容在 **[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)** 协议之条款下提供。本文亦采用 **[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)** 协议发布。
