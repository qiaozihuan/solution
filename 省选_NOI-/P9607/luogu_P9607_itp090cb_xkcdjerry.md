提供一个好想好写还常数特别小的做法

---

拆贡献部分其他题解讲的很清楚，这里只放一下结论：

令 $L_x$ 为 $x$ 左侧最靠右的 $\geqslant a_x$ 的值的位置，$R_x$ 为 $x$ 右侧最靠左的 $>a_x$ 的值的位置。（此处认为 $a_0$ 和 $a_{n+1}$ 均为无穷大）  
显然这两个数组可以用单调栈 $O(n)$ 求出来。

那么我们要求的值就变成了：  
$$
F(A)= \sum_{x=1}^n a_x \sum_{i=L_x}^x \sum_{j=x}^{R_x} G(i,j)
$$

---

那么我们现在的目标就转为了求 $\sum_{i=L}^x \sum_{j=x}^R G(i,j)$ 的值，后称该函数为 $SG(L,R)$：  
$$
SG(L,R)=\sum_{i=L}^x \sum_{j=x}^R \gcd(G(i,x),G(x,j))
$$

由于 $\gcd(x,y)|x, \gcd(x,y)|y$，所以若 $\gcd(x,y) \neq x$，一定有 $\gcd(x,y) \leqslant \dfrac{x}2$。

由此可得，对于给定的 $x$，$G(i,x)$ 和 $G(x,j)$ 最多有 $\log a_x$ 种不同的取值。如果能够确定每个取值出现的次数，那就可以 $O(\log^2 V)$ 枚举取值对来计算 $SG$ 的值了。

这里用到了一个和 [CF1834E](https://www.luogu.com.cn/problem/solution/CF1834E) 类似的 trick：

（为了简明起见一下均以 $G(x,j)$ 作为例子，$G(i,x)$ 与之大同小异）

首先考虑如果已经求出来每个取值出现的次数，如何高效贮存：  
我们可以从左向右记录每次 $\gcd$ 改变的位置。那么每段区间的值就是这个区间左边的位置对应值的 $\gcd$ 和，而长度（出现次数）就是相邻位置的差。


先证个定理：若 $G(x,i)=G(x,i-1)$，则 $G(x-1,i)=G(x-1,i-1)$。    证明：  
因为 $G(x,i)=G(x,i-1)$，那么有 $G(x,i-1)|a_i$。  
又因为 $G(x-1,i-1)=\gcd(a_{x-1},G(x,i-1))$，所以 $G(x-1,i-1)|G(x,i-1)$。  
由此可得 $G(x-1,i-1)|a_i$，即 $G(x-1,i)=G(x-1,i-1)$。  
故证

**换句话说，以 $x$ 作为左端点时未使 $\gcd$ 改变的值，以 $x-1$ 作为左端点的时候也不会使 $\gcd$ 改变。**

那么自然而然的引出这个思路：  
从右往左扫，对于每个值维护以它为左端点时 $\gcd$ 改变的位置。  
为 $i$ 计算位置集合的时候，先插入自己所在的位置，然后把 $i+1$ 对应的改变位置一一应用到目前 $\gcd$ 上，如果改变了 $\gcd$ 那就插入到自己的位置集合里，否则忽略。

这里文字说着比较晦涩难懂，代码会清楚很多：

```c++
for(int i=n;i>=1;i--)
{
	right[i].push_back(i); int tmp=a[i];
	for(auto j:right[i+1]) if(gcd(tmp,a[j])!=tmp)
		tmp=gcd(tmp,a[j]), right[i].push_back(j);
}
```

由于每次 $\gcd$ 变化至少减少一半，那么每个变化数组最多有 $\log V$ 个值，维护数组的复杂度为 $O(n \log V)$。  
而由于 $\gcd$ 的值从 $a_i$ 单调递减，所以运行 $\gcd$ 的复杂度也是 $O(n \log V)$ 的。  
因此这段代码的总复杂度为 $O(n \log V)$。

---

现在我们有了每个值作为 $\max$ 的贡献范围和每个值左右 $\gcd$ 的值和数量，只需要把两个组合在一起就行了。注意上面求的 $\gcd$ 变化点是全局的，裁剪到给定的范围内即可。

用不到任何数据结构（除非你算 `vector`）

```c++
#include <cstdio>
#include <vector>
#define N 200010
#define P 1000000007
int n,a[N];
std::vector<int> left[N],right[N];
int fl[N],fr[N],stk[N],top;
int gcd(int x,int y) {return y?gcd(y,x%y):x;}
int main()
{
	scanf("%d",&n); for(int i=1;i<=n;i++) scanf("%d",a+i);
	//维护向左的 gcd 变化点
	for(int i=1;i<=n;i++)
	{
		left[i].push_back(i); int tmp=a[i];
		for(auto j:left[i-1]) if(gcd(tmp,a[j])!=tmp)
			tmp=gcd(tmp,a[j]), left[i].push_back(j);
	}
	//维护向右的 gcd 变化点
	for(int i=n;i>=1;i--)
	{
		right[i].push_back(i); int tmp=a[i];
		for(auto j:right[i+1]) if(gcd(tmp,a[j])!=tmp)
			tmp=gcd(tmp,a[j]), right[i].push_back(j);
	}
	//维护每个数左边第一个>=它的
	top=0; for(int i=1;i<=n;i++)
	{
		while(top&&a[stk[top]]<a[i]) top--;
		fl[i]=top?stk[top]:0;
		stk[++top]=i;
	}
	//维护每个数右边第一个>它的
	top=0; for(int i=n;i>=1;i--)
	{
		while(top&&a[stk[top]]<=a[i]) top--;
		fr[i]=top?stk[top]:n+1;
		stk[++top]=i;
	}
	//对于每个数统计答案
	long long ans=0;
	for(int i=1;i<=n;i++)
	{
		//裁剪范围
		while(!right[i].empty()&&right[i].back()>=fr[i]) right[i].pop_back();
		right[i].push_back(fr[i]);
		while(!left[i].empty()&&left[i].back()<=fl[i]) left[i].pop_back();
		left[i].push_back(fl[i]);

		int tr=a[i],lastr=i;
		for(auto j:right[i])
		{
			int tl=a[i],lastl=i;
			for(auto k:left[i])
			{
				(ans+=1ll*(lastl-k)*(j-lastr)%P*gcd(tl,tr)%P*a[i])%=P;
				tl=gcd(tl,a[lastl=k]);
			}
			tr=gcd(tr,a[lastr=j]);
		}
	}
	printf("%lld",ans);
}
```

不做任何卡常就能跑到 [4.64s](https://www.luogu.com.cn/record/132709637)，本文写的时候是最优解第二页上半部分。

~~如果有谁以这个为基础卡常冲到最优解前面请务必在下面评论让我更新本文~~
