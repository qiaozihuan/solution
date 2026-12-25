# [P10747 [SEERC2020] Neo-Robin Hood](https://www.luogu.com.cn/problem/P10747) 题解
楼下的题解第一遍看理解了好一会，我来写一份更详细的。

## 正解：二分加排序

1. 因为每一户人家只能进行一次操作，所以最多也只能偷 $\lfloor n/2 \rfloor$ 户人家（因为最后不能有仇恨）。

2. 由于题目没有说按顺序操作，所以可以考虑这样一件事：如果对 $i,\,j$ 进行操作，那么 $m_i-p_j \geq m_j-p_i$，要不然的话还不如反过来，所以我们移一下项，得：$m_i+p_i \geq m_j+p_j$，所以我们就可以开一个结构体，按照 $m_i+p_i$ 排序。

3. 如果不能偷 $i$ 户人家，那么一定不能偷大于 $i$ 户人；如果能偷 $i$ 户人家，那么一定能偷小于 $i$ 户人，所以我们考虑从 $0$ 到 $\lfloor n/2 \rfloor$ 二分。

### 关于为什么二分
不知道有没有人和我当时一样，不理解为什么要二分，这里我就说一下。

我们并不是按照排序一个一个操作，而是寻找 $mid$ 前的 $m_i$ 的最大值与 $mid$ 后的 $p_i$ 的最小值，这样才能保证最优，所以需要二分。

关于寻找 $mid$ 前的 $m_i$ 的最大值与 $mid$ 后的 $p_i$ 的最小值，用一个优先队列（dalao好像都说堆）就可以了。

### 关于 check 小细节
代码中的 check 部分中可以全部入队再扫一下，但看了楼下大佬的写法之后，采用了前 $k$ 个入队，其他替换的方法。这种方法的正确性是有保障的，因为 $k$ 一定不会大于 $\lfloor n/2 \rfloor$（具体原因见前文），所以就算前 $k$ 个都没有贡献，后面也能换回来。

而且这样代码会快一些。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long//不开long long见祖宗
const int maxn = 100010;
struct family{//结构体
	int m,p;
}f[maxn];
int n,m[maxn],p[maxn],l,r,mid,t,mm,money1[maxn],money2[maxn];
bool cmp(family x,family y)
{
	return x.m + x.p > y.m + y.p;
}
bool check(int k)
{
	priority_queue<int,vector<int>,greater<int> > q;//大根堆
	t = 0;
	for(int i = 1;i <= n;i++)
	{
		if(q.size() < k) 
		{
			q.push(f[i].m);//入队
			t += f[i].m;
		}
		else 
		{
			mm = q.top();q.pop();//替换更大的m
			t -= mm;
			t += max(mm,f[i].m);
			q.push(max(mm,f[i].m));
		}
		money1[i] = t;//此时的钱
	}
	priority_queue<int> qq;//小根堆
	t = 0;
	for(int i = n;i >= 1;i--)
	{
		if(qq.size() < k)
		{
			qq.push(f[i].p);//入队
			t += f[i].p;
		}
		else
		{
			mm = qq.top();qq.pop();//替换更小的p
			t -= mm;
			t += min(mm,f[i].p);
			qq.push(min(mm,f[i].p));
		}
		money2[i] = t;//扣的钱
	}
	for(int i = k;i + k <= n;i++)
	{
		if(money1[i] >= money2[i + 1]) return 1;//如果花的钱没有偷的多，就return 1
	}
	return 0;
}
signed main()
{
	ios::sync_with_stdio(false);cin.tie(nullptr);cout.tie(nullptr);
	cin >> n;
	for(int i = 1;i <= n;i++)
	{
		cin >> f[i].m;
	}
	for(int i = 1;i <= n;i++)
	{
		cin >> f[i].p;
	}//初始化
	sort(f + 1,f + 1 + n,cmp);//排序
	l = 1,r = n / 2;
	while(l <= r)//二分
	{
		mid = (l + r) >> 1;
		if(check(mid)) l = mid + 1;
		else r = mid - 1;
	}
	cout << r << '\n';
	return 0;//又切一道紫
}
```
