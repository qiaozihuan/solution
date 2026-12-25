# 前言
这题开始是写了一个明显的错解，收获 0pts，后面看了一下题解，然后听了讲题（~~整个讲题中听得最懂的一个了~~），最后调了~~一下~~才写出来。
# 题解
我们发现，每次向右或向下，横纵坐标之和会从 $x+y$ 变为 $x+y+1$，易得横纵坐标之和 $1 \sim n+m$ 在一条路径中会经过恰好一次。这是一条较为重要的性质，我们待会会继续用。使用数组 $cnt_i$ 维护。

现在我们考虑在什么情况下会输出 $1$，根据上面的性质，不难得到，当 $cnt_{x+y} \ge 2$ 时，$(x,y)$ 可以放置家具。如果该点不在任何一条路径上，即它无法从 $(1,1)$ 到达，或无法从它到达 $(n,m)$，也可以进行放置。

对于如何计算上面的第二种情况，我们维护一个 bool 数组 $in_{x,y}$，考虑转移式，从移动方向上，可以知道将 $in_{x-1,y}$ 与 $in_{x,y-1}$ 做或运算即可。反过来同理。这是讲题人给出的一个步骤，没听之前是没有考虑到这的。

接下来，我们考虑如何将这些对点的标记（我知道你们可能看不懂，但是可以先继续看，后面会做解释）扩散出去。实际上，根据移动方向，如果上面和左边，或下面与右边都标记过，则该点也应当进行标记，因为该点无法延伸到 $(1,1)$ 或 $(n,m)$。

刚才前面对 $1$ 讨论的第二种情况实则就是被标记上了。

::::info[对于标记的解释]
对于这个标记从本质上来看，实际上就是你能否到达该点（包括了超出边界的，本身就是家具的，也需要进行标记）。如果实在无法理解这个标记，这个其实是笔者参照了[这个题解](https://www.luogu.com.cn/article/jp511ymi)中的“好点”一说。
:::warning[注意]
这里需要注意，如果在需要进行扩散操作时，先看当前点有没有标记，如果有，跳过，无需浪费时间去扩散，因为之前肯定会扩散，而且扩散会导致 $cnt$ 数组无意义的减少，导致神秘错误（~~别问我怎么知道的~~）。
:::
::::

# 代码
鄙人不才，讲的比较模糊，如果有不懂可以参照以下代码。

::::success[AC CODE]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
const int N = 1005;
int n , m , q , c[N][N];
int cnt[N << 1];
bool in[N][N] , in2[N][N] , nf[N][N];
void dfs(int x , int y){
    if(nf[x][y])return;
    if(x == 1 && y == 1)return;
    if(x == n && y == m)return;
    if(nf[x + 1][y] && nf[x][y + 1])nf[x][y] = true;
    if(nf[x - 1][y] && nf[x][y - 1])nf[x][y] = true;
    if(!nf[x][y])return;
    if(cnt[x + y])cnt[x + y]--;
    dfs(x + 1 , y);
    dfs(x , y + 1);
    dfs(x - 1 , y);
    dfs(x , y - 1);
}
int main(){
    cin >> n >> m;
    for(int i = 1;i <= n;i++){
        for(int j = 1;j <= m;j++)cin >> c[i][j];
    }
    in[1][1] = true;
    for(int i = 1;i <= n;i++){
        for(int j = 1;j <= m;j++){
            if(i == 1 && j == 1)continue;
            if(c[i][j] == 1)continue;
            in[i][j] = (in[i - 1][j] || in[i][j - 1]);
        }
    }
    in2[n][m] = true;
    for(int i = n;i;i--){
        for(int j = m;j;j--){
            if(i == n && j == m)continue;
            if(c[i][j] == 1)continue;
            in2[i][j] = (in2[i + 1][j] || in2[i][j + 1]);
        }
    }
    for(int i = 0;i <= n + 1;i++)nf[i][0] = nf[i][m + 1] = true;
    for(int i = 0;i <= m + 1;i++)nf[0][i] = nf[n + 1][i] = true;
    for(int i = 1;i <= n;i++){
        for(int j = 1;j <= m;j++){
            if(c[i][j] == 1){
                nf[i][j] = true;
                continue;
            }
            if(!in[i][j] || !in2[i][j]){
                nf[i][j] = true;
                continue;
            }
            cnt[i + j]++;
        }
    }
    cin >> q;
    while(q--){
        int x , y;
        cin >> x >> y;
        if(cnt[x + y] > 1 || nf[x][y]){
            cout << 1 << '\n';
            if(nf[x][y])continue;
            nf[x][y] = true;
            if(cnt[x + y])cnt[x + y]--;
            dfs(x + 1 , y);
            dfs(x , y + 1);
            dfs(x - 1 , y);
            dfs(x , y - 1);
        }else cout << 0 << '\n';
    }
    return 0;
}
```
::::

都看到这了点个赞呗。

另外这篇文章是本人挤时间写的，语言表述可能有误，欢迎吐槽与修正。
