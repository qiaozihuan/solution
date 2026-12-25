### 题意
题意很简单~~但是我把顺逆时针搞反了~~，不用多说，但需要注意 01 表示的行走方向。
### 思路
第一眼暴力模拟，把每个时刻一个个枚举过来，然后就出来，复杂度 $\Theta(nmT)$，$T$ 是时间。

第二眼~~妖怪我一眼看穿你不是暴力~~发现由于各位走的距离其实是一样的，很多时刻枚举是完全没有必要的，只有在有人出去的时刻才有必要，第一个走出去的人，明显就是距离最短的那个。至此，很明显已经可以想到使用堆了。维护每个人从起点到目标出口的距离（目标在满的时候是会变的，并不坚定）与当前走的距离，就可以快速搞出结果了。

第三眼发现交上去 TLE 了。有什么可以优化的？~~卡常~~观察代码，我们可以发现，有部分时间花在了找下一个没满的出口。手模一下，就会神奇的发现假如两个出口间有多个已满的，我们会重复判断这些东东有没满，时间 $\Theta(n)$。是可忍熟不可忍！解决的办法就是使用并查集的路径压缩（如果自己手推过并查集的路径压缩优化，这个还是挺好想的）。自己看代码吧（不要在意其中一些有点抽象的写法）。

100pts
```cpp
/*
for i : peo
{
    find nearest;
}
while(have space)
{
    find nearest;//use heap
    go dis;
    for peo
    {
        if arr exit
        {
            nearest = next;
        }
    }
}
*/
#include <bits/stdc++.h>
using namespace std;

#define debug 1
#define debugpart if(debug)
#define puterr(...) if(debug)printf(__VA_ARGS__)
#define putval(a , b) if(debug)cout << #a << " = " << a << b
struct pritype{int first;long long second;};
int pn , en , len;
int expos[200005] , lim[200005] , peopos[200005] , near[200005] , res[200005] , be[200005] , af[200005];
bitset <200005> s;//true => na
long long add;
int spcnt;
typedef pair <int , long long> pii;
int disof(int p , int e)
{
    if(s[p])
    {
        if(peopos[p] <= expos[e])return expos[e] - peopos[p];
        return len - peopos[p] + expos[e];
    }
    if(peopos[p] >= expos[e])return peopos[p] - expos[e];
    return len - expos[e] + peopos[p];
}
int nexte(int pos , bool a)
{
    queue <int> w;
    for(;lim[pos] == 0;pos = a ? af[pos] : be[pos])w.push(pos);
    for(;!w.empty();w.pop())*((a ? af : be) + w.front()) = pos;
    return pos;
}
bool operator < (pritype a , pritype b)
{
    if(a.second == b.second)return a.first > b.first;
    return a.second > b.second;
}
void work()
{
    for(int i = 0;i < pn;i++)res[i] = -1;
    priority_queue <pritype> w;
    for(int i = 0;i < pn;i++)
        w.push({i , disof(i , near[i])});
    spcnt = en , add = 0;
    while(spcnt && !w.empty())
    {
        add = w.top().second;
        for(;!w.empty() && w.top().second == add;w.pop())
        {
            int pos = w.top().first;
            if(lim[near[pos]] == 0)
            {
                near[pos] = nexte(near[pos] , s[pos]);
                w.push({pos , disof(pos , near[pos])});
            }
            else
            {
                lim[near[pos]]--;
                res[pos] = near[pos];
                if(!lim[near[pos]])spcnt--;
            }
        }
    }
}
int main()
{
    cin >> pn >> en >> len;
    for(int i = 1;i < en;i++)scanf("%d" , expos + i);
    for(int *p = lim;p != lim + en;)scanf("%d" , p++);
    int input = 0;
    for(int i = 0;i < pn;i++)
    {
        scanf("%d%d" , &input , peopos + i);
        s[i] = (input != 1);
    }
    for(int i = 0;i < pn;i++)
    {
        af[i] = (i == pn - 1 ? 0 : i + 1);
        be[i] = (i == 0 ? pn - 1 : i - 1);
    }
    int l , r , mid;
    for(int i = 0;i < pn;i++)
    {
        if(peopos[i] > expos[en - 1])
        {
            if(s[i])near[i] = 0;
            else near[i] = en - 1;
            continue;
        }
        l = 0 , r = en - 1;
        while(l < r)
        {
            if(s[i])
            {
                mid = (l + r) >> 1;
                if(expos[mid] >= peopos[i])r = mid;
                else l = mid + 1;
            }
            else
            {
                mid = (l + r + 1) >> 1;
                if(expos[mid] <= peopos[i])l = mid;
                else r = mid - 1;
            }
        }
        *(near + i) = l;
    }
    work();
    long long ans = (*res) + 1;
    for(int i = 1;i < pn;i++)
        ans ^= (1LL * (i + 1) * (res[i] + 1));
    cout << ans << '\n';
    return 0;
}
```
玥玥月月如今朝。
