终于找到一道可以交题解的题了！  
正好其它题解都不太清楚，就来整一发良心题解。  
[题目传送门](https://www.luogu.com.cn/problem/P3279)
## 暴力解法
首先，题目给出的 `中心的最长回文串长度` 其实告诉了我们哪些字符**一定相同**，哪些字符**一定不同**。  

由于相等的传递性，相同的字符其实构成了一个连通块两个字符连通意味着它们相同（反过来不一定，因为题目给定的信息不够）。  

而两个字符一定不同，意味着它们所属的连通块一定不同，即两个连通块不能分配相同的字符。否则就可以。  

因此，我们可以记录每个连通块和哪些连通块不同，然后逐个连通块枚举，分配给它**与和它不同的连通块都不同**的字符。处理连通块可以用并查集。  
代码：
```
// Coded by xingyu671
// 算法: 数据结构 - 并查集
// 时间复杂度: O(N^2), 空间复杂度: O(N)

#include <bits/stdc++.h>
using namespace std;
const int Nax = 2e5+5;
int fa[Nax+5],R[Nax+5],N;
list<int> NE[Nax+5];
char col[Nax+5];
bool cdnt[128];
int find(int x)
{
    if(x == fa[x]) return x;
    return fa[x] = find(fa[x]);
}
void merge(int x,int y)
{
    x = find(x),y = find(y);
    if(x == y) return;
    fa[x] = y;
}
int main()
{
    scanf("%d",&N);
    for(int i = 1;i <= N;i++)
        scanf("%d",R+(i*2));
    for(int i = 1;i < N;i++)
        scanf("%d",R+(i*2+1));
    for(int i = 1;i <= N;i++) fa[i] = i;
    for(int i = 1;i <= 2*N;i++)
    {
        for(int j = i&1;j <= R[i];j+=2) merge(((i-j)>>1),((i+j)>>1));
    }
    for(int i = 1;i <= 2*N;i++)
    {
        NE[find((i-R[i]-1)>>1)].push_back(find((i+R[i]+1)>>1));
        NE[find((i+R[i]+1)>>1)].push_back(find((i-R[i]-1)>>1));
    }
    for(int i = 1;i <= N;i++)
    {
        // cout << find(i) << ' ';
        if(!col[find(i)])
        {
            memset(cdnt,false,sizeof(cdnt));
            for(auto j : NE[find(i)]) cdnt[col[j]] = true;
            for(char c = 'a';c <= 'z';c++)
                if(!cdnt[c])
                {
                    col[find(i)] = c;
                    break;
                }
        }
    }
    for(int i = 1;i <= N;i++) printf("%c",col[find(i)]);
    return 0;
}
```
## 正解
首先，暴力的时间瓶颈在于连接相同字符。   
通过模拟，我们发现：

![](https://cdn.luogu.com.cn/upload/image_hosting/02vmvojz.png)
其中，同色点代表相同字符。
我们可以看到，$i$ 的对称范围内，同色点 $a$、$b$、$c$、$d$ 已经通过 $a$、$b$ 间的线段连接起来了，所以无需连接。
所以，节点 $j$ 只需要暴力连接 $i$ 的对称范围外的点对就行了。
这可以理解为 `Manacher` 的变种。
通过将暴力连接改成 `Manacher` 的变种即可优化到 $O(N)$ 。  
代码：
```
// Coded by xingyu671
// 算法: 数据结构 - 并查集
// 时间复杂度: O(N^2), 空间复杂度: O(N)

#include <bits/stdc++.h>
using namespace std;
const int Nax = 2e5+5;
int fa[Nax+5],R[Nax+5],N;
list<int> NE[Nax+5];
char col[Nax+5];
bool cdnt[128];
int find(int x)
{
    if(x == fa[x]) return x;
    return fa[x] = find(fa[x]);
}
void merge(int x,int y)
{
    x = find(x),y = find(y);
    if(x == y) return;
    fa[x] = y;
}
int main()
{
    scanf("%d",&N);
    for(int i = 1;i <= N;i++)
        scanf("%d",R+(i*2));
    for(int i = 1;i < N;i++)
        scanf("%d",R+(i*2+1));
    for(int i = 1;i <= N;i++) fa[i] = i;
    for(int j = 1,i = 0;j <= 2*N;j++)
    {
        for(int k = i+R[i]-j+1;k <= R[j];k+=2) merge(((j-k)>>1),((j+k)>>1));
        if(j+R[j] > i+R[i]) i = j;
    }
    for(int i = 1;i <= 2*N;i++)
    {
        NE[find((i-R[i]-1)>>1)].push_back(find((i+R[i]+1)>>1));
        NE[find((i+R[i]+1)>>1)].push_back(find((i-R[i]-1)>>1));
    }
    for(int i = 1;i <= N;i++)
    {
        if(!col[find(i)])
        {
            memset(cdnt,false,sizeof(cdnt));
            for(auto j : NE[find(i)]) cdnt[col[j]] = true;
            for(char c = 'a';c <= 'z';c++)
                if(!cdnt[c])
                {
                    col[find(i)] = c;
                    break;
                }
        }
    }
    for(int i = 1;i <= N;i++) printf("%c",col[find(i)]);
    return 0;
}
```
