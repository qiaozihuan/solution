神仙解法，看完你也能秒杀。  

题目要求统计合法矩形数量：选一个 $n\times n$ 中轴对齐矩形的 $4$ 个顶点。
- 合法：两根横杆不交叉。
- 非法：两根横杆交叉。  
设：  
$tot=$ 所有矩形总数 $=\dbinom{n}{2}^2$（选两行两列）
$S=$ 所有矩形的关键顶点总数
关键顶点：顶点值 $<$ 同行右邻居 且 $<$ 同列下邻居 。 
- 合法矩形 $=1$ 个关键顶点。
- 非法矩形 $=2$ 个关键顶点。  
推导答案公式：
答案 $=tot\times2-S$。所以我们只要统计关键顶点，就结束了。时间复杂度 $O(n^2)$。  
::::success[AC Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
constexpr int maxn=1505;
int n,x[maxn*maxn],y[maxn*maxn],cr[maxn],cc[maxn];
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>n;
    // 输入矩阵，记录每个数值的坐标
    for(int i=1; i<=n; ++i)
    {
        for(int j=1; j<=n; ++j)
        {
            int v;
            cin>>v;
            x[v]=i;// 数值 v 在第 i 行
            y[v]=j;// 数值 v 在第 j 列
        }
    }
    int tot=1ll*n*(n-1)/2*n*(n-1)/2;// 计算总矩形数：C(n,2) * C(n,2) = 选两行 * 选两列
    int ans=-tot;
    for(int i=n*n; i; --i)
    {
        ans+=1ll*cr[x[i]]*cc[y[i]];// 当前点能形成的关键顶点数 = 同行大数 * 同列大数
        // 把当前点标记为「大数」，加入行/列统计
        cr[x[i]]++;
        cc[y[i]]++;
    }
    cout<<tot-ans;// 最终答案 = 总矩形数 - ans = 2*tot - S
    return 0;
}
```
::::
**AI 使用说明**：本规范在写作完成后使用 DeepSeek 进行了格式化。
