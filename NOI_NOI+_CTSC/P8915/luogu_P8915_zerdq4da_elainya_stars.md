# [P8915 [DMOI-R2] 回到过去](/problem/P8915) 题解

## 思路

题面很好读。因为 $n,m \le 10^9$，所以不能做任何的遍历。又因为 $2 \le k \le 3$，所以可以分类讨论。

要求不相邻的，很容易发现求相邻会更简单。所以用总相邻数数减去相邻的就行了。定义总点数 $all=n \times m-t$。

:::info[组合表示方法]

$\displaystyle{x \choose y}$ 表示从 $x$ 个元素里选择 $y$ 个元素的方案数。

:::

### 一、$k=2$

要求相邻，如果分横纵两种情况会比较麻烦（其实是我不会）。所以，仔细想可以想到，建二维矩阵图。

![](https://cdn.luogu.com.cn/upload/image_hosting/dpx0g5tg.png)

这样相邻点数就变成了边数。但如果有障碍物的话算边数非常难（其实也是我不会）。

![](https://cdn.luogu.com.cn/upload/image_hosting/4qd9po8x.png)

因为矩阵图里一个点最多有 $4$ 个度，所以边数可以用总度数 $/2$ 来计算。度数怎么算？待会再说，先当我们知道每个点的度数了，$cnt_i$ 为度数为 $i$ 的点的个数。那答案就是**总点数**减去**相邻数**（图的总边数下面用 $E$ 表示，相邻数用 $near$ 表示）：

$$ E=\frac{\sum deg}{2}=\frac{cnt_1+2\times cnt_2+3\times cnt_3+4\times cnt_4}{2}$$

$$near=E$$

$$ans={all \choose 2}-near=\frac{all\times(all-1)}{2}-near$$

### 二、$k=3$

不合法的方案为：选出的三个点中**至少有一对相邻**，即先选一条边，再从剩下的 $all-2$ 个点里**任选**一个点，即：

$$near=E\times(all-2)$$

但是！会有重复：这三个点在一条链上。如下图。

![](https://cdn.luogu.com.cn/upload/image_hosting/d9eyfdry.png)

所以我们多减了一次这种情况，要把这种情况加回来。考虑一条链是怎么形成的？**一个点有 $\ge 2$ 个出度，则她左右两个点与她自己可以组成一条链**。详细说的话，分类讨论。

- $deg=2$：形成 $1$ 条链。
- $deg=3$：$3$ 个度里选 $2$ 个，$\displaystyle{3\choose 2}=3$ 条链。
- $deg=4$：$4$ 个度里选 $2$ 个，$\displaystyle{4\choose 2}=6$ 条链。

也就是说，总链数为（下面用 $chain$ 表示）：

$$chain=cnt_2+3\times cnt_3+6\times cnt_4$$

所以答案为：

$$ans={all\choose 3}-near+chain=\frac{all\times(all-1)\times(all-2)}{6}-near+chain$$

上述代码实现如下：

```cpp
int all=n*m-t;
int inv2=qpow(2,mod-2);
int inv6=qpow(6,mod-2);
// 求逆元
int sum=((cnt[1]%mod + 2*cnt[2]%mod + 3*cnt[3]%mod + 4*cnt[4]%mod)%mod) * inv2%mod;
if(k==2)
{
	int now=all%mod * ((all-1)%mod)%mod * inv2%mod;
	int near=sum;
	cout<<(now-near+mod)%mod<<'\n';
}
if(k==3)
{
	int now=all%mod * ((all-1)%mod)%mod * ((all-2)%mod)%mod * inv6%mod;
	int near=sum*((all-2)%mod)%mod;
	int chain=(cnt[2] + 3*cnt[3] + 6*cnt[4])%mod;
	cout<<((now-near+chain)%mod+mod)%mod<<'\n';
}
```

### 三、计算度数

为了计算出 $cnt$，我们就得求出每个点的度数，要开个 $10^9\times 10^9$ 的数组直接炸了，所以得想别的办法。仔细想会发现不在**边界**或**障碍物**周围的点度数都是 $4$，所以我们不用管她们，只用考虑有影响的点就行了，最多也就 $10^5$ 个，但是我们还得知道下表，所以理想方案：$p_{\text{一个坐标}}=\text{一个数值}$，没错，用 `map<一个结构体或pair,int> >`。

首先预处理没有任何障碍物的情况，很明显：

- $cnt_1=0$
- $cnt_2=4$
- $cnt_3=(n-2)\times 2+(m-2)\times 2$
- $cnt_4=(n-2)\times(m-2)$

**特殊情况 1**：如果 $n=1$ 并且 $m=1$，答案为 $0$，直接输出。  
**特殊情况 2**：如果 $n=1$ 或 $m=1$ 的时候，$cnt_1=2,cnt_2=\max(n,m)-2$，需要特判。

然后处理每一个障碍物，坐标设为 $x,y$。显然，$p_{x,y}=-1$（障碍物），然后 $x,y$ 周围四格度数 $-1$。要用 `map` 记录所有障碍物和周围四格的点的度数，以防出现“障碍物扎堆”或“障碍物堆在角落或边界”的情况导致计算混乱。

```cpp
int cal(int x,int y) // 计算当前点（特殊点）的度数，并塞进map
{
	if(mp.count({x,y})) return mp[{x,y}];
 	// 有了的话直接返回
	int now=4;
	if(x==1) now--;
	if(x==n) now--;
	if(y==1) now--;
	if(y==m) now--;
	return mp[{x,y}]=now;
}
```

```cpp
int dir[4][2]={{0,1},{0,-1},{-1,0},{1,0}};
cnt[1]=0,cnt[2]=4,cnt[3]=(n-2)*2+(m-2)*2;
cnt[4]=(n-2)*(m-2);
if(n==1 && m==1) // 特殊情况1
{
	for(int i=1,x,y;i<=t;i++) cin>>x>>y;
	cout<<"0\n";
	continue;
}
if(n==1 || m==1) // 特殊情况2
	cnt[1]=2,cnt[2]=(n==1 ? m : n)-2,
	cnt[3]=cnt[4]=0;
for(int _=1,x,y;_<=t;_++)
{
	cin>>x>>y;
	cnt[cal(x,y)]--; // 当前点成障碍了，cnt[当前点度数]--
	mp[{x,y}]=-1; // 成障碍了
	for(int i=0;i<4;i++) // 相邻点
	{
		int nx=x+dir[i][0],ny=y+dir[i][1];
		// 新点坐标
		if(inArea(nx,ny)) // 没超边界
		{
			int now=cal(nx,ny); // 当前这个点的度数
			if(now==-1) continue; // 还是障碍
			mp[{nx,ny}]--; // 这个点少一度（因为旁边有障碍物）
			cnt[now]--,cnt[now-1]++; // 记录cnt变化
		}
	}
}
```

## Code

上面给了部分代码，完整版仅需拼凑一下，就不给了。

点个赞再走吧 qwq。
