题目要求我们构造满足满足条件的字符串并给出字典序最小的一个。

我们得到了四条约束：
1. 长度限制；
2. 基本屁用没有的小写字母限制；
3. 每个奇回文串的长度；
4. 每个偶回文串的长度。

这种东西一眼就知道是 Manacher 里面的跟回文半径一样的东西，不过这里是回文串长度。

我们可以先把回文串长度转化成回文半径，这个相当好处理，这里直接给出结论：
> 若原始字符串中的回文串长度为 $l$，那么在加入特殊字符后的回文半径长度为 $l+1$。

简单归纳一下即可，不再证明。

注意这里的“回文半径”是包含自身的，也就是说 `a` 的回文半径是 $1$ 而非 $0$，下同。

我们先把奇回文串长度和偶回文串长度交替插入目标数组，这个数组就是 Manacher 算法中的回文半径数组。在接下来的讲解和代码中，我们称其为 $d$ 数组。

考虑原来的 Manacher 算法，我们知道它是根据对称性直接把对称点的回文串长度复制过来并暴力扩展一段的。（这可能听起来很抽象，但是你如果学过 Manacher 算法的话会好懂很多）

在这里也类似，我们在每个下标时，我们都有当前已经确定回文的区间，然后我们这个下标本身也有一个自己的回文区间。我们对这个区间里面的每个下标进行分类讨论：
 - 如果这个下标处于当前已经确定回文的区间内，那么就不用管它，因为它曾经第一次被扩展到的时候已经被确定过一次了；
 - 否则我们就从当前的区间边界一直扩展到我们这个下标对应的回文串的区间边界，并更新一下“当前区间”。

注意题目中提到这里的回文串长度是“最长”的回文串，所以其两端一定是不同的，这个也需要维护。

现在我们需要维护两种信息：
 - 某两个下标的内容需要相同；
 - 某两个下标的内容需要不同。

其中一个具有传递性，一个不具有传递性。我们分别用并查集和普通的邻接表维护即可。

然后，我们从前往后扫描，对于每个不被要求和需要相同的节点，我们贪心地选取最小的字符即可使得字典序最小。

所以按照前面得出的并查集和邻接表构造即可。

:::info[AC 代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 100005;
#define debug(x) cout<<"[line "<<__LINE__<<"]"<<#x<<"="<<x<<"\n";

struct DSU
{
    vector<int> fa;
    DSU(int n)
    {
        fa.resize(n + 10);
        for(int i = 1;i <= n + 5;i++) fa[i] = i;
    }
    int get(int x)
    {
        return fa[x] == x ? x : fa[x] = get(fa[x]);
    }
    void merge(int x,int y)
    {
        fa[get(x)] = get(y);
    }
    bool check(int x,int y)
    {
        return get(x) == get(y);
    }
};
int n;
int dodd[maxn];
int deven[maxn];
int d[2 * maxn + 10];
DSU dsu(2 * maxn);
vector<int> diff[2 * maxn];
string s;
char need[2 * maxn];

int main()
{
    cin>>n;
    for(int i = 1;i <= n;i++) cin>>dodd[i];
    for(int i = 1;i < n;i++) cin>>deven[i];
    d[1] = 1;
    for(int i = 1;i < n;i++)// 这里将回文串长度交替插入 d 数组
    {
        d[i * 2] = deven[i] + 1;
        d[i * 2 + 1] = dodd[i + 1] + 1;
    }
    int mid = 1,r = 1;
    n *= 2;// 因为插入了特殊字符，长度翻倍
    d[1] = 1;
    for(int i = 2;i <= n;i++)
    {
        if(r < i + d[i] - 1)
        {
            for(int j = r + 1;j <= i + d[i] - 1;j++)// 从已知区间的边界处理到当前下标的
            {
                dsu.merge(j,i - (j - i));// 要求它们相等
            }
            mid = i;
            r = mid + d[i] - 1;// 扩展边界
        }
        if(1 <= i - d[i] && i + d[i] <= 2 * n) diff[i - d[i]].emplace_back(i + d[i]);// 要求边界处不同
        if(1 <= i - d[i] && i + d[i] <= 2 * n) diff[i + d[i]].emplace_back(i - d[i]);
    }
    bool banned[26];
    s += "$";
    for(int i = 1;i <= n;i++)
    {
        fill(banned,banned+26,false);
        if(i % 2 == 0)// 插入特殊字符
        {
            s += "#";
            continue;
        }
        if(need[dsu.get(i)])// 如果这个位置被要求与某处相同，直接使用
        {
            s += need[dsu.get(i)];
            continue;
        }
        for(int j : diff[i])// 枚举不允许相同的所有内容
        {
            if(j < i) banned[s[j] - 'a'] = true;
        }
        for(int j = 0;j < 26;j++) if(!banned[j])// 贪心找出字典序最小的
        {
            s += 'a' + j;
            need[dsu.get(i)] = 'a' + j;
            break;
        }
    }
    for(char c : s)
    {
        if(c == '#' || c == '$');
        else cout<<c;
    }
}
```
:::
