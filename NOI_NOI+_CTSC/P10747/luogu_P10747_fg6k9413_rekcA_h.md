# P10747 [SEERC 2020] Neo-Robin Hood
[P10747 [SEERC 2020] Neo-Robin Hood](https://www.luogu.com.cn/problem/P10747)

## 思路

首先，看到这个题面，很容易想到[这道题](https://www.luogu.com.cn/problem/AT_abc437_c)，我们便也可以以 $m_i + p_i$ 为关键字进行排序。但是，为什么呢？如何证明这样写是对的呢？我们考虑什么情况下一个人**被偷**比另一个人被偷更优。有一个显然的式子：$m_i - p_j > m_j - p_i$。对它移移项，就会发现确实应该这样排。

接下来，就有一个很暴力的思路：枚举**被偷**的人数 $x$，然后尝试找到 $x$ 个人，使偷出来的钱最多，再找到 $x$ 个人，使需要交的钱最少。这两拨人需要满足什么条件呢？排完序后，**被偷**的人必须在**被交钱**的人的左边。为什么？如果**被偷**的人跑到了**被交钱**的人的右边，那么根据上面的不等式，一定就可以让他们两个互换身份，使得答案更优。那么，我们就可以枚举一个分界点，分界点左边的全部是**被偷**的人，右边全部是**被交钱**的人，然后用优先队列去统计总数就可以了。这样做的话每次都要枚举分界点，复杂度显然不对。考虑优化。

可以对 $x$ 进行二分。这是有单调性的吗？是的。这等价于如果 $x$ 满足，则比 $x$ 小的值一定满足。假设存在一个 $x$，使得 $x$ 满足题意，存在 $y < x$，使 $y$ 不满足题意，那就一定有 $y$ 比 $x$ 少出来的代价**小于** $y$ 比 $x$ 少出来的贡献。由于每次选的都是最大值，所以一定有 $x$ 中 $p$ 的最大值**小于** $x$ 中 $m$ 的最小值，这种情况下，显然 $y$ 是一定满足题意的，与假设矛盾。所以一定有单调性。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

int main(){
    int n;
    cin>>n;
    vector<ll> m(n + 1),p(n + 1);
    struct Node{
        ll a,b;
    };
    vector<Node> s(n + 1);
    s[0].a = 0,s[0].b = 0;
    for(int i = 1;i <= n;i++){
        cin>>s[i].a;
    }
    for(int i = 1;i <= n;i++){
        cin>>s[i].b;
    }
    sort(s.begin() + 1,s.end(),[](Node &x,Node &y){return x.a + x.b > y.a + y.b;});
    auto check = [&](int x) -> bool {
        priority_queue<ll,vector<ll>,greater<ll>> pq;
        vector<ll> maxn(n + 1);
        ll tmp = 0;
        for(int i = 1;i <= n;i++){
            tmp += s[i].a;
            pq.push(s[i].a);
            if(pq.size() > x){
                tmp -= pq.top();
                pq.pop();
            }
            maxn[i] = tmp;
        }
        priority_queue<ll> q;
        vector<ll> minn(n + 1);
        tmp = 0;
        for(int i = n;i >= 1;i--){
            tmp += s[i].b;
            q.push(s[i].b);
            if(q.size() > x){
                tmp -= q.top();
                q.pop();
            }
            minn[i] = tmp;
        }
        for(int i = x;i <= n - x;i++){
            if(maxn[i] - minn[i+1] >= 0){
                return true;
            }
        }
        return false;
    };
    int l = 0,r = n / 2;
    while(l < r){
        int mid = l + ((r - l + 1) >> 1);
        if(check(mid)) l = mid;
        else r = mid - 1;
    }
    cout<<l;
    return 0;
}
```
