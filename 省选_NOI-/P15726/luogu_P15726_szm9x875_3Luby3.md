蒟蒻的第一篇紫题题解，感谢支持！

### 题意

给定字符串 $s$，每个位置括号有收益，选取合法的子序列，使得收益和最大。

### 思路

这道题我们想到的肯定是**贪心**。不妨先来想想最基础的贪心思路，我们可以判断当前的右括号是否和目前收益最大的且未选的左括号（大根堆对顶的的左括号）的价值和是否为正，如果为正就选取。

然而，这样贪心的问题很明显，我们举一个反例：

现在有三个括号，且有对应的价值如下：

```
(      )      )
-10    50    100
```

如果我们按刚才所说的方法，选取的是第一个左括号和第一个右括号，价值和为 $40$，然而后面的 $100+(-10)$ 显然大于 $40$，明显更优。

这里就需要**反悔**，我们在选取一个右括号后，虚拟出一个价值为相反数的左括号入堆，如果后续选择了这个虚拟的左括号，实际上就是完成了一次反悔，因为这里虚拟的左括号和原有的那个有括号的价值抵消了，选取的是更优的一对。

接着看刚刚的例子，选择前两个括号后，加入虚拟的左括号：

```
(      )     (       )
-10    50    -50    100
```

此时 $50+(-10)$ 为正数，$100+(-50)$ 也为正数，那这四个都选择，就相当于把最开始选的右括号反悔掉了，选择了更优的方案。

此做法时间复杂度为 $O(n \log n)$。

### 代码

:::success[AC CODE]
```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxx=3e5+10;
int n;
struct node{
    int val;
    bool operator < (const node &tmp) const{
        return val < tmp.val;
    }
};
priority_queue<node> pq; //大根堆 
char s[maxx];
int c[maxx];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>s; //输入 
    for(int i=0;i<n;i++){
        cin>>c[i];
    }
    int ans=0;
    for(int i=0;i<n;i++){
        if(s[i]=='('){ //如果是左括号，放入大根堆 
            pq.push({c[i]});
        }else{
            if(pq.empty()) continue;
            node top=pq.top();
            pq.pop();
            int sum=top.val+c[i]; //选择一个右括号和堆顶的左括号 
            if(sum>0){
                ans+=sum;
                pq.push({-c[i]}); //虚拟左括号 
            }else{
                // 收益为负，左括号不能丢，重新放回堆
                pq.push(top);
            }
        }
    }
    cout<<ans;
    return 0;
}
```
:::
