逆天码力题，手搓红黑树是无法避免的。

## 全局查询

考虑怎么维护答案，我的写法是只在黑色节点处统计答案。记 $ans_u$ 为这个节点的贡献，$red_u$ 为这个节点变成红色的方案数。

为了方便处理边界，建议把 $\operatorname{null}$ 节点显式地建出来，注意这么做需要开两倍空间。

对于一个黑色节点 $P$：

1. $P$ 为 $\operatorname{null}$ 节点。计算出它的前驱值 $L$ 和后继值 $R$，$red_P = R-L$，$ans_P = 0$。

2. 儿子为一红一黑。设红色儿子的两个儿子为 $A$ 和 $B$，其中 $B$ 是同向的（如下图），则 $ans_P = 2 \times red_A + red_B$，$red_P=0$。

![](https://cdn.luogu.com.cn/upload/image_hosting/envpmcos.png)

3. 儿子均为红色。$ans_P = 0$，$red_P = \sum red_u$（其中 $u$ 是 $P$ 的**孙子**节点）。

4. 儿子均为黑色。$ans_P = red_P = 0$。

额外再维护一个 $sum_u$ 储存子树内所有节点 $ans$ 的和，就做完了。

## 局部查询

对于查询区间 $[1,x]$，先找到 $x$ 会插在哪里，再向上爬统计答案。

记当前爬到了 $P$，父节点为 $F$，祖父为 $G$，根据方向继续分类讨论：

假设 $P$ 是 $F$ 的左儿子、$F$ 是 $G$ 的右儿子。如下图，统计 $ans_G$ 的时候只统计方框中的孙子的贡献即可。

![](https://cdn.luogu.com.cn/upload/image_hosting/ahpgann5.png)

剩下三种情况更简单，直接看代码中的 `query` 函数吧。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, rt, tot;
constexpr int INF=1e8+5;
struct node {
	int isnul, al;
	int l, r, fa, val, color; // 0黑 1红
	int ans, red; // ans维护答案；red维护变红的方案数
	int sum;
} a[400005];
void updatenul(int x) {
	int y=x;
	while(a[a[y].fa].r!=y) y=a[y].fa;
	int al=(y ? a[a[y].fa].val+1 : 1);
	y=x;
	while(a[a[y].fa].l!=y) y=a[y].fa;
	int ar=(y ? a[a[y].fa].val : INF);
	a[x].al=al, a[x].red=(ar-al+1);
}
void update(int x, int LL=1, int LR=1, int RL=1, int RR=1) {
	if(a[x].color==0) {
		int l=a[x].l, r=a[x].r;
		if(a[l].color==1 && a[r].color==0) {
			a[x].ans=a[a[l].l].red*LL+a[a[l].r].red*LR*2;
			a[x].red=0;
		} else if(a[l].color==0 && a[r].color==1) {
			a[x].ans=a[a[r].l].red*RL*2+a[a[r].r].red*RR;
			a[x].red=0;
		} else if(a[l].color==1 && a[r].color==1) {
			a[x].ans=0;
			a[x].red=a[a[l].l].red*LL+a[a[l].r].red*LR+a[a[r].l].red*RL+a[a[r].r].red*RR;
		} else {
			a[x].ans=a[x].red=0;
		}
	}
	a[x].sum=a[x].ans+a[a[x].l].sum+a[a[x].r].sum;
}
void updateall(int x) {
	while(x) update(x), x=a[x].fa;
}
int newnode(int val, int isnul=INF) {
	a[++tot].val=val;
	if(isnul) a[tot].isnul=1;
	else a[tot].color=1;
	return tot;
}
void rotate(int p, int dir) {
	// dir=0 左旋，dir=1 右旋
	int f=a[p].fa, g=a[f].fa;
	if(dir) {
		a[a[p].r].fa=f, a[f].l=a[p].r;
		a[p].r=f;
	} else {
		a[a[p].l].fa=f, a[f].r=a[p].l;
		a[p].l=f;
	}
	a[f].fa=p;
	if(g) (a[g].l==f ? a[g].l : a[g].r)=p;
	else rt=p;
	a[p].fa=g;
	update(f), update(p), update(g);
}
void after_insert(int p) {
	// 注意讨论没有父亲或者没有祖父的情况
	while(1) {
		if(p==rt || a[a[p].fa].color==0) break;
		int f=a[p].fa;
		if(f==rt) {
			a[f].color=0;
			break;
		}
		int g=a[f].fa, u=(a[g].l==f?a[g].r:a[g].l);
		if(a[u].color==1) { // 情况1、情况2
			a[u].color=a[f].color=0, a[g].color=1;
			update(u), update(f), update(g);
			p=g;
			continue;
		}
		if((a[g].l==f) != (a[f].l==p)) // 情况3（转为情况4）
			rotate(p, (a[g].l==f?0:1)), swap(p,f);
		// 情况4
		rotate(f, (a[g].l==f?1:0));
		a[g].color=1, a[f].color=0;
		update(g), update(f);
		break;
	}
	a[rt].color=0;
}
void insert(int val) {
	int p=rt;
	while(1) {
		if(a[p].isnul) {
			a[p].isnul=0, a[p].color=1, a[p].val=val;

			a[p].l=newnode(0, 1), a[p].r=newnode(0, 1);
			a[a[p].l].fa=a[a[p].r].fa=p;
			updatenul(a[p].l), updatenul(a[p].r);
			after_insert(p);
			updateall(p);
			return;
		}
		if(val <= a[p].val) p=a[p].l;
		else p=a[p].r;
	}
}
void query(int val) {
	int p=rt;
	while(!a[p].isnul) {
		if(val <= a[p].val) p=a[p].l;
		else p=a[p].r;
	}
	if(p==rt) {
		cout<<0<<'\n';
		return;
	}
	int p2=p, ans=0;
	a[p].red=val-a[p].al+1;
	int f=a[p].fa;
	if(a[f].r==p) ans+=a[f].ans;
	while(1) {
		int f=a[p].fa, g=a[f].fa;
		if(a[f].r==p) ans+=a[a[f].l].sum;
		if(!g) break;
		if(a[f].l==p && a[g].l==f) update(g, 1, 0, 0, 0);
		else if(a[f].r==p && a[g].l==f) update(g, 1, 1, 0, 0);
		else if(a[f].l==p && a[g].r==f) update(g, 1, 1, 1, 0);
		else update(g, 1, 1, 1, 1);
		ans+=a[g].ans;
		p=a[p].fa;
	}
	cout<<ans<<'\n';
	updatenul(p2);
	updateall(a[p2].fa);
}
int main() {
	rt=newnode(0, 1);
	updatenul(1);
	cin>>n;
	while(n--) {
		int op, x;
		cin>>op>>x;
		if(op==1) insert(x);
		else query(x);
	}
	return 0;
}
```

我的红黑树采用了循环而不是递归，不知道为什么跑得很慢，不过这题不卡常。
