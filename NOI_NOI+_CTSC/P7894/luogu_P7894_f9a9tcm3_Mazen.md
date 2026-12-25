## 题解
### 提供一种相对简单的做法：离线处理+模拟

考虑两枚相邻的不动棋子 $a_i$ , $a_{i+1}$ 之间的区域，

我们发现最大跳跃次数相同的位置是连续的（图中相同颜色的一段代表最大跳跃次数相同的位置）。

![](https://cdn.luogu.com.cn/upload/image_hosting/tp2hhgmx.png)

因此我们可以只记录每一段的左右端点以及这一段的最大跳跃次数。

然后考虑将 $(a_i,a_{i+1})$ 区间每个位置的最大跳跃次数转移到 $(a_{i+1},a_{i+2})$。

设两段区间长度分别为 $l_1$,$l_2$。

>#### 1. $l_1 = l_2$ 时
>
>显然，将 $(a_i,a_{i+1})$ 中每一段反转后插入 $(a_{i+1},a_{i+2})$ 中即可。
>
>![](https://cdn.luogu.com.cn/upload/image_hosting/l3cdi63s.png)
>
>#### 2. $l_1 < l_2$ 时
>
>先将 $(a_i,a_{i+1})$ 中每一段反转后插入 $(a_{i+1},a_{i+2})$ 中，
>
>再在 $(a_{i+1},a_{i+2})$ 后面加上一段最大跳跃次数为 $0$ 的一段。
>
>![](https://cdn.luogu.com.cn/upload/image_hosting/mpd0qqlq.png)
>
>#### 3. $l_1 > l_2$ 时
>
>我们发现 $(a_{i+1},a_{i+2})$ 不够长，此时只需将多余的段扔掉即可。
>
>![](https://cdn.luogu.com.cn/upload/image_hosting/l59ebc1n.png)
>
转移后每一段的最大跳跃次数即为上一段的答案 $+1$。

考虑具体操作，我们可以按照位置下标从小到大的顺序反转，

即从 $(a_i,a_{i+1})$ 的末尾将段取出，插到 $(a_{i+1},a_{i+2})$ 的开头。

这个过程可以用两个栈来完成：

从前一个栈顶取出一段，反转处理完后放入后一个栈中。

这里使用两个结构体 $t0$,$t1$，

$t0$ 存**反转前** $(a_i,a_{i+1})$ 中的段的左右端点以及这一段的最大跳跃次数，

$t1$ 存**反转后**插入 $(a_{i+1},a_{i+2})$ 中的段的左右端点以及这一段的最大跳跃次数，

反转处理为：

```cpp
t1.l=2*a[i+1]-t0.r;
t1.r=2*a[i+1]-t0.l;
t1.cnt=t0.cnt+1;
```

其中 $l$ 表示段的左端点，$r$ 表示段的右端点，$cnt$ 表示段的最大跳跃次数。

考虑处理询问，我们将询问按照可动的棋子位置排序，
由于按照位置下标从小到大的顺序反转每一段，
我们可以与此同时检查询问是否在该段内，
若在该段内，则该询问的答案即为该段的最大跳跃次数。

最后在按照询问读入的顺序排序，输出答案即可。

上代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int const N=3e6+5;
int n,q,x[N],top[2];
struct node
{
	int que,ans,i;
}solve[N];//存询问
struct node1
{
	int l,r,cnt;
}sta[2][N];//两个存段的栈
bool cmp1(node a,node b)
{
	return a.que<b.que;
}//按询问位置排序
bool cmp2(node a,node b)
{
	return a.i<b.i;
}//按询问输入顺序排序
signed main()
{
 	ios::sync_with_stdio(0);
 	cin.tie(0),cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++)
    	cin>>x[i];
    x[n+1]=1e18;
    for(int i=1;i<=q;i++)
    	cin>>solve[i].que,solve[i].i=i;
    sort(solve+1,solve+q+1,cmp1);
	sta[0][++top[0]]=node1{2*x[1]-x[2]+1,x[1]-1,0};
	node1 t0,t1;
	int now=1; 
	while(solve[now].que<=x[1]&&now<=q)
		now++;
	for(int i=1;i<=n;i++)
	{
		while(solve[now].que==x[i]&&now<=q)
			now++;
		while(top[i&1^1])
		{
			t0=sta[i&1^1][top[i&1^1]];
			top[i&1^1]--;
			t1.l=2*x[i]-t0.r;
			t1.r=2*x[i]-t0.l;
			t1.cnt=t0.cnt+1;//反转
			if(t1.l>=x[i+1])
			{
				top[i&1^1]=0;
				break;
			}//后一区间长度不够，扔掉多余的段
			if(t1.r>=x[i+1])
				t1.r=x[i+1]-1;
			while(solve[now].que<=t1.r&&now<=q)
				solve[now].ans=t1.cnt,now++;
			if(now>q)
				break;
			sta[i&1][++top[i&1]]=t1;
		}
		if(now>q)
			break;
		if(sta[i&1][top[i&1]].r!=x[i+1]-1)
		{
			t1=sta[i&1][top[i&1]];
			t1.l=t1.r+1;
			t1.r=x[i+1]-1;
			t1.cnt=0;
			while(solve[now].que<=t1.r&&now<=q)
				solve[now].ans=t1.cnt,now++;
			sta[i&1][++top[i&1]]=t1;
		}//前一区间长度不够，用 0 补齐
		if(now>q)
			break;
	}
    sort(solve+1,solve+q+1,cmp2);
	for(int i=1;i<=q;i++)
		cout<<solve[i].ans<<"\n";
	return 0;
}
```

这是本人第一篇题解，有不足之处请多多包涵，不喜勿喷，希望管理员通过，谢谢。
