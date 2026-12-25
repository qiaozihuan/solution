鲜花：场外选手运气好 1h 过掉的题，听说被主持人锐评“赛时有人用矩乘，线段树过了”。

---
先考虑判定区间合法性。单调递增的条件引导我们思考相邻两位的关系，其实只有四种（这两位分别取 $h_i$ 还是 $2L-h_i$，称之为“不对称”和“对称”）。考虑这四种情况对 $2L$ 的限制：

- $r_i=h_i,r_{i+1}=h_{i+1}$，只需要 $h_i<h_{i+1}$ 才能转移。两者都对称同理，需要 $h_i>h_{i+1}$。这两部分对 $2L$ 没有限制。

- $r_i=h_i,r_{i+1}=2L-h_{i+1}$，则 $h_i<2L-h_{i+1},2L>h_i+h_{i+1}$。

- $r_i=2L-h_i,r_{i+1}=h_{i+1}$，则 $2L-h_i<h_{i+1}$，$2L<h_i+h_{i+1}$。

我们发现这些转移分别对 $2L$ 给出了上限和下限，所以发现合法的 $2L$ 是一段开区间。设计 dp：$l_{i,0/1},r_{i,0/1}$ 表示从区间开头到 $i$ 为止是否对称已经确定，$0/1$ 表示第 $i$ 位是否对称，状态表示当前 $2L$ 的**最宽的**上限和下限。合法当且仅当 $l_{n,0}<r_{n,0}$ **或** $l_{n,1}<r_{n,1}$。转移只要根据相邻 $h_i$ 和 $h_{i+1}$ 的大小关系，复杂度线性。注意 $h_{i}=h_{i+1}$ 的情况。

对每个左端点暴力做，复杂度 $\mathcal O(n^2)$。注意到题目中只出现 $2L$，没必要去除以 $2$ 来增加细节。

```cpp
int n;
int a[500005];
void Main() {
	cin>>n;
	REP(i,0,n)cin>>a[i];
	int ans=0;
	REP(i,0,n){
		#define inf 1'000'000'000'000'000'000ll
		int l1=0,r1=inf,l2=0,r2=inf;
		REP(j,i+1,n){
			int x=l1,y=r1,X=l2,Y=r2;
			if(a[j-1]<a[j]){
				l1=min(x,X);r1=max(y,min(Y,a[j-1]+a[j]));
				l2=max(x,a[j-1]+a[j]);r2=y;
			}else if(a[j]<a[j-1]){
				l1=X;r1=min(Y,a[j-1]+a[j]);
				l2=min(X,max(x,a[j-1]+a[j]));r2=max(y,Y);
			}else{
				l1=X;r1=min(Y,a[j-1]+a[j]);
				l2=max(x,a[j-1]+a[j]);r2=y;
			}
			if(l1<r1||l2<r2)++ans;
			else break;
		}
	}
	cout<<ans<<endl;
}
```
---
> 点了提交，顺利获得了 $44$ 分。**但是，我们发现这种设计可能会出现问题：** 我们在所有可能的转移中对上限和下限**独立地**取了“最宽的限制”。可不可能这种最值不能同时取到呢？或者说，有没有可能同一种状态的 $l,r$ 是分别从不同的状态得到的？

接下来简单证明一下正确性：首先忽略代码中 $l_1\ge r_1$ 或 $l_2\ge r_2$ 的情况，因为从这里转移毫无意义。

在剩余的情况中，我们发现在 $h_i\neq h_{i-1}$ 时只有这几种情况会发生：$l_1\le l_2\le r_2\le r_1$，$l_2\le l_1\le r_1\le r_2$。当 $h_i=h_{i-1}$ 时我们发现 $l_1\le r_1=l_2\le r_2$，而下一步必然出现某种情况不合法，所以这样没问题。对于 $h_i\neq h_{i+1}$ 的时候可以打表找规律，感性理解，或者~~经过巨量分类讨论~~归纳证明。更令人惊喜的是，~~经过打表~~，发现总有 $l_1=l_2$ 或 $r_1=r_2$。如果巨量分讨大抵也能证明？

以 $h_{i-1}<h_i$ 为例，$l_2$ 和 $r_2$ 已经确定都从 $(x,y)$ 转移，只需要考虑是否会出现 $l_1$ 和 $r_1$ 分别从代码中 $(x,y)$，$(X,Y)$ 转移的情况呢？反证。

- $l_1$ 不能从 $X$ 转移，$r_1$ 不能从 $y$ 转移，则有 $x<X,Y<y$，所以 $x< X\le Y< y$。这就矛盾了。

- 另一种是同理的。

所以这个做法大抵是没问题的，即不会出现 $l_1,r_1$ 只能从不同的状态分别得到“最宽的”限制。

---

观察代码中的转移（对于下限和上限的转移可以单独考虑）：上限可以由先前的上限和当前的 $h_i+h_{i+1}$ 通过 $\min$ 和 $\max$ 转移，且最后一步总会是取 $\max$。本来不怎么相信 $\min\max$ 能有啥性质，但是想到之前做过的 [这题](https://www.luogu.com.cn/problem/P3821) 是一个比较离谱的 $\max-\min$ 矩阵，发现似乎真有结合律！具体地，

$$\min(\max(a,b),\max(a,c))=\min(a,\max(b,c))$$

这个分讨一下 $a,b,c$ 的大小关系就证了。

以 $h_{i}<h_{i+1}$ 时，$r_{i,0/1}$ 到 $r_{i+1,0/1}$ 的转移为例（定义矩阵乘法为先取 $\min$ 再取 $\max$）：

$$
\left[\begin{matrix}
r_{i,0} & r_{i,1}
\end{matrix}\right]
\oplus
\left[\begin{matrix}
\inf & \inf\\
h_i+h_{i+1} & 0
\end{matrix}\right]
=
\left[\begin{matrix}
r_{i+1,0} & r_{i+1,1}
\end{matrix}\right]
$$
由于先取 $\min$，如果转移矩阵中一位是 $\inf$ 则表示对此处无限制，$0$ 表示此处不可转移（$2L>0$），否则表示一个限制。

其余类似。所以用线段树维护 $n-1$ 个转移矩阵，即可 $\mathcal O(\log n)$ 求出一个区间对 $2L$ 的上限。下限是类似的。考虑到明显的单调性，双指针求解答案，时间复杂度 $\mathcal O(n\log n)$。

```cpp
struct matrix1{
	int a,b,c,d;
	matrix1 operator *(matrix1 e){
		return matrix1{max(min(a,e.a),min(b,e.c)),max(min(a,e.b),min(b,e.d)),
		max(min(c,e.a),min(d,e.c)),max(min(c,e.b),min(d,e.d))};
	}
}s1[2000005];
struct matrix2{
	int a,b,c,d;
	matrix2 operator *(matrix2 e){
		return matrix2{min(max(a,e.a),max(b,e.c)),min(max(a,e.b),max(b,e.d)),
		min(max(c,e.a),max(d,e.c)),min(max(c,e.b),max(d,e.d))};
	}
}s2[2000005];
int n;
int a[500005];
#define inf 1'000'000'000'000'000'000ll
void build(int l,int r,int p){
	if(l==r){
		int x=a[l]+a[l-1];
		if(a[l]>a[l-1])s1[p]={inf,inf,x,0},s2[p]={0,x,0,inf};
		else if(a[l]<a[l-1])s1[p]={0,inf,x,inf},s2[p]={inf,x,0,0};
		else s1[p]={0,inf,x,0},s2[p]={inf,x,0,inf};
		return;
	}
	int m=(l+r)>>1;
	build(l,m,p*2+1);build(m+1,r,p*2+2);
	s1[p]=s1[p*2+1]*s1[p*2+2];s2[p]=s2[p*2+1]*s2[p*2+2];
}
matrix1 query1(int l,int r,int s,int t,int p){
	if(l<=s&&t<=r)return s1[p];
	int m=(s+t)>>1;
	if(m>=r)return query1(l,r,s,m,p*2+1);
	if(m<l)return query1(l,r,m+1,t,p*2+2);
	return query1(l,r,s,m,p*2+1)*query1(l,r,m+1,t,p*2+2);
}
matrix2 query2(int l,int r,int s,int t,int p){
	if(l<=s&&t<=r)return s2[p];
	int m=(s+t)>>1;
	if(m>=r)return query2(l,r,s,m,p*2+1);
	if(m<l)return query2(l,r,m+1,t,p*2+2);
	return query2(l,r,s,m,p*2+1)*query2(l,r,m+1,t,p*2+2);
}
bool ok(int l,int r){
	matrix1 x=query1(l,r,1,n-1,0);matrix2 y=query2(l,r,1,n-1,0);
	return min(y.a,y.c)<max(x.a,x.c)||min(y.b,y.d)<max(x.b,x.d);
}
void Main() {
	cin>>n;
	REP(i,0,n)cin>>a[i];
	build(1,n-1,0);
	int ans=0,r=1;
	REP(i,0,n){
		r=max(r,i+1);
		while(r<n&&ok(i+1,r))++r;
		ans+=r-i-1;
	}
	cout<<ans<<endl;
}
```
~~主函数超短的好不好。~~
