$n\le10^4$，启示我们使用 $O(n^2)$ 的算法通过。

对于每个操作：
- `R`，暴力枚举前面每个电影，暴力判断是否有相同的主演，更新答案，由于每个电影最多 $5$ 个主演，这部分时间复杂度是 $O(n)$ 的，常数是 $25$ 不过不用在意；
- `C`，$O(1)$ 更新即可；
- `Q`，朴素的想法是拿 `sort` 排个序然后输出第 $x$ 个，带个 $\log$，没测能不能过。这里需要知道一个函数：`nth_element`，可以在平均 $O(n)$ 的时间内将第 $x$ 个元素放到第 $x$ 个位置。用法与 `sort` 差不多，只不过在序列首尾迭代器中间多了一个你要放的位置的迭代器。

代码很好写。

:::success[代码]{open}
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e5 + 5;
int n, tim[N];
double score[N];
vector<int> actor[N], movies;
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
//  freopen(".in", "r", stdin);
//  freopen(".out", "w", stdout);
    cin >> n;
    int cnt = 0;
    while(n--)
    {
        char op;
        cin >> op;
        if(op == 'R')
        {
            int id, x;
            cin >> id >> x;
            for(int i = 1; i <= x; i++)
            {
                int y;
                cin >> y;
                actor[id].push_back(y);
            }
            double s = 0;
            int last = -1;
            for(int i = movies.size() - 1; i >= 0; i--)
            {
                int mid = movies[i];
                bool flag = 0;
                for(int a : actor[id])
                {
                    for(int b : actor[mid])
                    {
                        if(a == b)
                        {
                            flag = 1;
                            break;
                        }
                    }
                    if(flag) break;
                }
                if(flag)
                {
                    last = tim[mid], s = score[mid];
                    break;
                }
            }
            movies.push_back(id);
            score[id] = s, tim[id] = ++cnt;
        }
        else if(op == 'C')
        {
            int id;
            double x;
            cin >> id >> x;
            score[id] = (score[id] + x) / 2.0;
        }
        else if(op == 'Q')
        {
            int x;
            cin >> x;
            vector<int> tmp = movies;
            nth_element(tmp.begin(), tmp.begin() + x - 1, tmp.end(), [](int a, int b)
            {
                if(fabs(score[a] - score[b]) > 1e-9) return score[a] > score[b];
                return tim[a] < tim[b];
            });
            cout << tmp[x - 1] << "\n";
        }
    }
    return 0;
}
```
:::
