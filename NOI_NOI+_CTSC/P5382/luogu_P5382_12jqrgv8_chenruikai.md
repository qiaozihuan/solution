这道题第一眼建图，把每个引导关系之间连一条有向边，这样一来，可以在 $\Theta(n)$ 的时间内求出哪些话题会被提及。

然后再关心发起哪个话题的问题。简化问题：如果只能提及一个话题，那么很显然，只要枚举每一个点然后按前面的方法算取个最大值就 OK 了。

但是本题中要求可以发起多个，最直接的想法就是枚举发起了哪些话题，能在 $\Theta(2^{700})$ 这样优异的复杂度内求出。再进一步，可能想到 DP，可能能行但是我没尝试。

那这该如何是好呢？~~莫过于打开题解~~设 $max_i,max_j,t_i,t_j$ 分别表示最长的时间，发起者自己的时间。可以证明，对于任意两个 $\frac{max_i}{t_i}\ge \frac{max_j}{t_j}$，合并之后的最大情况 $\frac{(max_i+max_j)}{(t_i+t_j)}$（发起者感兴趣的之间没有交集）也比 $\frac{max_i}{t_i}$ 小，所以说只发起一个的方案一定更优。

具体证明
$$
\begin{aligned}
\text{设}\frac{max_i}{t_i}=k_i,\frac{max_j}{t_j}=k_j\\
\implies max_i=k_i\times t_i,max_j=k_j\times t_j\\
\frac{max_i}{t_i}-\frac{max_i+max_j}{t_i+t_j}&=
k_i-\frac{k_i\times t_i+k_j\times t_j}{t_i+t_j}\\
&=\frac{(k_i-k_j)\times t_j}{t_i+t_j}\\
k_i
\ge k_j\implies(k_i-k_j)\times \frac{t_j}{t_i+t_j}>0\\
\end{aligned}
$$
所以得证了。

而后事情就好办了，每个求一遍，搞个最大，就是答案。

我做这道题时先看错题了，以为只能发起一个，发现样例居然都对，然后就开始想了。

### code
```cpp
#include <bits/stdc++.h>
using namespace std;

#define debug 1
#define debugpart if(debug)
struct cell
{
    vector <int> con , peo;
    int l;
    bool vis;
};
int t[701];
vector <int> source;
vector <int> mem_max , mem0;
cell point[701];
int pn , en;
void addedge(int frompos , int endpos){point[frompos].con.push_back(endpos);}
void addpeo(int pos , int peo){point[pos].peo.push_back(peo);if(peo == 0)source.push_back(pos);}
void work(int pos)
{
    for(int i = 0;i < pn;i++)point[i].vis = false;
    memset(t , 0 , sizeof(int) * pn);
    queue <int> w;w.push(pos);
    while(!w.empty())
    {
        pos = w.front();w.pop();
        if(point[pos].vis)continue;
        point[pos].vis = true;
        for(int i : point[pos].peo)
            t[i] += point[pos].l;
        for(int nextpos : point[pos].con)
        {
            if(!point[nextpos].vis)
            {
                w.push(nextpos);
            }
        }
    }
}
int main()
{
    cin >> pn >> en;int a , b;
    for(int i = 0;i < pn;i++){cin >> a;addpeo(i , a - 1);}
    for(int i = 0;i < pn;i++)cin >> point[i].l;
    for(int i = 0;i < en;i++)
    {
        cin >> a >> b;
        addedge(a - 1 , b - 1);
    }
    int ans0 = 1 , ans_max = 0 , maxn;
    for(unsigned long long int i = 0;
        i < source.size();i++)
    {
        work(source[i]);
        maxn = 0;
        for(int j = 1;j < pn;j++)
            maxn = max(maxn , t[j]);
        if(i == 0){ans0 = t[0] , ans_max = maxn;}
        else if(maxn * ans0 >= ans_max * t[0])
            ans0 = t[0] , ans_max = maxn;
    }
    cout << ans_max / ans0 << '\n';
    return 0;
}
```
玥玥月月如今朝。
