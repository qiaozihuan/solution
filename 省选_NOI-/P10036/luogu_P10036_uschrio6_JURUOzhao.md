## P10036题解
这道题确实是一道非常有趣
~~恶心~~的题目，对于时间与空间复杂度的严格要求十分考验代码水平（~~欺负我这个蒟蒻~~），下面让我们一起来分析一下这道题目：
#### 1. 初步思路
通过对题目的审读，我们可以考虑 $dp$ 来解决这道题。\
通过这句话“ $$b_{k}=n$$ "设计状态 $$f_{i}$$ 为以自然数为 $i$ 结尾的方案数量$$。 mp_{i}$$ 表示 $i$ 这个数是否出现过。\
通过这句话“ $$\forall b_{i}\in\left[{2},{k}\right],b_{i}\in\ [b_{i-1}+1,b_{i-1}/2]$$ ”
得到状态的转移
$$f_{i+1}=(\sum_{j=\lceil\tfrac{i+1}{2} \rceil }^nf_j)+mp_{i+1}$$。\
（相信大家一定做过类似于跳楼梯这样的题，每次只能往上走一个或两个台阶，问总方案数，这道题的转移跟跳楼梯类似，都是需要去找该状态能从哪些状态直接转移到）。

#### 2. 时间优化
观察式子，这是一个非常明显的前缀和优化，设 $$g_{i}$$ 为 $$f_{i}$$ 的前缀和，因为 $$\left\lceil\dfrac{i+1}{2}\right\rceil=\left\lfloor\dfrac{i}{2}\right\rfloor+1$$ ，我们不难得到：
$$g_{i+1}=g_{i}+a_{i}+mp_{i+1}$$
  $$a_{i}=g_{i}-g_{i/2}$$
整理上面两个式子我们可以得到
$$g_{i+1}=g_{i}+g_{i}-g_{i/2}+mp_{i+1}$$
此时递推求解，最后答案为 $$g_{n}-g_{n-1} 。$$时间复杂度 $$O(n+m)$$ , 空间复杂度 $$O(n+m)$$ 。

#### 3. 空间优化
最恶心的点来了，这道题的空间限制为8MB,也就说直接开一个长度为$n$的数组根本不可行接下来让我们来看这幅图（手画版比较丑，还请见谅）
![](https://cdn.luogu.com.cn/upload/image_hosting/1dp6ny1t.png)\
我们可以画出来这个式子的递推（也可以说是搜索过程）我们发现可以将上图的上方结构优化改变成为下方结构。
![](https://cdn.luogu.com.cn/upload/image_hosting/cle048sq.png)
对优化后的结构进行观察，我们能够发现每次更新只需要 $$log_{2}n$$ 的空间（图中画方框的部分），第 $i$ 次修改只需要对 $i$ 的二进制数中从右往左数第一个1出现时此时数的大小再对2取 $log$ 再加1即可，即每次修改只需修改前 $$log_2(i\&(-i))+1$$ 个空间即可，同时维护pos指针与当前空间对应的自然数id即可。空间复杂度 $$O(m+log_2n)$$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int md=1e9+7;
int n,m;
int mp[1000500],pos[35];
struct nd{
	int sum,id;
}g[35];
int main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		cin>>mp[i];
	}
	int ans=0;	
	for(int i=1;i<=n;i++){
		int k=i&(-i),j=1,q=i;
		while(k){
			k>>=1;
			g[j].id=i/(1<<(j-1));
			g[j].sum<<=1;
			g[j].sum-=g[j+1].sum;
			if(mp[pos[j]+1]==g[j].id)g[j].sum++,pos[j]++;
			g[j].sum%=md;
			g[j].sum=(g[j].sum+md)%md;
			j++;
		}
		if(i==n-1)ans-=g[1].sum;
		if(i==n)ans+=g[1].sum;
	}
	cout<<(ans+md)%md;
   return 0;
}
```
至于为什么用指针维护，是因为经过测试如果用STL的 $map$ 来维护的话也会爆空间（~~本蒟蒻太菜了，不知道其他大佬有没有更优秀或者编码更简便的维护方式）~~。
（第一篇题解，希望通过）
