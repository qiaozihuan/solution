**P组练习总结#11**

赛时又双叒叕爆零了！

原因：此题细节打挂导致浪费大量时间而只获得样例正确（乐！

温馨提示，此做法并非题解所给出的正解，而且常数巨大，复杂度也并不优秀。

具体的体现形式？看看结果：

![](https://cdn.luogu.com.cn/upload/image_hosting/tsc9fcxq.png)

众所周知，USACO 时间限制两秒，有 -O2，能跑到这么快我已经很感激了（乐，顺便一提，洛谷评测机 -O2 跑得飞快，这个代码妥妥过。

但是对于一个不擅长凸包的人来说，这是一件好事，反正我在考场上死也想不出来凸包怎么做，于是开始模拟……

慎入，请对自己常数有充分的信心！

### 题目大意

FJ 无视劳动法，压迫自己可怜的奶牛 Bessie 给 USA Cowmputing Olympiad Feb 场出题！

简直是可恶至极，居然在数据中出现了 1 分钟出 $10^{12}$ 道题这种要求！

~~怪不得 Feb 场这么非人，奶牛用牛语水出的题目谁能做啊（不是……~~

具体来说，贪心的 FJ 手上有 $d(d\leq2\times10^5)$ 个要求形如 $m_i,b_i(m_i\le10^6,b_i\le10^{12})$，表示在前 $m_i$ 分钟里，Bessie 要出至少 $e_i$ 道题。

可怜的奶牛 Bessie 肯定被压迫得神经质了，耗能可怕，如果在第 $i$ 分钟里她选择出 $a_i$ 道题，那她将会消耗的能量是：$3^{a_i-1}$，不出则不消耗。

现在，要求你求出同时满足前 $i$ 个要求所需要的最小的能量总和 $e_i$，答案对 $10^9+7$ 取模。

### 解题思路

拿到这道题的第一眼我就瞄出了一个性质，决定了这道题我就不会往凸包上想……

性质一：挺明显的，对于每分钟出的题目 $a_i$，序列 $a$ 应该是一个**固定的单调不上升的序列**，这样一定最优。

只有我们的 $a$ 是排好序的，我们才可以让每个 $i$ 的前缀和都尽量大，固定的也很好想，$a$ 中的数是可以确定的。

性质二：再从能量的消耗上入手推性质，既然是指数级，我们可以想到，尽量让每一分钟的 $a_i$ 平均分配题目，这样能用最小的能量出要求的题目。

本以为性质一假了，但其实是代码假了，怪不得性质，人太菜（笑。

### 具体实现

有了这两条性质，我十分聪（yu）明（chun）得认为，这是一道用数据结构的模拟题，一道几何数学题就此转世……

操作很杂，考虑用线段树，支持区间赋值，区间求和，单点求值，没了。

记录以下信息：

$s$：区间内的出题总数，出了几道题？

$w$：区间内的能量消耗，要补补了！

$v$：懒标记，在叶子的时候就是那个时间对应的出题数。

为方便书写，计 $S_i$ 为 $i$ 的前缀和，具体用线段树求。

这三个信息的修改与统计并不是很难，但讨厌的模拟还没开始呢。

遇到询问，先判断 $S_{m_i}$是否满足 $e_i$，若满足直接输出当前答案 $ans$。

不满足？那就需要在前面补出题了！

看图辅助理解：

![](https://cdn.luogu.com.cn/upload/image_hosting/lzu2d32p.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/qzamsdm6.png)

但问题还没有解决，$pos$ 怎么找到？

我们发现，$pos$ 是满足 $S_{pos-1}+a_{pos-1}\times(m-pos+1)\ge b$ 最右的一个位置（为了满足单调性，$a_{pos}\le a_{pos-1}$）。

为了方便边界，我们计 $a_0=+\infty$， 毕竟 $a_1$ 没有限制。

这样子我们就可以二分找到 $pos$ 了，二分上要用线段树求 $S,a$，常数和复杂度都巨大。

计 $v=\lfloor\frac{b-S_{pos-1}}{m-pos+1}\rfloor$，$x=(b-S_{pos-1})\bmod(m-pos+1)$。

那我们将 $pos$ 到 $pos+x-1$ 全部赋值为 $v+1$，$pos+x$ 到 $m$ 赋值为 $v$，在赋值的时候更新答案！

考场的时候也不知道是不是脑子被牛踢了，一看 $b\leq10^{12}$，快速幂虽然可以，但是会增加一些些常数，对于卡常做法，这是不能接受的！

于是我想到了，$\Theta(\sqrt b)$ 预处理，$\Theta(1)$ 查询的……**光速幂**！在此感谢毒瘤 lxl 的真传助我卡常！

记录 $f_i=3^i,g_i=f_{10^6}^i(i\leq10^6)$，那 $3^b=g_{\lfloor \frac b{10^6}\rfloor}\times f_{b \bmod 10^6}$，记得取模。

补题操作完成了，可是你会发现，是不能通过第三个样例的！

我们还漏了什么？哦……前面补的题目，是不是要从后面取？

没错！前面加了那么多道题，后面就不用出那么多题来满足特定的条件了~多么好！又给我们加工作量了！

两种情况，若 $m$ 之后全部出题量都能被清除掉，那直接清掉就好了（赋值为 0）。

否则就需要一下操作，看图写话：

![](https://cdn.luogu.com.cn/upload/image_hosting/ey20aowu.png)

我们不妨计 $w=b-S_m$，现在我们要找到最左的一个 $pos$ 满足 $S_{pos}-S_m-a_{pos+1}\times(pos-m)\ge w$（还是满足单调性的限制）。

还是二分去找这个 $pos$，再次计 $v=\lfloor\frac{S_{pos}-S_m-w}{pos-m}\rfloor$，$x=(S_{pos}-S_m-w)\bmod(pos-m)$。

重新分配 $m+1$ 到 $pos$ 的出题数，将 $m+1$ 到 $m+x$ 赋为 $v+1$，$m+x+1$ 到 $pos$ 赋为 $v$。

综上我们完成了一次要求的修改，答案实时更新。

复杂度 $\Theta(d\log_2^2m)$，有点卡常，啊啊啊可恶为什么我的代码常数总是这么大！！

完结撒花(●'◡'●)，P.S.代码已优化，USACO 官网可以跑进 1900ms 了。

### 参考代码

```c++
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+5,d=1e9+7,Z=1e6; 
int q,m,l,r,mid,p,g[N]={1},f[N]={1},ans;
ll b,op,v,x,w;
struct tree
{
	ll v,s,w;//标记，数量，答案
}t[N<<2];
int calc(ll p)//光速幂！我不太智慧
{
	if(!p)
	  return 0;
	--p;//能量消耗的次数是出题数减一
	int v=1ll*g[p/Z]*f[p%Z]%d;
	return v; 
}
void pushdown(int l,int r,int p)
{
	if(t[p].v<0)
	  return ;
	int mid=l+r>>1;
	t[p<<1].v=t[p].v;//懒标记下传
	t[p<<1|1].v=t[p].v;
	t[p<<1].s=t[p].v*(mid-l+1);//出题数更新
	t[p<<1|1].s=t[p].v*(r-mid);
	t[p<<1].w=1ll*(mid-l+1)*calc(t[p].v)%d;//光速幂配合答案更新
	t[p<<1|1].w=1ll*(r-mid)*calc(t[p].v)%d;
	t[p].v=-1;
	return ;
}
ll query(int l,int r,int p,int x,int y)//求区间出题数
{
	if(l>y||r<x)
	  return 0;
	if(l>=x&&r<=y)
	  return t[p].s;
	int mid=l+r>>1;
	pushdown(l,r,p);
	return query(l,mid,p<<1,x,y)+query(mid+1,r,p<<1|1,x,y);
}
ll find(int l,int r,int p,int x)//查询a[pos]
{
	if(!x)
	  return 1e12;//a[0]视为inf
	if(l>x||r<x)
	  return 0;
	if(l==r)
	  return t[p].v;
	int mid=l+r>>1;
	pushdown(l,r,p);
	return find(l,mid,p<<1,x)|find(mid+1,r,p<<1|1,x);
}
void modify(int l,int r,int p,int x,int y,ll z)//区间赋值修改
{
	if(l>y||r<x)
	  return ;
	if(l>=x&&r<=y)
	{
		t[p].v=z;//懒标记更新
		t[p].s=z*(r-l+1);//大小更新
		t[p].w=1ll*calc(z)*(r-l+1)%d;//区间答案更新
		return ;
	}
	pushdown(l,r,p);
	int mid=l+r>>1;
	modify(l,mid,p<<1,x,y,z);
	modify(mid+1,r,p<<1|1,x,y,z);
	t[p].s=t[p<<1].s+t[p<<1|1].s;
	t[p].w=t[p<<1].w+t[p<<1|1].w;
	return ;
}
void build(int l,int r,int p)//赋初值
{
	if(l==r)
	  return ;
	t[p].v=-1;
	int mid=l+r>>1;
	build(l,mid,p<<1);
	build(mid+1,r,p<<1|1);
	return ; 
}
int main()
{
	int i;
	scanf("%d",&q);
	for(i=1;i<=Z;++i)//光速幂预处理
	  f[i]=1ll*f[i-1]*3%d;
	for(i=1;i<=Z;++i)
	  g[i]=1ll*g[i-1]*f[Z]%d;
	build(1,N,1);
	while(q)
	{
		--q;
		scanf("%d%lld",&m,&b);
		x=query(1,N,1,1,m); 
		if(x>=b)//根本不用修改
		{
			ans=t[1].w%d;
			printf("%d\n",ans);
			continue;
		}
		l=1,r=m;
		while(l<=r)//补题二分
		{
			mid=l+r>>1;
			op=find(1,N,1,mid-1);//求a[pos-1]
			if(query(1,N,1,1,mid-1)+op*(m-mid+1)>=b)
			  p=mid,l=mid+1;
			else
			  r=mid-1;
		}
		w=b-x;//计算w
		b=b-query(1,N,1,1,p-1);
		v=b/(m-p+1);
		x=b%(m-p+1);
		modify(1,N,1,p,p+x-1,v+1);//前半段赋值
		modify(1,N,1,p+x,m,v);//后半段赋值
		l=m+1,r=N-1;
		if(query(1,N,1,m+1,N)>w)//后面取一部分
		{
			while(l<=r)
			{
				mid=l+r>>1;
				op=find(1,N,1,mid+1);//求a[pos+1]
				if(query(1,N,1,m+1,mid)-op*(mid-m)>=w)
				  p=mid,r=mid-1;
				else
				  l=mid+1;
			}
			b=query(1,N,1,m+1,p);
			v=(b-w)/(p-m);
			x=(b-w)%(p-m);
			modify(1,N,1,m+x+1,p,v);//前半段
			modify(1,N,1,m+1,m+x,v+1);//后半段
		}
		else//取光了
		  modify(1,N,1,m+1,N,0);//清空！
		ans=t[1].w%d;
		printf("%d\n",ans);
	}
}
```
