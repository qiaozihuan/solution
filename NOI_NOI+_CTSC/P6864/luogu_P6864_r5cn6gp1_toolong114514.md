## 解题思路
首先考虑无修改的情况。

记答案为 $ans$。

不难看出，对于某次 $2$ 操作，只会让答案 $+1$，即 $ans\to ans+1$。对于此后紧跟的若干次 $2$ 操作，其造成的贡献与这个 $1$ 操作之前的部分无关。
::::info[证明]
对于一个括号序列 $(S)$，如果尝试取出一段包含左端点或右端点的子串，且不是它本身，一定会有 “$($” 或 “$)$”剩余（来自最外层的那对括号）。
::::
也就是说，我们可以根据操作 $2$ 对整个操作序列进行分层，每层的最左端为操作 $2$ 生成的括号序列 $(S)$。

不妨定义 $cnt$ 为当前层（也是最外层）中的“$()$”个数（忽略左端 $(S)$ 内的 $S$，理由同上）。

对于一次操作 $2$ 显然有 $cnt\to 1$。

对于一个操作 $1$，以其增加的“$()$”为美丽子串右部，显然只有前面的 $cnt$ 个端点可以搭配，再加上它本身。同时，当前层中的“$()$”个数也增加了 $1$。

形式化的表示为：$ans\to ans+cnt+1,cnt\to cnt+1$。

据此编写代码，可以通过 subtask 4。

接下来考虑有修改的情况。

对于一次操作 $3$，其本质为撤销或恢复序列中某个操作 $1$ 或 $2$。下一次是撤销还是恢复可以在每次操作 $3$ 后改标记。
### Solution 1
注意到两种操作均可用矩阵表达。

我们在更新中需要用到 $ans$ 和 $cnt$ 互相转化，所以矩阵一定含这两个元素，且在同一行。

但是只有这两项没法构造出 $+1$，可以在同一行补上一个元素 $1$ 解决这个问题。

那么初始矩阵为 $\begin{bmatrix}ans&cnt&1\end{bmatrix}$。

我们记操作 $1$ 的变化矩阵为 $X_1$，那么有：
$$\begin{bmatrix}ans&cnt&1\end{bmatrix}\times X_1=\begin{bmatrix}ans+cnt+1&cnt+1&1\end{bmatrix}$$

解得 $X_1=\begin{bmatrix}1&0&0\\1&1&0\\1&1&1\end{bmatrix}$，恰好是一个下三角矩阵。

我们记操作 $2$ 的变化矩阵为 $X_2$，那么有：
$$\begin{bmatrix}ans&cnt&1\end{bmatrix}\times X_2=\begin{bmatrix}ans+1&1&1\end{bmatrix}$$

解得 $X_2=\begin{bmatrix}1&0&0\\0&0&0\\1&1&1\end{bmatrix}$。

对于当前操作序列中（默认长为 $n$）暂无变化的地方，可以用 $3\times3$ 的[单位矩阵](https://baike.baidu.com/item/%E5%8D%95%E4%BD%8D%E7%9F%A9%E9%98%B5/8540268)填满。

那么对于操作 $3$，就是把操作序列中对应位置的变化矩阵修改成 $X_1$、$X_2$ 或 $3\times3$ 的单位矩阵。

每次操作完，将初始矩阵与整个操作序列的矩阵表示的乘积相乘，就可以得出当前美丽子串数目。

用线段树维护矩阵乘积，支持单点修改和全局查询是容易的。

时间复杂度 $O(3^3\cdot n\log{n})$，$3^3$ 为矩阵乘法的常数。
### Solution 2
对于（恢复）进行或撤销操作 $1$，不会改变操作序列的分层，只会在同一层产生对美丽子串数的影响。

对于（恢复）进行或撤销操作 $2$，相当于分解一层或合并两层，只会对跨越操作 $2$ 所在位置的美丽子串产生影响。

可以用线段树维护分层的相关信息。

时间复杂度应该是 $O(n\log{n})$。

~~但是我比赛时用这个思路没有调出来~~。
## 参考代码
是 Solution 1 的代码。

Solution 2 的代码以后再补。
```cpp
#include<iostream>
using namespace std;
const int N=3e5+10;
#define ll long long
struct ccf{
	int r,c;
	ll cont[4][4];
	friend ccf operator*(ccf a,ccf b){
		ccf res;
		res.r=a.r,res.c=b.c;
		for(int i=1;i<=res.r;i++){
			for(int j=1;j<=res.c;j++){
				res.cont[i][j]=0;
				for(int k=1;k<=a.c;k++){
					res.cont[i][j]+=a.cont[i][k]*b.cont[k][j];
				}
			}
		}
		return res;
	}
}mrx_const,op1,op2,sta;
struct node{
	int l,r;
	ccf fac;
}tree[4*N];
void push_up(int pos){
	tree[pos].fac=tree[pos*2].fac*tree[pos*2+1].fac;
}
void build(int pos,int lft,int rgt){
	tree[pos].l=lft;
	tree[pos].r=rgt;
	tree[pos].fac=mrx_const;
	if(lft==rgt) return;
	int mid=(lft+rgt)/2;
	build(pos*2,lft,mid);
	build(pos*2+1,mid+1,rgt);
}
void upd(int pos,int dot,ccf x){
	if(tree[pos].r<dot||dot<tree[pos].l) return;
	if(tree[pos].l==tree[pos].r){
		tree[pos].fac=x;
		return;
	}
	upd(pos*2,dot,x);
	upd(pos*2+1,dot,x);
	push_up(pos);
}
int n;
struct zyh{
	int op,xx;
}lqr[N];
bool vst[N];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	mrx_const.r=mrx_const.c=op1.r=op1.c=op2.r=op2.c=sta.c=3;
	sta.r=1;
	mrx_const.cont[1][1]=mrx_const.cont[2][2]=mrx_const.cont[3][3]=1;
	op1.cont[1][1]=op1.cont[2][1]=op1.cont[3][1]=op1.cont[2][2]=op1.cont[3][2]=op1.cont[3][3]=1;
	op2.cont[1][1]=op2.cont[3][1]=op2.cont[3][2]=op2.cont[3][3]=1;
	sta.cont[1][1]=sta.cont[1][2]=sta.cont[1][3]=1;
	cin>>n;
	build(1,1,n);
	for(int i=1;i<=n;i++){
		cin>>lqr[i].op;
		if(lqr[i].op==3){
			cin>>lqr[i].xx;
			if(lqr[lqr[i].xx].op==3) lqr[i].xx=lqr[lqr[i].xx].xx;
		}
	}
	for(int i=1;i<=n;i++){
		if(lqr[i].op==1) upd(1,i,op1);
		else if(lqr[i].op==2) upd(1,i,op2);
		else{
			if(lqr[lqr[i].xx].op==1){
				if(!vst[lqr[i].xx]) upd(1,lqr[i].xx,mrx_const);
				else upd(1,lqr[i].xx,op1);
			}else{
				if(!vst[lqr[i].xx]) upd(1,lqr[i].xx,mrx_const);
				else upd(1,lqr[i].xx,op2);
			}
			vst[lqr[i].xx]=!vst[lqr[i].xx];
		}
		cout<<(sta*tree[1].fac).cont[1][1]<<'\n'; 
	}
	return 0;
}
```
[本代码可以通过洛谷评测](https://www.luogu.com.cn/record/228977041)

Written by [toolong114514](/user/477821) on 2025/8/5.
