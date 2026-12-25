zr20 d3t3.

赛时把正确的观察毙了，最后一个小时才会于是急哭了 /ll

---

首先有一个 $O(qn^2)$ 的 dp，但是完全没有未来。至少你要会 $O(nq\log n)$。

你发现 $\texttt($ 左移不会影响合法性，前半段都是 $\texttt($ 是一个一定合法的方案，考虑调整但是调整不出来什么东西。

但是谁让你从这个开始调整了？？考虑把每个左括号放的尽可能右边是什么状态。显然一定是：

$$\texttt{\red()\red()\red()\dots\red()}$$

你发现相对顺序不改变的话，对应顺位的左括号不可能再向右了，然后可以任意的向左移动。

于是你直接从左到右的去扫，把所有可能的左侧的权值放到堆里，遇到极限情况下的左括号（也就是奇数位）就把堆里的最大值贴到这个括号上，这个贪心根据上文的理论一定存在合法的构造。于是我们就可以做到 $O(nq\log n)$，并且你发现 $t=3$ 是搞笑来的。

然后就是逐个操作去思考，先讨论 $t=1$ 怎么做。

你不只要维护一个右括号的堆，还要维护一个左括号的堆，最左边的点肯定是要放左括号的，第二个点就给了原始串中的左括号调整的空间。

因为左括号左移一定是合法的，所以挑一个原串里的最小左括号来尝试替换就可以了。于是这个部分我们也搞定了。

再讨论 $t=2$。

加入的两个都是确认了符号的，所以要刻画的就是对内部点的影响。

其实就只是，原先内部的判定点在奇数位上，现在判定改到偶数点了。那这个，每次我们实在不行就都分别维护一下判定点在奇数和偶数的情况，于是这里的话只需要切换一下就可以了。这个是可以做的吧。

那讨论一下三类操作怎么维护另一套维护。$t=1$ 依然是容易的，直接仿照原来的做就对了，$t=3$ 也是类似原来的，先把较大的给选了，然后较小的去后面找一个平替看看能不能调整。

$t=2$ 的话，首先先交换两套维护的使用状态，两套维护的本质区别其实就是一个最低点允许在 $-1$ 另一个是 $0$，新使用的那套是最低点 $-1$ 的，于是直接应用第一个左括号最后一个右括号的填充办法把最低点抬上来就可以了。

你发现这样拼接以后强制要求的左括号位置的奇偶性也交换了，于是得到的所有状态和原来也是本质相同的，这样就可以继续用同样的办法处理。

另一套没应用的维护，首先先让最后一个当左括号然后在堆里选一个最大的，然后第一个当右括号，然后进行调整就可以了。

于是只需要写两组堆就做完了，复杂度 $O(q\log q)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
void solve(){
    int t;
    cin>>t;
    priority_queue<int>q[2][2];
    int ans[2]={},tp=0;
    int flg=0;
    while(t--){
        int t,x,y;
        cin>>t>>x>>y;
        if(t==1)swap(x,y);
        if(!flg)t=3,flg=1;
        if(t==3){
            q[tp][1].push(x);
            ans[tp]+=q[tp][1].top();
            q[tp][0].push(-q[tp][1].top());
            q[tp][1].pop();
            q[tp][1].push(y);
            q[tp^1][1].push(x);
            q[tp^1][1].push(y);
            ans[tp^1]+=q[tp^1][1].top();
            q[tp^1][0].push(-q[tp^1][1].top());
            q[tp^1][1].pop();
        }else if(t==1){
            if(-q[tp][0].top()<y){
                ans[tp]+=y+q[tp][0].top();
                q[tp][1].push(-q[tp][0].top());
                q[tp][0].pop();
                q[tp][0].push(-y);
            }else q[tp][1].push(y);
            ans[tp]+=x;
            q[tp][0].push(-x);
            tp^=1;
            if(-q[tp][0].top()<min(x,y)){
                ans[tp]+=min(x,y)+q[tp][0].top();
                q[tp][1].push(-q[tp][0].top());
                q[tp][0].pop();
                q[tp][0].push(-min(x,y));
            }else q[tp][1].push(min(x,y));
            ans[tp]+=max(x,y);
            q[tp][0].push(-max(x,y));
            tp^=1;
        }else{
            tp^=1;
            q[tp][0].push(-x);
            ans[tp]+=x;
            q[tp][1].push(y);
            tp^=1;
            q[tp][1].push(y);
            q[tp][0].push(-q[tp][1].top());
            ans[tp]+=q[tp][1].top();
            q[tp][1].pop();
            if(-q[tp][0].top()<x){
                ans[tp]+=x+q[tp][0].top();
                q[tp][1].push(-q[tp][0].top());
                q[tp][0].pop();
                q[tp][0].push(-x);
            }else q[tp][1].push(x);
            tp^=1;
        }
        cout<<ans[tp]<<'\n';
    }
}
signed main(){
    int t;
    cin>>t;
    while(t--)solve();
    return 0;
}
// "You need to grow up" - I hear it all the time
// "Okay, dream on" - Don't care, I'll be fine
// At worst? Screw it, then I'll die
// They just want you to stop, so go on
```

---

笑点解析：

进场口胡到 t3 的时候被卡住了，卡了一万年弃了一百万个做法，急哭了然后决定先去看 t4，发现 t4 是串串然后也不会维护只会 $O(n^2)$ 暴力于是更急了所以又折回来，然后对着草稿瞪了一会发现毙掉的第一个观察是对的。噔噔咚。

会做的时候就剩一个小时，一个题都没写完 /hec

然后赛后发现我的 t2 做法假了。然后赛后发现 t4 好像就是优秀的拆分。真的就是啊一模一样。  
我不会优秀的拆分了？？？串串水平大退步。加训！
