很疑惑是否有人和我想到了一样的解法？还是我的解法本质上和其他人是一样的？     

反过来考虑选中了哪些数字可以仍旧是一个区间。   
最初的最初，我们在别的题目中见过这样一个结论：设有一个非空有限整数集合 $A$，那么这个集合中的数字连续（即若从小到大排列，相邻两个元素的差为 $1$）的充要条件是 $\max(A)-\min(A)+1=|A|$。证明显然吧。    
如果集合 $A$ 表示的是几种数字（记为 $s_1,s_2,\dots s_k$）在原序列中的位置们，那么如果这个集合连续，选取这些数字不删除（删除其它数字）就是一个合法方案。    
现在我们想要快速知道一个选数集合的 $\min,\max$ 和大小。很幸运，两个集合是可以快速合并的。   
于是我们就把题目转化为了：有 $n$ 条线段分布在 $[1,n]$ 上（显然端点不会有重合），线段有一个权值（该线段代表的数字的总数量）。如何选择这些线段，使得 $\max(r)-min(l)+1=\sum val$。    
### $O(n^2)$
枚举一条线段（记为 $i$）。为了固定右端点，我们提前将线段们按右端点第一关键字排序。   
然后往左跑，尝试用左边的线段们填满 $[l_i,r_i]$ 的区间。    
有两种情况：

- $r_j<l_i-1$：恭喜你进入了一个新的区间，这前面的东西你已经算过了，直接跳吧，没希望的。
- $r_j \ge l_i-1$：恭喜你，你当前的区间可以和 $[l_j,r_j]$ 合并，更新一下 $\min,\max$ 和 $\sum val$，再检查一下当前区间是否符合要求，如果是那么恭喜你找到了一组解。

为什么 $j$ 从 $i-1$ 往前走是对的呢？我能不能选 $j-1$ 而不选 $j$？由于右端点单调不降，$j$ 比起 $j-1$ 更有希望填满当前区间。     
于是你拥有了 $60$ 分。   

### $O(n \log n)$
为什么一定要每条线段都枚举一次呢？！   
事实上，$[1,n]$ 一定可以被拆为若干个不相交的区间。而一个大区间内，可能又可以被拆为若干个不相交的区间……    
like this。   
![](https://cdn.luogu.com.cn/upload/image_hosting/jvyijlcs.png)
那么我们可以记录之前出现过的已经扫过的“独立”的区间们的信息，这样往前合并的时候就可以快一些而不必再一一扫过去。     
使用 $f_i$ 表示以 $i$ 结尾（且强制选择 $i$）的时候的答案。终于被合成为一个“独立区间”的时候，就可以加上 $f_{l-1}$ 的答案了。   
最后遇到的“独立”区间应该最有可能被合并，因此使用栈来保存信息。第 $i$ 条线段合并好后，它就保持这样了，直到有别人来加入它或包括它。    
这样每条线段最多“入栈”一次，“出栈”一次，时间复杂度也保证了。    
注意前面的“独立区间”也要保存，否则如果来了一个超大区间吃掉了很多小块儿，这部分的信息就丢失了。（模拟赛时经验教训。比如图中的红色大方块，它在吃的时候就会丢失一些东西。）    

代码如下。（欢迎 hack。）
```cpp
#include<cstdio>
#include<algorithm>
using namespace std;
int t,n,s[300005];
struct ss{int l,r,sum;}num[300005];
long long ans,f[300005];
bool cc(ss a,ss b)
{
    if(!a.sum) return 0;
    if(!b.sum) return 1;
    return a.r<b.r;
}
int dql[300005],dqr[300005],dqsum[300005],tot;
int main()
{
//	freopen("B.in","r",stdin);
//	freopen("B.out","w",stdout);
    scanf("%d",&t);while(t--)
    {
        scanf("%d",&n),ans=0;
        for(int i=1;i<=n;i++)
        num[i]=(ss){n+1,0,0},f[i]=0;
        for(int i=1;i<=tot;i++)
        dql[i]=dqr[i]=dqsum[i]=0;tot=0;
        for(int i=1;i<=n;i++)
        {
            scanf("%d",&s[i]);
            if(num[s[i]].l==n+1) num[s[i]].l=i;
            num[s[i]].r=i;num[s[i]].sum++;
        }sort(num+1,num+n+1,cc);
		for(int i=1;i<=n&&num[i].l!=n+1;i++)
		{
			if(dqr[tot]<num[i].l)
			{
		        tot++,dql[tot]=num[i].l,
				dqr[tot]=num[i].r,
				dqsum[tot]=num[i].sum;
			}
			else
			{
				int sum=num[i].sum,l=num[i].l;
				while(tot>=1&&dqr[tot]>num[i].l)
				l=min(dql[tot],l),sum+=dqsum[tot],tot--;
				tot++,dqr[tot]=num[i].r,
				dql[tot]=l,dqsum[tot]=sum;
			}
	        if(dqr[tot]-dql[tot]+1==dqsum[tot])
			f[dqr[tot]]+=f[dql[tot]-1]+1;
		}
        for(int i=1;i<=n;i++) ans+=f[i];
        printf("%lld\n",ans);
    }
}
```
