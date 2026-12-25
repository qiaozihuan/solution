# Solution：P10747 [SEERC 2020] Neo-Robin Hood

## 零：写在前面

这篇题解的缺点应该是详细到甚至于有点啰嗦。因为我本人是个蒟蒻，写这篇题解是希望把尽可能多的细节讲给和我一样的人，所以文章可能会有点冗长，神犇可以跳转其他题解。

## 一：题意

给定 $n$ 个人，第 $x$ 个人身上有 $m_{x}$ 块钱，并且需要 $p_{x}$ 块钱，你要在其中选出尽可能多的**二人组合**完成以下操作：

1. 从第一个人（假设其编号为 $i$）身上拿走 $m_{i}$ 块钱。
2. 给第二个人（假设其编号为 $j$）$p_{j}$ 块钱。

求你最多可以选多少对组合。

## 二：思路

首先，如果我们已经选好了一对人，如果**拿 $x$ 的钱再给 $y$ 钱**比**拿 $y$ 的钱再给 $x$ 钱**更优，则一定有不等式如下：

$$
m_{x} - p_{y} \ge m_{y} - p_{x}
$$

移项，让等式一边变量的下标相同以便我们操作，可得：

$$
m_{x} + p_{x} \ge m_{y} + p_{y}
$$

于是我们不妨将每个人按照 $m_{i} + p_{i}$ 从小到大排序，那么一定存在一个分界点，分界点前面的人**只会被给钱**，分界点后面的人**只会被拿钱**，否则会出现 $m_{x} + p_{x} \le m_{y} + p_{y}$，交换 $x$ 和 $y$ 更优。

接下来，如果确定了要选出多少对人（假设这个值是 $k$），我们只需要**贪心**地对于前缀，维护 $p_i$ 的前 $k$ 小和；对于后缀，维护 $m_i$ 的前 $k$ 大和。这个可以使用优先队列在 $\operatorname{O}(n\log n)$ 的时间复杂度里维护。

由此，我们有复杂度为 $\operatorname{O}(n^{2}\log n)$ 的做法：枚举每个答案（从 $0$ 到 $\lfloor \frac{n}{2} \rfloor$），求出前缀前 $k$ 大之和，再去枚举分界点。

---

有了可行的做法，我们就要考虑怎么对其进行优化。

如果要枚举答案，我们不妨思考一下：答案是否具有单调性，可以二分？

当我们枚举答案为 $1$ 的时候，我们会选择分界点左边最小的 $p_{i}$ 和分界点右边最大的 $m_{i}$。

当我们枚举答案为 $2$ 的时候，我们会选择分界点左边第二小的 $p_{i}$ 和分界点右边第二大的 $m_{i}$。

以此类推，当我们枚举答案为 $k$ 的时候，我们会选择分界点左边第 $k$ 小的 $p_{i}$ 和分界点右边第 $k$ 大的 $m_{i}$。付出的 $p_{i}$ 越来越大，而获得的 $m_{i}$ 越来越小，说明答案越大，我们手里剩下的钱就越来越少，到最后变成负数。综上所述，**答案具有单调性，可以二分**。

于是时间复杂度为 $\operatorname{O}(n\log^{2} n)$。

## 三：实现

二分之类的都很简单，这里只讲述如何使用单调队列求前缀前 $k$ 大和（前 $k$ 小同理）：

1. 开一个小根堆，每次往里面丢一个数，同时将当前的和加上这个数。
2. 如果小根堆的大小超过了 $k$，那么将最顶上的数弹出，同时让和减去这个数，于是堆内的数永远是前缀中前 $k$ 大的数。

维护前缀前 $k$ 小只需要将大根堆换成小根堆即可。

code and [record](https://www.luogu.com.cn/record/261099092):

```cpp line-numbers
#include<iostream>
#include<algorithm>
#include<queue>
using namespace std;

int n;
long long m[100005],p[100005];

struct NodeA{ 
	int m,p;
	bool operator < (const NodeA &n) const		//定义运算符方便排序 
	{
		return m + p < n.m + n.p;
	}
}a[100005];

bool check(int k){
	priority_queue<int,vector<int>,greater<int> > quem;		//小根堆，维护后缀m_i的前k大和 
	long long sum = 0;
	for(int i = n;i >= 1;i -= 1)
	{
		quem.push(a[i].m);
		sum += a[i].m;
		if(quem.size() > k)		//维护堆内元素数量不超过k 
		{
			sum -= quem.top();
			quem.pop();
		}
		m[i] = sum;
	}
	priority_queue<int> quep;		//大根堆，维护前缀p_i的前k小和 
	sum = 0;
	for(int i = 1;i <= n;i += 1)	//维护方法同上 
	{
		quep.push(a[i].p);
		sum += a[i].p;
		if(quep.size() > k)
		{
			sum -= quep.top();
			quep.pop();
		}
		p[i] = sum;
	}
	for(int i = k;i <= n - k;i += 1)		//枚举分界点，分界点前的人只会被给钱，分界点后的人只会被偷钱，注意边界 
	{
		if(m[i + 1] - p[i] >= 0)		//注意差一问题 
		{
			return true;
		}
	}
	return false;
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n;
	for(int i = 1;i <= n;i += 1)
	{
		cin>>a[i].m;
	}
	for(int i = 1;i <= n;i += 1)
	{
		cin>>a[i].p;
	}
	sort(a + 1,a + 1 + n);		//以m_i + p_i为关键字从小到大排序 
	int l = 0,r = n / 2;
	while(l < r)			//二分答案 
	{
		int mid = (l + r + 1) >> 1;
		if(check(mid))
		{
			l = mid;
		}
		else
		{
			r = mid - 1;
		}
	}
	cout<<l;
	return 0;
}
```

## 四：写在后面

本文使用 Deepseek 润色（本人文笔实在是烂到飞起，如果直接放出来大家肯定看不懂的）。
