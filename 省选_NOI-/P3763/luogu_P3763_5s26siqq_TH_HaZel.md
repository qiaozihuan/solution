截至 2026/10/06 为最优解第一，且为第三用时的 $\frac{3}{4}$。
![](https://cdn.luogu.com.cn/upload/image_hosting/nz3qkuib.webp)
2026/03/19:

根据管理大大解释，修改了错误的时间复杂度，~但还是能创飞 FFT~。

更新了代码。

2026/10/06:

询问 gpt 获得了更准确的时间复杂度，并且有了 $O(k \log n)$ 做法。gpt 太牛了。

# 前言
**本题解为偏~瞎搞~娱乐做法，建议 $k$ 较小时使用，仅供参考。**

在我打这篇文章的前一天（1 月 19 日），我亲爱的机房好友 @[卡帕瓦\_KAPawa](luogu://user/1271334) 为我们出了一道练习题（判断两个区间字符不相同的个数是否 $>k$，$k \le 2$）。我在次日寻找 FFT 练习题时，发现了这道题：这不就是 $k=3$ 的情况吗！于是，我惊喜地写下了这篇题解，拿下最优解。
# 正文
我们考虑一步步来，对于 $k \in [0,3]$，我们分别考虑。
### $k=0$ 时
对于 $k=0$ 的情况，其实就是判断两个区间是否相等。于是用哈希就可以做。时间复杂度为 $O(1)$。
### $k=1$ 时
这种情况，需要我们略微思考，也是这种做法的突破点，~~想到了你就能AC~~。

**下文用 $0$ 代表两个位置字符相同，$1$ 代表两个位置字符不同。**

我们不妨重新思考一下哈希的作用。它可以快速查询两个区间是否相等。可现在可能有多个不同的位置，而我们的哈希只能返回布尔值（相等或不等），也就是**哈希能判断一个区间是否有 $1$**。不妨考虑分治，每次将区间一分为二。

因为我们并不需要知道确切多少个位置为 $1$，只需要知道不同的位置是否 $>1$，我们在~~搜索~~分治时只需要搜索到两个 $1$，就可以退出。

放几张图。

![](https://cdn.luogu.com.cn/upload/image_hosting/91f4jhai.png)

对于这种情况，原序列一定相等。

![](https://cdn.luogu.com.cn/upload/image_hosting/paci7b3q.png)

对于这种情况，**一定存在至少两个 $1$**。我们并不需要知道确切值。

![](https://cdn.luogu.com.cn/upload/image_hosting/stz5j6b0.png)

对于这种情况，递归有 $1$ 的子区间。

#### 代码
```cpp
inline int work1(int l1,int r1,int l2,int r2)
{
	if(l1==r1)
	{
		if(s[l1]==s[l2])return 0;
		else return 1;
	}//尾部特判

	int m1=l1+r1>>1,m2=l2+r2>>1;
	int b1=(qr(l1,m1)!=qr(l2,m2)),b2=(qr(m1+1,r1)!=qr(m2+1,r2));

	if(b1+b2==0)return 0;//全是 0
	if(b1+b2==2)return 2;//全有 1

	if(b1)return work1(l1,m1,l2,m2);
	if(b2)return work1(m1+1,r1,m2+1,r2);//递归左/右区间

	return 0;
}
```
时间复杂度：$T(n)=T(\frac{n}{2})+O(1)$，为 $O(\log n)$。
### $k=2$ 时
对于**第一、三种**情况，与 $k=1$ 相同，不再赘述。

对于第二种情况，我们依旧画图理解。

![](https://cdn.luogu.com.cn/upload/image_hosting/e75vg9bg.png)

如图所示，我们固定住其中一个子区间的值，调用两次 `work1` 即可。
#### 代码
```cpp
inline int work2(int l1,int r1,int l2,int r2)
{
	if(l1==r1)
	{
		if(s[l1]==s[l2])return 0;
		else return 1;
	}

	int m1=l1+r1>>1,m2=l2+r2>>1;
	int b1=(qr(l1,m1)!=qr(l2,m2)),b2=(qr(m1+1,r1)!=qr(m2+1,r2));

	if(b1+b2==0)return 0;
	if(b1+b2==2){return work1(l1,m1,l2,m2)+work1(m1+1,r1,m2+1,r2);}//固定其中一个，找另一个

	if(b1)return work2(l1,m1,l2,m2);
	if(b2)return work2(m1+1,r1,m2+1,r2);
	return 0;
}
```
时间复杂度：$T(n)=T(\frac{n}{2})+O(1)$，为 $O(\log n)$。
### $k=3$ 时
分析同 $k=2$。调用两遍 `work2` 即可。

#### 代码
```cpp
inline int work3(int l1,int r1,int l2,int r2)
{
	if(l1==r1)
	{
		if(s[l1]==s[l2])return 0;
		else return 1;
	}

	int m1=l1+r1>>1,m2=l2+r2>>1;
	int b1=(qr(l1,m1)!=qr(l2,m2)),b2=(qr(m1+1,r1)!=qr(m2+1,r2));

	if(b1+b2==0)return 0;
	if(b1+b2==2){return work2(l1,m1,l2,m2)+work2(m1+1,r1,m2+1,r2);}

	if(b1)return work3(l1,m1,l2,m2);
	if(b2)return work3(m1+1,r1,m2+1,r2);
	return 0;
}
```
### $k$ 为任意值时
递归即可。
```cpp
inline int work(int k,int l1,int r1,int l2,int r2)
{
  if(l1==r1)
	{
		if(s[l1]==s[l2])return 0;
		else return 1;
	}
	int m1=l1+r1>>1,m2=l2+r2>>1;
	int b1=(qr(l1,m1)!=qr(l2,m2)),b2=(qr(m1+1,r1)!=qr(m2+1,r2));
	if(b1+b2==0)return 0;
	if(b1+b2==2)
	{
		if(k==1)return 2;
		else return work(k-1,l1,m1,l2,m2)+work(k-1,m1+1,r1,m2+1,r2);
	}
	if(b1)return work(k,l1,m1,l2,m2);
	if(b2)return work(k,m1+1,r1,m2+1,r2);
	return 0;
}
```
### 时间复杂度

时间复杂度为 $O(\min\{2^k,n\}\log n)$。

## 整体代码
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
string s;
unsigned long long hs[500010],pw[500010];
const int bs=131;
inline unsigned long long qr(int l,int r)
{
	return hs[r]-hs[l-1]*pw[r-l+1];
}
inline int work(int k,int l1,int r1,int l2,int r2)
{
  if(l1==r1)
	{
		if(s[l1]==s[l2])return 0;
		else return 1;
	}
	int m1=l1+r1>>1,m2=l2+r2>>1;
	int b1=(qr(l1,m1)!=qr(l2,m2)),b2=(qr(m1+1,r1)!=qr(m2+1,r2));
	if(b1+b2==0)return 0;
	if(b1+b2==2)
	{
		if(k==1)return 2;
		else return work(k-1,l1,m1,l2,m2)+work(k-1,m1+1,r1,m2+1,r2);
	}
	if(b1)return work(k,l1,m1,l2,m2);
	if(b2)return work(k,m1+1,r1,m2+1,r2);
	return 0;
}
void solve()
{
	cin>>s;
	int n=s.size();
	string s1;
	cin>>s1;
	int len=s1.size();
	s=' '+s;
	s+=s1;//我根据他那道题的代码直接复制的，因此字符串拼接了
	pw[0]=1;
	for(int i=1;i<s.size();i++)hs[i]=hs[i-1]*bs+s[i]-'a',pw[i]=pw[i-1]*bs;
	int ans=0;
	for(int i=1;i<=n-len+1;i++)
	{
		int l1=i,r1=i+len-1,l2=n+1,r2=s.size()-1;
		ans+=(work(3,l1,r1,l2,r2)<=3);
	}
	cout<<ans<<'\n';
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int t;
	cin>>t;
	while(t--)solve();
}

```

## 更为优的做法

注意到我们每次递归时，都调用了两遍 `work(k-1,...)`，这会使函数调用接近 $2^{k-1}$ 次。

那么如何优化呢？

很糖的做法是，我先找到左子树的 `work` 返回值 $cnt$，然后拿 $k-cnt$ 来调用右子树。这样左右子树的 $k$ 值之和始终一定，那么递归层数将会大大下降。可以证明与 $k$ 同阶。

单次询问时间复杂度约为 $O(k\log n-\log k)$。

```cpp line-numbers
inline int work(int k,int l1,int r1,int l2,int r2)
{
	if(l1==r1)
	{
		if(s[l1]==s[l2])return 0;
		else return 1;
	}
	int m1=l1+r1>>1,m2=l2+r2>>1;
	int b1=(qr(l1,m1)!=qr(l2,m2)),b2=(qr(m1+1,r1)!=qr(m2+1,r2));
	if(b1+b2==0)return 0;
	if(k==0)return 1;
	if(b1+b2==2)
	{
		if(k==1)return 2;
		else
		{
			int cnt=work(k-1,l1,m1,l2,m2);
			if(cnt>=k)return k+1;
			return cnt+work(k-cnt,m1+1,r1,m2+1,r2);
		}
	}
	if(b1)return work(k,l1,m1,l2,m2);
	if(b2)return work(k,m1+1,r1,m2+1,r2);
	return 0;
}
```

::::success[更为精确的时间复杂度 By ChatGPT]
设原串长度为 $n$，模式串长度为 $m$，允许最多 $k$ 个不同字符。以下分析假设哈希不碰撞。

:::info[$2^k \log m$：原始版本]
原始版本在左右两半都不同时，对两个子区间分别传入 `k-1`。

每条递归路径最多分叉 $k-1$ 次，因此最多形成 $2^{k-1}$ 条路径。同时，第 $d$ 层最多有 $2^d$ 个节点，且同一层的区间互不相交，节点数不超过 $m$。

令

$$
B=\min\{2^{k-1},m\},\qquad k\ge1.
$$

则第 $d$ 层节点数最多为

$$
\min\{2^d,B\}.
$$

递归深度最多为 $\lceil\log_2m\rceil$，因此单次调用的复杂度为

$$
O\left(\sum_{d=0}^{\lceil\log_2m\rceil}\min\{2^d,B\}\right)
=
O\left(B\left(1+\log_2\frac mB\right)\right).
$$

前面约 $\log_2B$ 层的节点数逐层翻倍，总和为 $O(B)$；之后每层最多有 $B$ 个节点，剩余约 $\log_2(m/B)$ 层。

这个最坏界可以达到。假设 $m$ 是二的幂，且 $B=2^{k-1}\le m$。把比较区间均分成 $B$ 块，每块恰好有一个不同字符：

- 前 $k-1$ 层，每个区间的左右两半都有不同字符，所以全部分叉，产生 $B$ 个节点。
- 此时每个节点的 `k` 都变成 `1`，而区间内只有一个不同字符，因此只向包含它的那一半递归。
- 这 $B$ 条路径，各自还要走 $\log_2(m/B)$ 层才能到达不同字符。

总调用数为

$$
\Theta\left(B\left(1+\log_2\frac mB\right)\right).
$$

若 $2^{k-1}>m$，可以让每个字符都不同，使递归展开整棵二分树，达到 $\Theta(m)$。

因此，保持原来的递归规则，这个最坏界已经是紧的。
:::

:::info[$k \log m$：共享额度版本]
共享额度版本先计算左半的不同字符数 `cnt`，再给右半传入剩余额度 `k-cnt`；一旦确定超过额度，就直接返回。

因此，最多深入定位 $k$ 个不同字符，每个字符对应的递归路径长度为 $O(\log m)$，得到单次复杂度

$$
O(k\log m),\qquad k\ge1.
$$

还可以逐层统计，得到更紧的界。令

$$
K=\min\{k,m\}.
$$

第 $d$ 层的调用数为

$$
O\left(\min\{2^d,K\}\right).
$$

因为递归最多展开到 $O(k)$ 条包含不同字符的路径，而这些路径旁边被直接判定的区间，只增加常数倍的调用数。

所以单次复杂度为

$$
\boxed{
O\left(K\left(1+\log_2\frac mK\right)\right)
}.
$$

例如，当 $m=1024$、$k=8$ 时，粗略界对应的表达式为

$$
k\log_2m=80,
$$

更紧的表达式为

$$
k\left(1+\log_2\frac mk\right)=64.
$$

这里比较的是复杂度表达式，不是精确调用次数。区别在于：前面尚未分出 $k$ 条路径的层，不必全部按 $k$ 个节点计算。当 $k$ 接近 $m$ 时，复杂度为 $O(m)$。

若 $n\ge m$，整个程序包含 $O(n+m)$ 的哈希预处理，以及 $n-m+1$ 次匹配，总时间复杂度为

$$
\boxed{
O\left(n+m+(n-m+1)K\left(1+\log_2\frac mK\right)\right)
}.
$$

当 $k=0$ 时，单次调用只需常数次比较，复杂度为 $O(1)$，整个程序的复杂度为 $O(n+m)$。
:::

::::
