考虑二分答案，显然最后一次重置之前可以将所有时间都用于研究，仅在最后一轮中完成任务。我们需要确定能否使完成任务的总时间不超过 $c$。

在给定最后一次重置之后的 $t$ 的情况下，容易发现完成每个任务的时间是：
$$
g=\begin{cases}0&,t=0\\1&,0<t\le d\\t-d+1&,t>d\end{cases}
$$
所以，每完成一次研究可以让完成任务时间减少的量等于：
$$
f=\begin{cases}0&,t=0\\1&,0<t\le d\\t-d&,d<t\le 2d\\d&,t>2d\end{cases}
$$
注意到 $f$ 单调不减，所以可以贪心地在每次研究中选取 $f$ 最大的一项。

当检查答案能否为 $x$ 时，我们共可以进行不超过 $cx$ 次操作，并且每项的操作次数不能超过 $c$。所以可以记录剩余操作次数，并用优先队列维护每个元素的 $f$ 值。

同时，由于 $t>2d$ 时 $f$ 值不变而操作次数可能很多，所以为了保证时间复杂度，在队首满足 $t>2d$ 时可以直接一次性进行 $\lceil\frac{t}{d}\rceil-2$ 次操作。

每个元素最多出入队三次，每次操作复杂度 $O(\log n)$，故一次检查的时间复杂度为 $O(n\log n)$，总时间复杂度 $O(n\log n\log nt)$。完全不卡常。
::::success[AC 代码]
```
#include <iostream>
#include <queue>
using namespace std;
#define P pair<int,int>
int T[200001],t[200001],d[200001],n,c;long long l[200001];
priority_queue<P> q;
int f(int x,int y) {if(!x) return 0;if(x<=y) return 1;if(x<=y+y) return x-y;return y;}
int g(int x,int y) {if(!x) return 0;if(x<=y) return 1;return x-y+1;}
bool ok(long long x) {
    int i,y;__int128 z=(__int128)c*x;
    for(i=1;i<=n;i++) if((t[i]=T[i])&&(l[i]=x)) q.push(P(f(t[i],d[i]),i));
    while(z&&!q.empty()) {
        i=q.top().second;q.pop();
        if(t[i]>d[i]+d[i]) {
            y=(t[i]-1)/d[i]-1;if(y>z) y=z;if(y>l[i]) y=l[i];
            z-=y;t[i]-=y*d[i];if(l[i]-=y) q.push(P(t[i]-d[i],i));
        }
        else if(t[i]>d[i]) {t[i]-=d[i];z--;if(--l[i]) q.push(P(1,i));}
        else {t[i]=0;z--;}
    }
    while(!q.empty()) q.pop();
    y=c;for(i=1;i<=n;i++) if((y-=g(t[i],d[i]))<0) return 0;
    return 1;
}
int main() {
    long long l=0,r=200000000000000,mid;int i;
    cin>>n>>c;
    for(i=1;i<=n;i++) cin>>T[i]>>d[i];
    while(l<r) {mid=l+r>>1;if(ok(mid)) r=mid; else l=mid+1;}
    cout<<l;
    return 0;
}
```
::::
[AC 记录](https://www.luogu.com.cn/record/282080696)。
