# P6707 [COCI2010-2011#7] UPIT 题解
## 题面大意
[传送门。](https://www.luogu.com.cn/problem/P6707)

简要用人话说一下操作 2：给序列中的一个区间加上一个首项为 $x$，公差也为 $x$ 的等差数列。
## 解题思路
注意到操作中有区间查询与区间插入，考虑用平衡树维护。

虽然我们可以直接在原序列上区间加等差数列，但是我们可以用更简便的形式维护：将原序列变为差分数组维护。

接下来说明如何在平衡树上维护与查询差分数组。

### 原序列上的区间查询
单个差分数组无法直接在正确的时间复杂度内求出原序列的区间和，我们要引入新的信息。

先假设原序列为 $a$，$a$ 的差分序列为 $a'$。

特别地，我们认为 $a_0=a'_0=0$。

还记得学树状数组维护差分时是怎么处理原序列上的区间和查询吗？

存在下列推导：

$$\sum_{i=l}^{r}a_i=\sum_{i=l}^{r}\sum_{j=1}^{i}a'_j=\sum_{i=l}^{r}(r-i+1)a'_i$$

我们只需维护 $\sum a'_i$ 和 $\sum i\cdot a'_i$ 就可以根据上式做原序列的区间查询了。
### 区间覆盖
记要修改成的数为 $x$，区间为 $[l,r]$。

那么让 $a'_l\gets x-a_{l-1}$，$a'_{l+1},\cdots a'_r\gets 0$，$a'_{r+1}\gets a_{r+1}-x$ 即可。
### 区间加等差数列
记首项与公差为 $x$，区间为 $[l,r]$。

对于 $a'_l,\cdots,a'_r$，全部加上 $x$，并让 $a'_{r+1}\gets a_{r+1}-(r-l+1)x$ 即可。
### 实现细节
本人选择使用 FHQ-Treap 实现平衡树。

为了便于平衡树的分裂与合并，我们要对节点的信息做一些小改动。

$\sum a_i$ 维持原意不变，规定 $\sum i\cdot a'_i$ 中，$i$ 为当前节点的子树所表示的序列的元素排名，并额外维护 $\sum i$。

这样在分裂与合并时，可以容易地推导。

注意到当前节点表示形如 $[1,k]$ 的区间信息时，它就表示原有的 $\sum a'_i$ 和 $\sum i\cdot a'_i$。

插入数字的时候，要插入的是该数与前一项 $a$ 的差，并相应修改后一项的 $a'$。

还有些细节在代码里，就不多说了。
## 参考代码

```cpp
#include<iostream>
#include<cstdlib>
#include<ctime>
using namespace std;
#define int long long
#define lson(pos) treap[pos].lson
#define rson(pos) treap[pos].rson
const int N=2e6+10;
struct node{
	int lson,rson,val,pri,sum1,sum2,sum3,laz1,laz2,siz;
	bool have_laz2;
}treap[N];
int cnt,root;
int build_new(int x){
	cnt++;
	treap[cnt].pri=rand();
	treap[cnt].val=treap[cnt].sum1=treap[cnt].sum2=x;
	treap[cnt].sum3=treap[cnt].siz=1;
	return cnt;
}
void push_up(int pos){
	treap[pos].siz=treap[lson(pos)].siz+treap[rson(pos)].siz+1;
	treap[pos].sum1=treap[lson(pos)].sum1+treap[rson(pos)].sum1+treap[pos].val;
	treap[pos].sum2=0;
	treap[pos].sum2+=treap[lson(pos)].sum2;
	treap[pos].sum2+=(treap[lson(pos)].siz+1)*treap[pos].val;
	treap[pos].sum2+=treap[rson(pos)].sum2+(treap[lson(pos)].siz+1)*treap[rson(pos)].sum1;
	treap[pos].sum3=0;
	treap[pos].sum3+=treap[lson(pos)].sum3;
	treap[pos].sum3+=treap[lson(pos)].siz+1;
	treap[pos].sum3+=treap[rson(pos)].sum3+treap[rson(pos)].siz*(treap[lson(pos)].siz+1);
}
void push_down(int pos){
	if(treap[pos].have_laz2){
		treap[lson(pos)].sum1=treap[lson(pos)].siz*treap[pos].laz2;
		treap[lson(pos)].sum2=treap[lson(pos)].sum3*treap[pos].laz2;
		treap[rson(pos)].sum1=treap[rson(pos)].siz*treap[pos].laz2;
		treap[rson(pos)].sum2=treap[rson(pos)].sum3*treap[pos].laz2;
		treap[lson(pos)].laz1=treap[rson(pos)].laz1=0;
		treap[lson(pos)].laz2=treap[rson(pos)].laz2=treap[pos].laz2;
		treap[lson(pos)].val=treap[rson(pos)].val=treap[pos].laz2;
		treap[lson(pos)].have_laz2=treap[rson(pos)].have_laz2=true;
		treap[pos].have_laz2=false;
	}
	treap[lson(pos)].sum1+=treap[lson(pos)].siz*treap[pos].laz1;
	treap[lson(pos)].sum2+=treap[lson(pos)].sum3*treap[pos].laz1;
	treap[rson(pos)].sum1+=treap[rson(pos)].siz*treap[pos].laz1;
	treap[rson(pos)].sum2+=treap[rson(pos)].sum3*treap[pos].laz1;
	treap[lson(pos)].val+=treap[pos].laz1;treap[rson(pos)].val+=treap[pos].laz1;
	treap[lson(pos)].laz1+=treap[pos].laz1;treap[rson(pos)].laz1+=treap[pos].laz1;
	treap[pos].laz1=0;	
}
void split(int pos,int &l,int &r,int x){
	if(!pos){
		l=r=0;
		return;
	}
	push_down(pos);
	if(treap[lson(pos)].siz+1<=x){
		l=pos;
		split(rson(pos),rson(pos),r,x-treap[lson(pos)].siz-1);	
	}else{
		r=pos;
		split(lson(pos),l,lson(pos),x);
	}
	push_up(pos);
}
int mgr(int l,int r){
	if(!l||!r) return l|r;
	if(treap[l].pri<treap[r].pri){
		push_down(l);
		rson(l)=mgr(rson(l),r);
		push_up(l);
		return l;
	}else{
		push_down(r);
		lson(r)=mgr(l,lson(r));
		push_up(r);
		return r;
	}
}
int rt1,rt2,rt3,rt4,rt5;
void upd1(int ll,int rr,int x){
	if(ll>rr) return;
	split(root,rt1,rt3,rr);
	split(rt1,rt1,rt2,ll-1);
	treap[rt2].val=treap[rt2].laz2=x;
	treap[rt2].have_laz2=true;
	treap[rt2].sum1=treap[rt2].siz*x;
	treap[rt2].sum2=treap[rt2].sum3*x;
	treap[rt2].laz1=0;
	root=mgr(mgr(rt1,rt2),rt3);
}
void upd2(int ll,int rr,int x){
	if(ll>rr) return;
	split(root,rt1,rt2,rr);
	split(rt1,rt1,rt3,ll-1);
	treap[rt3].val+=x;
	treap[rt3].sum1+=treap[rt3].siz*x;
	treap[rt3].sum2+=treap[rt3].sum3*x;
	treap[rt3].laz1+=x;
	root=mgr(mgr(rt1,rt3),rt2);
}
int ask(int ll,int rr){
	if(ll>rr) return 0;
	split(root,rt1,rt3,rr);
	int res1=(rr+1)*treap[rt1].sum1-treap[rt1].sum2;
	split(rt1,rt1,rt2,ll-1);
	int res2=ll*treap[rt1].sum1-treap[rt1].sum2;
	root=mgr(mgr(rt1,rt2),rt3);
	return res1-res2;
}
int n,m;
int a[N];
signed main(){
	srand(time(0));
	ios::sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		root=mgr(root,build_new(a[i]-a[i-1]));
	}
	while(m--){
		int op,xx,yy,zz;
		cin>>op>>xx>>yy;
		if(op==1){
			cin>>zz;
			int tmp1=ask(xx-1,xx-1),tmp2=ask(yy+1,yy+1);
			upd1(xx,xx,zz-tmp1);
			upd1(xx+1,yy,0);
			upd1(yy+1,yy+1,tmp2-zz);
		}else if(op==2){
			cin>>zz;
			int tmp1=ask(yy+1,yy+1),tmp2=ask(yy,yy);
			upd2(xx,yy,zz);
			upd1(yy+1,yy+1,tmp1-tmp2-(yy-xx+1)*zz);
		}else if(op==3){
			n++;
			int tmp1=ask(xx-1,xx-1),tmp2=ask(xx,xx);
			split(root,rt1,rt2,xx-1);
			root=mgr(mgr(rt1,build_new(yy-tmp1)),rt2);
			upd1(xx+1,xx+1,tmp2-yy);
		}else{
			cout<<ask(xx,yy)<<'\n';
		}
	}
	return 0;
}
```
[本代码可以通过洛谷的评测。](/record/169886405)

Written by [toolong114514](https://www.luogu.com/user/477821) on 2024/8/1.
