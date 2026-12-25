这道题对比括号匹配，应该用一个大根堆维护左括号。容易想到基础贪心：当遍历括号序列遇到右括号时，检查其余堆顶的左括号的价值和是否为正；若为正，将其加入答案。

该贪心的漏洞也显然，例如

括号序列：`())`；

价值序列：`1 1 100`

若使用该贪心，则答案为 $2$，但答案显然为 $101$，所以贪心错误。这个时候我们就需要把第一个右括号反悔掉。类似 CF865D，在选完一个右括号后，应插入一个价值为相反数的左括号以建立反悔机制，这样的话之后的右括号若匹配到该左括号，等价于该右括号被反悔。

:::info[为什么反悔长这样]
假设我们选择了一个左括号价值为 $c_i$ 和一个右括号价值为 $c_j$，则此时它们对答案的贡献为 $c_i+c_j$，但如果我们现在要用一个价值为 $c_k$ 的右括号将价值为 $c_j$ 的右括号返回掉，则贡献应减去一个 $c_j$ 再加上一个 $c_k$。

所以综上，反悔的贡献为

$$
c_i+c_j-c_j+c_k\\
=(c_i+c_j)+(-c_j+c_k)
$$

第二处括号可以看作是另一组匹配，所以反悔机制就是插入一个价值为相反数的左括号。
:::

为什么不反悔左括号？因为就算括号匹配是错误的，但是对答案没有影响，所以不必要反悔左括号。

时间复杂度 $O(n \log n)$。

:::success[AC Code]
```cpp line-numbers
#include <iostream>
#include <queue>
#define int long long
#define endl '\n'
using namespace std;

int n;
char ch[300005];
int c[300005];
priority_queue<int> pq;
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n;
    cin>>(ch+1);
    for(int i = 1;i<=n;i++) cin>>c[i];
    int ans = 0;
    for(int i = 1;i<=n;i++){
        if(ch[i]=='('){//遇到左括号将其压入大根堆里
            pq.push(c[i]);
        }else{
            if(!pq.empty()){
                if(pq.top()+c[i]>0){//若和为正，则选择这一对，并建立返回机制
                    ans+=pq.top()+c[i];
                    pq.pop();
                    pq.push(-c[i]);
                }
            }
        }
    }
    cout<<ans;
    return 0;
}
```
:::
