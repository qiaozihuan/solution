## 思路
首先可以发现的是一个撤销操作，无论它优先级多大，它能够撤销的操作都是一定的。

可以画个图。

![](https://cdn.luogu.com.cn/upload/image_hosting/ksbjca7u.png)

打钩是处于活跃状态。

丑陋的但是我们可以看到，如果最后一个操作它不被撤销，那么前面的 $-3$ 操作就不可能被撤销，再次推广，能被撤销的应该只有第 $2$ 个和第 $6$ 个这么两个操作。

然后就发现当前局面维护一个单调栈，在上面二分就可以了。

再来处理撤销操作的影响。

发现若 $i$ 操作撤销了 $j$ 操作，相当于在 $j-1$ 时刻后直接加入 $i$ 操作而忽略其他操作。

有点玄乎，我们再拿图来。

最后一个操作撤销了第三个操作，如上分析可知能被撤销的只有第 $2$ 个和第 $6$ 个操作，中间完全可以忽略。

感性理解就是中间的要么是单调栈里没有，要么撤销完了，要么优先级太高不能撤销。

这样就好了，使用可持久化数据结构维护就行了。

但是我太菜不会主席树啊，那要怎么办？

直接建树维护可持久化栈。

这里不过多赘述，可以出门左转 [P6182](https://www.luogu.com.cn/problem/P6182)。

然后在上面简单倍增一下就好了。

## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=3e5+5;
int n,a[N],minn[N][30],f[N][30],ans[N],tim[N],now,tot;
int main()
{
	scanf("%d",&n);
	for (int i=1;i<=n;i++)
	{
		scanf("%d",&a[i]);
		if (!now)now=++tot,ans[tot]=a[i],tim[i]=now;
		else
		{
			if (a[i]>0)f[++tot][0]=now,now=tot,ans[now]=a[i],tim[i]=now,minn[now][0]=0;
			else
			{
				for (int j=29;j>=0;j--)if (minn[now][j]>=-a[i])now=f[now][j];
				if (minn[now][0]>=-a[i])now=f[now][0];
				f[++tot][0]=tim[now-1],tim[i]=tot,now=tot,ans[now]=ans[f[now][0]],minn[now][0]=-a[i];
			}
		}
		for (int i=1;(1<<i)<=n;i++)f[now][i]=f[f[now][i-1]][i-1],minn[now][i]=min(minn[now][i-1],minn[f[now][i-1]][i-1]);
		printf("%d\n",ans[now]);
	}
	return 0;
}
```
