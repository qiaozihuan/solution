### [P3553 [POI2013] INS-Inspector](https://www.luogu.com.cn/problem/P3553)

这又是什么神仙题。。。

这东西必然有单调性，考虑二分。接着思考如何验证。这题的重点在于验证的实现过程。

总体思路：用最优方法放人，看人数与 $n$ 的关系。员工工作时间是连续的，因此我们要算出每个人必须要工作的区间，接着算出每个时间点至少有多少人，与记录的最小值对照，还需判断同一时刻有无不同记录。

首先预处理的时候，对于每一个时间节点 $i$，算出这个时间有多少员工被记录，以及有多少人的必须工作时间以此为开始或是结束。分别对应 $p\_t_i,st_i,nd_i$。

定义一些东西：

- $now\_least$ 表示现在最少需要的人数。
- $Tl$ 加班的人。
- $Tr$ 提前上班的人。
- $used$ 已经使用的人数。这个不能超过 $n$。

具体实现：

目标：拼凑出 $p\_t_i$。

- 当前点至少有 $st_i$ 个人开始工作，逻辑上，我们要拿出一些东西填补空缺。优先使用 $Tr$，$Tr$ 都不够的时候再考虑 $used$。
- 如果发现，我们构造的方案的人数 $< p\_t_i$，则需要从让一些人提前上班。 
- 否则，先弹 $Tl$，否则 $Tr$。
- 在当前时间，以当前时间点为下班时间的人可以先下班，加入  $Tr$，准备继续被压榨。
- 最后，看一眼 $used$ 与 $n$ 的关系。

循环完整个记录列表。

结束。

最后，每次二分的 check 之前必然要清空数组。因为这个虚空调半天。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int T , n , m;
struct Recording
{
	int id , time , cnt;
}g[100010];
struct Staff
{
	int st , nd;
}p[100010];
struct Time
{
	int p_t , st , nd; // p_t ---> person for time 
	bool vis;
}t[100010];
void init()
{
//	for(int i = 1 ; i <= n ; i ++) p[i] = {0 , 0};
    for(int i = 1 ; i <= m ; i ++) t[i] = {0 , 0 , 0, 0};
    for(int i = 1 ; i <= n ; i ++) p[i] = {INT_MAX , INT_MIN};
    // 每做一次都要初始化清空数组。 
}
bool check(int mid)
{
	init();
    for(int i = 1 ; i <= mid ; i ++)
    {
        if(t[g[i].time].p_t != 0 && t[g[i].time].p_t != g[i].cnt) return false; // 发生冲突。 
        t[g[i].time].p_t = g[i].cnt , t[g[i].time].vis = true , p[g[i].id] = {min(p[g[i].id].st , g[i].time) , max(p[g[i].id].nd , g[i].time)};
    	// 正规的统计、记录vis以及更新最左与最右。 
	}
    for(int i = 1 ; i <= n ; i ++) if(p[i].st != INT_MAX) t[p[i].st].st ++ , t[p[i].nd].nd ++; //     时间变化了。
    int now_least = 0 , used = 0 , Tl = 0 , Tr = 0; // Tl ---> To left , Tr ---> To right
    for(int i = 1 ; i <= m ; i ++)
    {
        if(!t[i].vis) continue;
        now_least += t[i].st;
        // 产生冲突 again 
        if(now_least > t[i].p_t) return false;
//        if(t[i].st > Tr) Tr = 0 , used += t[i].st - Tr , t[i].st = 0;
//        else Tr -= t[i].st , t[i].st = 0;
		while(t[i].st --)
        {
            if(Tr) Tr --;
            else used ++;
        }
        if(now_least + Tl + Tr < t[i].p_t)
        {
            int dis = t[i].p_t - (now_least + Tl + Tr);
            Tr += dis , used += dis;
            // 提前上班。 
        }
//        if(now_least + Tl + Tr > t[i].p_t)
		else
        {
            int dis = now_least + Tl + Tr - t[i].p_t;
//            if(dis <= Tl) Tl -= dis;
//            else Tl = 0 , Tr -= (dis - Tl);
            while(dis --)
            {
                if(Tl) Tl --;
                else Tr --;
            } 
			// 先弹 Tl , 因为 Tr 实际上价值比 Tl 大。 
			// 十分抱歉，笔者不知为何 if else 判断写的是错的。只好使用更加好理解的 while。时间劣了一点，但是无伤大雅。 
        }
        now_least -= t[i].nd , Tl += t[i].nd; // 不是强制工作，而是备用。 
        if(used > n) return false; // 检查用过的人和 n 的关系。 
    }
    return true;
}
signed main()
{
    scanf("%lld" , &T);
    while(T --)
    {
        scanf("%lld%lld" , &n , &m);
        for(int i = 1 ; i <= m ; i ++) scanf("%lld%lld%lld" , &g[i].time , &g[i].id , &g[i].cnt) , g[i].cnt ++; // +1 是因为输入的是除了他    的人数量。
        int l = 1 , r = m;
        // 正规的二分。 
        while(l < r)
        {
            int mid = (l + r + 1) >> 1;
            if(check(mid)) l = mid;
            else r = mid - 1;
//            printf("l:%lld r:%lld\n" , l , r);
        }
        printf("%lld\n" , l);
    }
    return 0;
}
```
