一个 trifck：和大小、排序有关问题可以用 01 序列刻画。

具体地，令 $x \gets [x > c]$，我们将原排列转成了一个 01 序列 $a_c$。原排列有序当且仅当所有 01 序列均有序。

考虑单个 01 序列如何求解，假设当前序列为 $a_c$，即有 $c$ 个 $0$ 和 $n-c$ 个 $1$。在第 $i$ 次（也即 $n-i$ 级排序）排序过后，不存在 $q_0-q_1 \ge n-i >0$，其中 $q_{0/1}$ 为 $0/1$ 在序列中的位置。这就是说，我们最小排序次数 $i'$ 需要使得不存在任意逆序对：

$$i' \ge n+q_{1 \max} - q_{0 \min}$$

我们取位置 $\le c$ 的最后一个 $1$ 和位置 $>c$ 的第一个 $0$ 即可。

由于我们要找若干形如 $\max(x \le c \mid p_x > c)$ 的东西来解决 $q_{1 \max}$，这个东西显然可以用小顶单调栈来求。

对于 $q_{0 \min}$ 同理求 $\min(x > c \mid p_x \le c)$ 即可。

时间复杂度 $\mathcal O(n)$。[类似题目](https://uoj.ac/problem/1004)。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=4000005;
int n,p[N],q0[N],q1[N];

void solve(){
    cin>>n;
    for(int i=1;i<=n;i++)cin>>p[i];
    stack<int>stk;
    for(int i=1;i<=n;i++){
        while(!stk.empty()&&p[stk.top()]<=i)stk.pop();
        if(p[i]>i)stk.push(i);
        q1[i]=stk.empty()?0:stk.top();
    }
    while(!stk.empty())stk.pop();
    for(int i=n;i;i--){
        while(!stk.empty()&&p[stk.top()]>i)stk.pop();
        if(i<n&&p[i+1]<=i)stk.push(i+1);
        q0[i]=stk.empty()?n+1:stk.top();
    }
    int ans=0;
    for(int i=1;i<=n;i++)
        if(q1[i]&&q0[i]<=n)ans=max(ans,n+q1[i]-q0[i]);
    cout<<ans<<'\n';
}

signed main(){
    cin.tie(0)->sync_with_stdio(false);
    int T;cin>>T;
    while(T--)solve();
}
```
