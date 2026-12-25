# P3256 赛车
## 单调栈
本人认为的性价比最高的解题算法。

时间快，易于理解。
### 单调栈基本原理
如果有一个解比在栈顶的解更优，那么就让栈顶出栈，然后继续比较下去，直到比不下去为止，再将该解入栈。
## 解题思路
乍一看，我们发现，在两辆车中有这几种情况需要讨论：
- 起点相同，速度不同；
- 起点不同，速度相同；
- 起点不同，速度不同。

但无论是以上哪一种情况，我们都能用同一种方法解决：
![](https://cdn.luogu.com.cn/upload/image_hosting/6imiay86.png)
三种颜色代表三辆不同的车。
很明显，**红色代表的车在超越蓝色代表的车而获得领先前，就已经被黄色车超车了**，所以它无法领奖。
依照该结论，我们可以得到以下代码：

```cpp
double time(car a,car b)//计算超车时间。因为时间可能是小数所以返回值是double类型。
{
	return (a.k - b.k) * 1. / (b.v - a.v);
}
int main()
{
    for (int i = 1;i <= n;i++)//枚举每一辆车。
	{
        while (!sta.empty() && time(c[i],sta.top()) < sta.top().t)//控制出栈。
        {
        	c[i].t = time(c[i],sta.top());//更新获得领先的时间。
        	sta.pop();
		}
		if (sta.empty())//特判。
		{
			c[i].t = 0;
		}
        sta.push(c[i]);//入栈。
	}
```
**但很可惜，这是错的，** [就像这样](https://www.luogu.com.cn/record/199319309)。

因为这段代码无法解决一种情况：**起点相同，速度相同**。

在这段代码中处理该情况，time 函数会进行一个除以零的操作；如果这两辆车都能领奖的话，程序只会输出他们中的其中一个。

其实解决这个代码的问题只需要给 time 函数特判，并给完全相同的辆车之中选一个代表去参赛，判断代表能不能领奖就行了。

# 奉上 AC 代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
struct car
{
	int k,v,id;//起点，速度，编号。
	double t;//获得领先的时间。
}c[10005],c2[10005];//定义数组，c 为参与排序的数组，c2 为原数组对照。
int n;
car ans[10005];
stack <car> sta;
vector <int> win[10005];//用于绑定完全相同的两辆车的数组。
double time(car a,car b)//计算 a 车超越 b 车的时间，时间可能是小数所以用double。
{
	if (a.v == b.v && a.k == b.k)//如果两辆车完全相同。
	{
		return b.t;
	}
	return (a.k - b.k) * 1. / (b.v - a.v);//计算速度。
}
bool cmp1(car a,car b)
{
	if(a.v == b.v) return a.k > b.k;//如果两车速度相同就让起点靠前的车排前面。
	return a.v < b.v;
}
bool cmp2(car a,car b)
{
	return a.id < b.id;//因为栈中的车辆的原始顺序可能不一，所以以编号再排一次。
}
int main()
{
	cin >> n;
	for (int i = 1;i <= n;i++)
	{
		int x;
		cin >> x;
		c[i].k = x,c[i].id = i;
		win[i].push_back(i);//最开始每辆车与自己绑定。
		c2[i].k = x,c2[i].id = i;
	}
	for (int i = 1;i <= n;i++)
	{
		int x;
		cin >> x;
		c[i].v = x;
		c2[i].v = x;
	}
	sort(c + 1,c + n + 1,cmp1);
	for (int i = 1;i <= n;i++)
	{
		if(sta.size())
		{
			if (c[i].v == sta.top().v)
	        {	
	        	if(c[i].k == sta.top().k)
	        		win[sta.top().id].push_back(c[i].id);//如果两车完全相同则将两车绑定，因为经过排序后两辆相同的车一定会被排到一起，所以无需写在循环中。
	        	continue;
			}
		}
        while (!sta.empty() && time(c[i],sta.top()) < sta.top().t)//控制出栈。
        {
        	sta.pop();
		}
		if (sta.empty())//特判，如果栈为空则说明该车在一开始就获得了领先。
		{
			c[i].t = 0;
		}
		else
		{
			c[i].t = time(c[i],sta.top());//否则该车获得领先的时间就是它超越栈顶车的时间。
		}
		sta.push(c[i]);
	}
	int cnt = sta.size();
	int cnt2 = 0;
	for (int i = 1;i <= cnt;i++)
	{
		for (auto j : win[sta.top().id])
		{
			ans[++cnt2] = c2[j];//将每辆与栈中车辆绑定的车加入答案中。
		}
		sta.pop();
	}
	sort(ans + 1,ans + cnt2 + 1,cmp2);
	cout << cnt2 << endl;
	for (int i = 1;i <= cnt2;i++)
	{
		cout << ans[i].id << ' ';//按序输出。
	}
	return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/200463547)

欢迎大家指出不足。

点个赞呗。
