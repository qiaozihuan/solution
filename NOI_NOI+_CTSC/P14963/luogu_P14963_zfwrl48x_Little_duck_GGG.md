## 题目意思
给定两个序列 $s$ 和 $t$，现在要处理三个操作共 $m$ 次。
*   给定 $l_1$，$r_1$，$l_2$，$r_2$，判断 $s_{l_1}$ 到 $s_{r_1}$ 进行任意次**何意味**操作变成与子串 $t_{l_2}$ 到 $t_{r_2}$ 完全相同。
*   修改 $s$ 序列的其中一个元素。
*   修改 $t$ 序列的其中一个元素。

何意味操作为以下两种。
*   当满足 $a_i = a_{i+1}$ 则可以**同时**删去 $a_i$ 和 $a_{i+1}$。
*   选择任意整数 $x$，将两个连续的 $x$ 放入序列的任意位置。
## 题目思路
很容易发现，何意味操作的第二个操作可以变成将 $t$ 序列操作操作一。

##### 所以何意味操作的操作二是没用的。
可是想到此还是无法解决这道题。

此时，我们可以考虑这样一个序列。
```cpp
213312
```
很容易发现我们可以完美的将这个序列消去。这启发我们使用**异或**这个运算，因为 $a \oplus a = 1$，只要我们对整个序列一直异或下去，最终所有数都会被消去。

但这样有一个很大的问题！

要是我给出了这个序列。
```cpp
1313
```
很明显，直接异或可以把它消去。但是，额，很明显它是无法被消去的吧。因为**它的数字不是连续**的。但是异或是满足**交换律**的。

所以异或也是不可解决这道题的。

##### 那我们的问题是不是变成了要构造一种类似于异或的运算，但是不满足交换律。
我们怎么构造呢。

我们先从不满足交换律这一条件入手，很容易想到高贵的矩阵。因为对于矩阵 $A$ 和 $B$，不满足 $A \times B = B \times A$。

##### 接下来就得考虑构造满足异或性质的矩阵了。
我们可以想到，对于消掉后的矩阵，它最后计算得出的值是不是不能对答案产生影响。

这就可以想到单位矩阵了，即 $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$。

也就是说构造出来的矩阵 $A$ 满足 $A \times A = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$，我们设矩阵 $A$ 为 $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$，则根据矩阵乘法，可列出一下式子。
*   $a \times a + b \times c = 1$
*   $a \times b + b \times d = 0$
*   $a \times c + c \times d = 0$
*   $b \times c + d \times d = 1$

由第二个式子可得 $b \times (a+d) = 0$，因为 $a,b,c,d$，均为正整数,所以 $b \ne 0$，则 $a = -d$。

然后要考虑 $b$，$c$ 和 $a$ 的关系。

根据第一个式子，得出 $b \times c = 1 - a \times a$，显然只要存在满足以上关系的 $b,c$，就可以构造出矩阵，所以 $b,c$ 不是唯一的。

为了方便构造矩阵，我们使得 $b = \frac{1+a}{x}$，$c = x$，显然，这样就可以构造出满足条件的矩阵，注意这里的 $x$ 可以为任意正整数。所以我们取一个随机数。

所以最终构造出如下矩阵，$\begin{pmatrix} a & \frac{1 - a \times a}{x} \\ x & -a \end{pmatrix}$。

该矩阵中 $a$ 即为当前的数，$x$ 为随机数。

最后用线段树维护这个操作。

但你会发现这样会错一些点。

因为如果按照当前的数 $a$ 去构造矩阵，可能会被一些点卡掉，所以对于每一个数 $a$ 我们给它一个随机数，在矩阵中这个随机数就是 $a$。

## 贴代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
const int mod=998244353,N=5e5+10;
using namespace std;	
random_device r;
mt19937 d(r());
uniform_int_distribution <int> rnd(0,2000000000);
int n,m;
long long s[N],t[N];
int o;
struct node
{
	long long a,b,c,d;
}X[N];
long long fast_man(long long ans)
{
	int bb=mod-2,g=1;
	while(bb)
	{
		if(bb&1) g=g*ans%mod;
		ans=ans*ans%mod;
		bb>>=1;
	}
	return g;
}
node man()
{
	int bb=rnd(d)%mod,x=rnd(d)%mod;//b,x均为随机数 
	while(bb==0) bb=rnd(d)%mod;
	return
	{
		x,(mod+1-x*x%mod)*fast_man(bb)%mod,bb,mod-x
	};//构造矩阵 
} 
node add(node e1,node e2)
{
	return
	{
		(e1.a*e2.a%mod+e1.b*e2.c%mod)%mod,(e1.a*e2.b%mod+e1.b*e2.d%mod)%mod,
		(e1.c*e2.a%mod+e1.d*e2.c%mod)%mod,(e1.c*e2.b%mod+e1.d*e2.d%mod)%mod
	};
}
struct ST
{
	node t3[N<<2];
	void build(int p,int l,int r,int *ip)
	{
		if(l==r)
		{
			t3[p]=X[ip[l]];
			return;
		}
		build(p<<1,l,mid,ip);
		build(p<<1|1,mid+1,r,ip);
		t3[p]=add(t3[p<<1],t3[p<<1|1]);
	}
	void change(int p,int l,int r,int i,long long xx)
	{
		if(i<l||i>r) return;
		if(l==r&&l==i)
		{
			t3[p]=X[xx];
			return;
		}
		change(p<<1,l,mid,i,xx);
		change(p<<1|1,mid+1,r,i,xx);
		t3[p]=add(t3[p<<1],t3[p<<1|1]);
	}
	node find(int p,int l,int r,int L,int R)
	{
		if(R<l||L>r) return {1,0,0,1};
		if(l>=L&&r<=R) return t3[p];
		return add(find(p<<1,l,mid,L,R),find(p<<1|1,mid+1,r,L,R));
	}
}t1,t2;
bool pd(node aa,node bb)
{
	if(aa.a==bb.a&&aa.b==bb.b&&aa.c==bb.c&&aa.d==bb.d) return 1;
	return 0;
}
signed main()
{	
	for(int i=0;i<N;i++) X[i]=man();//对于每一个数i我们给它一个矩阵 
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>s[i];
	for(int i=1;i<=n;i++) cin>>t[i];
	t1.build(1,1,n,s);
	t2.build(1,1,n,t);
	while(m--)
	{
		cin>>o;
		if(o==1)
		{
			int l1,r1,l2,r2;
			cin>>l1>>r1>>l2>>r2;
			if(pd(t1.find(1,1,n,l1,r1),t2.find(1,1,n,l2,r2))) cout<<"Yes\n";
			else cout<<"No\n";
		}
		if(o==2)
		{
			int a1,a2;
			cin>>a1>>a2;
			t1.change(1,1,n,a1,a2);
		}
		if(o==3)
		{
			int a1,a2;
			cin>>a1>>a2;
			t2.change(1,1,n,a1,a2);
		}
	}
	return 0;
}	
```
#### 有一个很神秘的问题，这个代码把 $const$ 删了过不去，但加了就过去了。
