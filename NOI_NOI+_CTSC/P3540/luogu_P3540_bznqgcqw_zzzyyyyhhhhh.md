假设这 $N$ 个数是 $b_1, b_2, \dots, b_N$，已知的两两和有：
- $b_1 + b_2, b_1 + b_3, b_1 + b_4, \dots$
- $b_2 + b_3, b_2 + b_4, \dots$
   
 
核心思路是，首先利用前三个数的和来确定其中两个数的具体值。通过一个简单的公式，可以从两两和中推导出第一个数：  
$$b_1 = \frac{S_{12} + S_{13} - S_{23}}{2}$$
其中 $S_{12}$ 表示 $b_1 + b_2$，$S_{13}$ 表示 $b_1 + b_3$，$S_{23}$ 表示 $b_2 + b_3$。通过这个公式，我们可以得到 $b_1$，随后可以推出 $b_2, b_3$，再根据后续的和继续推导剩下的数。

我们从第三个数开始，检查它是否可以生成有效解。若符合所有条件，则将其作为一组解存储。

为避免重复解的出现，使用集合来存储数列解，这样可以自动去除重复的解，并保证解按字典序排序。由于题目要求字典序从大到小输出，我们可以利用 `greater` 来实现这一点。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=310;
int n;
set<array<int,N>,greater<array<int,N> > > ans;
int a[N*N],now;

void work(int x) 
{
    array<int,N> b;
    b[1] = (a[1] + a[2] - a[x]) / 2;
    multiset<int> tmp;
    
    // 将所有两两和存入multiset中方便查找和删除
    for(int i=1; i<=n*(n-1)/2; i++) 
    {
        tmp.insert(a[i]);
    }
    
    for(int i=2; i<=n; i++) {
        b[i] = (*tmp.begin()) - b[1];  // 推导出 b[i] 的值
        for(int j=1; j<i; j++) {
            // 验证b[i]和b[j]的和是否存在于给定的两两和集合中
            if(tmp.find(b[i]+b[j]) != tmp.end()) 
            {
                tmp.erase(tmp.find(b[i]+b[j]));  // 若存在则删除
            } 
            else 
            {
                return;  // 如果发现不合法的和，直接退出
            }
        }
    }
    
    ans.insert(b);  // 若合法则插入答案集合
}

signed main() 
{
    cin >> n;
    for(int i=1; i<=n*(n-1)/2; i++) 
    {
        cin >> a[i];
    }
    
    // 对所有两两和进行排序
    sort(a+1, a+1+n*(n-1)/2);
    
    // 尝试不同的 b[3]，逐步构造可能的解
    for(int i=3; i<=n; i++) 
    {
        if(a[1] + a[2] > a[i] && ((a[1] + a[2] - a[i]) % 2) == 0) 
        {
            work(i);  // 如果条件满足则构造解
        }
    }
    
    cout << ans.size() << '\n';  // 输出解的个数
    for(auto i: ans) 
    {
        for(int j=1; j<=n; j++) 
        {
            cout << i[j] << ' ';  // 输出每个解
        }
        cout << '\n';
    }
}
```
