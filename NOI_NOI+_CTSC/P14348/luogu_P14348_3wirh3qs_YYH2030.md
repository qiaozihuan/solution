赛时未能看出复合函数可以合并，坠机了。

假设道路 $i$ 的通行时间范围为 $[l_i,r_i]$。

先考虑一次询问暴力怎么做。

不妨假设当前询问为 $x,a,y,b$。

先特判掉 $x=y$ 的情况，这种情况答案为 $\max(0,a-b)$。

接下来考虑 $x<y$ 的情况。

设 $f_i,g_i$ 分别表示从 $x$ 在 $a$ 时间走到 $i$ 时所用的最小技能次数以及技能次数用的最少时到达 $i$ 的时间。

转移为：

$$f_i=f_{i-1}+\max(0,g_{i-1}+1-r_{i-1})$$

$$g_i=\max(l_{i-1},\min(r_{i-1}-1,g_{i-1}))+1$$

意思是如果到达 $i-1$ 后无法通过等待若干秒走到 $i$，就用技能使 $i-1$ 能恰好走到 $i$。

初始化为：

$$f_x=0$$

$$g_x=a$$

做完 DP 后答案就是 $f_y+\max(0,g_y-b)$。

对于 $x>y$ 的情况同理。

这样我们就有了一个 $\mathcal{O}(nq)$ 的做法了，期望得分 4 pts。

那么我们考虑优化这个转移。

还是先考虑 $x<y$ 的情况。

我们发现向右走时走一条边时间加一不好维护，那我们假设走到 $i$ 时时间为 $t$，设 $u=t-i$，其中 $l_i\le t\le r_i-1$。

那么从 $i$ 走到 $i+1$，我们可以得到：

$$u'=(t+1)-(i+1)=t-i$$

也就是说，向右走 $u$ 的大小不会变化，但 $t$ 要满足 $l_i-i\le t\le r_i-i-1$。

我们记：

$$l_i^{R}=l_i-i$$

$$r_i^{R}=r_i-i-1$$

那么 $u'=\min(\max(u,l_i^R),r_i^R)$，带来的贡献为 $\max(0,u-r_i^R)$。

于是我们定义函数 $\operatorname{F}(x,l,r)=\min(\max(x,l),r)$。

一条边的变换可以表示为四元组 $(L,R,C,T)$，含义是给定 $u$ 后：

$$u'=\operatorname{F}(u,L,R)$$

代价增加

$$\max(C,u-T)$$

对于一条单边，显然有 $L=l_i^{R}$，$R=r_i^{R}$，$C=0$，$T=r_i^{R}$，即四元组为 $(l_i^{R},r_i^{R},0,r_i^{R})$。

向左走的情况完全对称。这里不再赘述。

现在考虑多个边复合。

设先经过变换 $f_1=(L_1,R_1,C_1,T_1)$，再经过 $f_2=(L_2,R_2,C_2,T_2)$，经过手玩后发现复合后的变换 $f=f_2\circ f_1$ 仍然可以写成四元组 $(L,R,C,T)$。

这里给一个 Deepseek 关于复合后还是可以表示为该复合函数的证明。

:::info[证明]

假设给定了 $u$，先经过 $f_1$，得到

$$y_1=\operatorname{F}(u,L_1,R_1)$$

再经过 $f_2$，输出为

$$y=\operatorname{F}(y_1,L_2,R_2)$$

总代价为

$$c=\max(C_1,u-T_1)+\max(C_2,y_1-T_2)$$

我们需要证明存在 $L,R,C,T$，使得

$$y=\operatorname{F}(u,L,R),\qquad c=\max(C,u-T)$$

先看输出 $y$。因为 $y_1$ 是 $u$ 的截断，再经过一次截断，结果仍然是 $u$ 的截断。若 $R_1<L_2$，则 $y_1\le R_1<L_2$，于是 $y=L_2$ 恒成立，取 $L=R=L_2$。若 $R_2<L_1$，则 $y_1\ge L_1>R_2$，于是 $y=R_2$ 恒成立，取 $L=R=R_2$。否则两个区间有交集，此时

$$L=\max(L_1,L_2),\qquad R=\min(R_1,R_2)$$

容易验证 $y=\operatorname{F}(u,L,R)$。

再看代价 $c$。令

$$A=\max(C_2,\ L_1-T_2),\qquad B=\max(C_2,\ R_1-T_2)$$

并令

$$C=C_1+A,\qquad T=T_1-B$$

下面证明

$$c=\max(C,\ u-T)$$

注意到 $y_1=\operatorname{F}(u,L_1,R_1)$，所以

$$\max(C_2,y_1-T_2)=
\begin{cases}
\max(C_2,L_1-T_2)=A, & u\le L_1,\\
\max(C_2,u-T_2), & L_1\le u\le R_1,\\
\max(C_2,R_1-T_2)=B, & u\ge R_1.
\end{cases}
$$

分三种情况验证。当 $u\le L_1$ 时，$y_1=L_1$，故

$$c=\max(C_1,u-T_1)+A=\max(C_1+A,\ u-T_1+A)$$

而 $\max(C,u-T)=\max(C_1+A,\ u-T_1+B)$。由于 $u\le L_1$ 且 $B=\max(C_2,R_1-T_2)\ge \max(C_2,L_1-T_2)=A$，可以逐项比较，利用 $\max$ 的分配律和 $u\le L_1\le R_1$ 消去多余项，最终得到两者相等。当 $L_1\le u\le R_1$ 时，$y_1=u$，故

$$c=\max(C_1,u-T_1)+\max(C_2,u-T_2)$$

利用恒等式

$$\max(a,b)+\max(c,d)=\max(a+c,\ a+d,\ b+c,\ b+d)$$

展开后，再结合 $A=\max(C_2,L_1-T_2)$，$B=\max(C_2,R_1-T_2)$ 以及 $L_1\le u\le R_1$，可以证明上式等于 $\max(C_1+A,\ u-T_1+B)$。当 $u\ge R_1$ 时，$y_1=R_1$，故

$$c=\max(C_1,u-T_1)+B=\max(C_1+B,\ u-T_1+B)$$

而 $C=C_1+A\le C_1+B$，所以 $\max(C,u-T)=\max(C_1+A,\ u-T_1+B)$。由于 $u\ge R_1$，有 $u-T_1+B\ge R_1-T_1+B$，可以验证此时 $\max$ 取 $u-T_1+B$，与 $c$ 一致。

综上，复合后的函数确实可以表示为 $(L,R,C,T)$ 的形式，其中

$$L=\begin{cases}
L_2, & R_1<L_2,\\
R_2, & R_2<L_1,\\
\max(L_1,L_2), & \text{否则},
\end{cases}
\qquad
R=\begin{cases}
L_2, & R_1<L_2,\\
R_2, & R_2<L_1,\\
\min(R_1,R_2), & \text{否则},
\end{cases}
$$

$$C=C_1+\max(C_2,\ L_1-T_2),\qquad T=T_1-\max(C_2,\ R_1-T_2)$$

:::

那么既然复合后还是可以表示为这种复合函数，我们就可以考虑使用线段树维护这个东西。

线段树的每个叶子节点对应一条边。

对于第 $i$ 条边，向右走的单边四元组为：

$$(l_i-i,\ r_i-i-1,\ 0,\ r_i-i-1)$$

向左走的单边四元组为：

$$(l_i+i+1,\ r_i+i,\ 0,\ r_i+i)$$

线段树的每个非叶子节点维护两个复合函数：

- $f_R$：从该区间左端走到右端的复合变换；
- $f_L$：从该区间右端走到左端的复合变换。

然后我们考虑合并两个函数 $f_1=(L_1,R_1,C_1,T_1)$ 和 $f_2=(L_2,R_2,C_2,T_2)$。

如果我们先走 $f_1$，后走 $f_2$，得到的复合函数 $f=f_2\circ f_1=(L,R,C,T)$ 为：

$$L=\begin{cases}
L_2, & R_1<L_2,\\
R_2, & R_2<L_1,\\
\max(L_1,L_2), & \text{other},
\end{cases}
\qquad
R=\begin{cases}
L_2, & R_1<L_2,\\
R_2, & R_2<L_1,\\
\min(R_1,R_2), & \text{other},
\end{cases}
$$

$$C=C_1+\max(C_2,\ L_1-T_2),\qquad T=T_1-\max(C_2,\ R_1-T_2)$$

那么我们就可以写出我们的 merge 函数了：
```cpp
func merge(func x,func y){
		func t;
		if(x.r<y.l)t.l=t.r=y.l;
		else if(y.r<x.l)t.l=t.r=y.r;
		else{
			t.l=max(x.l,y.l);
			t.r=min(x.r,y.r);
		}
		int c1=max(y.c,x.l-y.t),c2=max(y.c,x.r-y.t);
		t.c=x.c+c1;
		t.t=x.t-c2;
		return t;
	}
```

修改是简单的，直接单修即可。

查询的话分两种分别查询，注意一下合并顺序。

复杂度 $\mathcal{O}((n+q)\log n)$。

:::info[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
namespace yyh{
	int n,q;
	int tl[300005],tr[300005];
	struct func{
		int l,r,c,t;
	};
	func merge(func x,func y){
		func t;
		if(x.r<y.l)t.l=t.r=y.l;
		else if(y.r<x.l)t.l=t.r=y.r;
		else{
			t.l=max(x.l,y.l);
			t.r=min(x.r,y.r);
		}
		int c1=max(y.c,x.l-y.t),c2=max(y.c,x.r-y.t);
		t.c=x.c+c1;
		t.t=x.t-c2;
		return t;
	}
	pair<int,int>get(func x,int t){
		return {min(max(t,x.l),x.r),max(x.c,t-x.t)};
	}
	struct segmenttree{
		struct node{
			int l,r;
			func x,y;
		}tree[1200005];
		void pushup(int k){
			tree[k].x=merge(tree[k<<1].x,tree[k<<1|1].x);
			tree[k].y=merge(tree[k<<1|1].y,tree[k<<1].y);
		}
		void build(int k,int l,int r){
			tree[k].l=l;
			tree[k].r=r;
			if(l==r){
				tree[k].x={tl[l]-l,tr[l]-l-1,0,tr[l]-l-1};
				tree[k].y={tl[l]+l+1,tr[l]+l,0,tr[l]+l};
				return;
			}
			int mid=(l+r)>>1;
			build(k<<1,l,mid);
			build(k<<1|1,mid+1,r);
			pushup(k);
		}
		void modify(int k,int x,int l,int r){
			if(tree[k].l>x||tree[k].r<x)return;
			if(tree[k].l==tree[k].r){
				tree[k].x={l-x,r-x-1,0,r-x-1};
				tree[k].y={l+x+1,r+x,0,r+x};
				return;
			}
			modify(k<<1,x,l,r);
			modify(k<<1|1,x,l,r);
			pushup(k);
		}
		func query1(int k,int l,int r){
			if(l<=tree[k].l&&tree[k].r<=r)return tree[k].x;
			int mid=(tree[k].l+tree[k].r)>>1;
			func t={0,0,0,0};
			if(l<=mid)t=query1(k<<1,l,r);
			if(r>mid)t=(l<=mid?merge(t,query1(k<<1|1,l,r)):query1(k<<1|1,l,r));
			return t;
		}
		func query2(int k,int l,int r){
			if(l<=tree[k].l&&tree[k].r<=r)return tree[k].y;
			int mid=(tree[k].l+tree[k].r)>>1;
			func t={0,0,0,0};
			if(r>mid)t=query2(k<<1|1,l,r);
			if(l<=mid)t=(r>mid?merge(t,query2(k<<1,l,r)):query2(k<<1,l,r));
			return t;
		}
	}s;
	signed main(){
		cin>>n>>q;
		for(int i=1;i<n;i++)cin>>tl[i]>>tr[i];
		if(n>1)s.build(1,1,n-1);
		while(q--){
			int op,x,y,a,b;
			cin>>op;
			if(op==1){
				cin>>a>>x>>y;
				s.modify(1,a,x,y);
			}else{
				cin>>x>>a>>y>>b;
				if(x==y){
					cout<<max(0ll,a-b)<<endl;
					continue;
				}
				func t;
				if(x<y){
					t=s.query1(1,x,y-1);
					int u0=a-x;
					pair<int,int>an=get(t,u0);
					int d=b-y;
					cout<<an.second+max(0ll,an.first-d)<<endl;
				}else{
					t=s.query2(1,y,x-1);
					int u0=a+x;
					pair<int,int>an=get(t,u0);
					int d=b+y;
					cout<<an.second+max(0ll,an.first-d)<<endl;
				}
			}
		}
		return 0;
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	yyh::main();
	cerr<<"Time: "<<(double)clock()<<"ms";
	return 0;
}
```

:::
