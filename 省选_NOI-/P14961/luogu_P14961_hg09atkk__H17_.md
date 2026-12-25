## 题目分析

没见过的新套路啊。套路是考虑差分之后发现这个操作本质上就是对 $i,i+1$ 位置在差分数组上交换。也就是变成了 $a_1$ 把 $d_{2\sim n}$ 按某种顺序异或一遍是否符合条件。

我们考虑当前前缀异或和为 $x$，此时需要加 $y$，什么情况下合法。当 $x\operatorname{and}\operatorname{highbit}(y)=0$ 时（也就是说 $y$ 的最高位这个位置在 $x$ 中是 $0$），那么就一定会不降，否则一定增加。

考虑按 $\operatorname{highbit}(x)$ 从大到小的顺序依次插入这些数。我们需要将 $\operatorname{highbit}(x)=i$ 的数 $x$ 插入，假设符合条件的 $x$ 一共 $cnt_x$ 个。我们类似归并的模拟这个过程，每次当当前 $i$ 位是 $0$，我们就插入一个数。也就是说一但位置变成 $0$ 就会立刻变成 $1$，然后需要再次异或。那第 $cnt_x$ 个数就需要在恰好第 $i$ 位在原序列上出现 $cnt_x-1+(\lfloor\frac{a_1}{2^i}\rfloor\operatorname{and}\operatorname 1)$ 次 $1$ 时插入，容易发现其实和插入顺序无关直接计数看第 $i$ 位是 $1$、$\operatorname{hightbit}(x)\ne i$ 的数的个数就行。

时间复杂度 $O(Tn\log V)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=5e5+1,B=60;
int T,n,a[N];
vector<int>d;
bool calc(int firstval,vector<int>a){
    static int cnth[B],cnt[B];
    memset(cnth,0,sizeof(cnth)),
    memset(cnt,0,sizeof(cnt));
        for(auto v:a)
            for(int i=B-1,fl=0;~i;i--)
                if((v>>i)&1){
                    if(!fl)
                        cnth[i]++,fl=1;
                    else
                        cnt[i]++;
                }
    for(int i=0;i<B;i++)
        if((cnth[i]-1)+((firstval>>i)&1)>cnt[i])
            return 0;
    return 1;
}
void Main(){
    d.clear();
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        if(i!=1)
            d.push_back(a[i]^a[i-1]);
    }
    cout<<(calc(a[1],d)?"YES\n":"NO\n");
    return;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(nullptr),cout.tie(nullptr);
    for(cin>>T;T;--T)
        Main();
    return 0;
}
```
