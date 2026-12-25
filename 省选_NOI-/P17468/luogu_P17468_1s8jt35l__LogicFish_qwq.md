提供一种十分猎奇的离线 $+$ 树状数组的做法。  
~~已经猎奇到自己都看不懂了。我是懂复杂化的。~~
# 思路
人类的注意力在闪耀。我也不知道当时怎么就想到用树状数组优化暴力了。  
后文使用“被挤到边界”描述“一个车，如果移动 $k$ 步之后超过了棋盘，那么它将会在棋盘的边界格子上”。
## 暴力
这个没什么好说的，对每次移动直接修改（**注意边界问题**），对于每次查询直接统计。
## 性质 1
很容易想到，如果没有边界这个限制，那么所有车的移动一模一样。那我为啥要挨个处理车子？直接维护全局偏移量 $offsetX, offsetY$。  
所以难点在“怎么加上边界的限制”。动用人类智慧，我可以处理一个“实时窗口”。这个窗口一开始和棋盘一样大，并与棋盘重合。当每辆车移动的时候，窗口也跟着动。此时，我们不需要真的让车的坐标改来改去，直接用“全局偏移”与“窗口大小”就能算出每辆车在哪里。  
当窗口移动时，某部分超出了棋盘，就**永久地**把超出去的部分砍掉。这样一来我们就能确保车子不会超过这个窗口的范围。  
使用 $minX, maxX, minY, maxY$ 四个值，表示窗口的上下边界、左右边界。实时计算怎么处理？举个例子，有需要的可以借此理解一下：
:::info[例子]
只举一行的例子。这一行一开始有两辆车：
```
id = 1   2   3   4   5
     .   .   1   .   2
```
此时没有偏移，$offsetY=0, minY=1,maxY=n=5$（后两个值初始就表示棋盘的范围嘛）。  
把窗口框出的地方用中括号表示（**没有显示车！**）：
```
id = 1 2 3 4 5
    [. . . . .]
```
现在往右移一格，那么偏移量 $offsetY+1$，窗口两端分别也加一，现在 $minY=2, maxY=6$。  
由于 $maxY$ 超出了棋盘的 $n$ 的大小，因此把 $maxY$ 砍掉多余的部分，变成 $5$。那么窗口就是这个样子：
```
id = 1 2 3 4 5
     .[. . . .]
```
那么现在车 $1,2$ 分别在哪呢？  
计算现在车 $1$ 的 $curY = posY + offsetY=3+1=4$，其中 $posY$ 是初始值，不可改动的。  
因为 $curY\in [minY,maxY]$，也就是处在窗口内部，因此直接的 $curY$ 就是当前坐标；  
车 $2$ 同理，$curY=posY+offsetY=5+1=6$，但这个时候超出了窗口！没办法，只能把车 $2$“拽”回来，真正的 $curY=5$，即现在的窗口右边界。  
我们接着左移两格，$offsetY=-1$（因为 $1-2=-1$），$minY=0,maxY=3$。这个时候 $minY$ 出问题了，比棋盘最左边 $1$ 还要小，于是改成 $minY=1$。窗口现在来到了这里：
```
id = 1 2 3 4 5
    [. . .]. .
```
那对于车 $2$ 是什么情况呢？$curY=posY+offsetY=4$，没有超出棋盘，难道答案是 $4$？  
当然不是，因为我们判断“超过”，问的是超过**窗口**了没有，此时 $maxY=3$，是超过了的，所以 $curY=3$。事实上也正是如此。
:::  
简单理解：如果移动之后车没有超出窗口，那就也不会超出原来的棋盘，不用管，直接算即可。**否则**，就让窗口边界把车给“拽”回来，这样算就是正确的。  
因此，对于 `?` 查询，可以用判断 $\operatorname{O}(1)$ 解决，写个判断就成。
:::success[移动与 `?` 查询]
```cpp
inline int Upd(int x, int low, int up){
    if(x > up) x = up;
    if(x < low) x = low;
    return x;
}
void Input(){
    int x, y;
    rep(i, 1, n){
        std::cin >> x >> y;
        carX[i] = x, carY[i] = y;
    }
}
//把位置拉回来
void Solve(){
    char op;
    int k;
    rep(i, 1, m){
        std::cin >> op;
        if(op == 'U' || op == 'D' || op == 'L' || op == 'R'){
            std::cin >> k;
            //四向移动
            if(op == 'U')
                offsetX -= k,
                minX = std::max(1ll, minX - k),
                maxX = std::max(1ll, maxX - k);
            else if(op == 'D')
                offsetX += k,
                minX = std::min(n,   minX + k),
                maxX = std::min(n,   maxX + k);
            else if(op == 'L')
                offsetY -= k,
                minY = std::max(1ll, minY - k),
                maxY = std::max(1ll, maxY - k);
            else
                offsetY += k,
                minY = std::min(n,   minY + k),
                maxY = std::min(n,   maxY + k);
        }else if(op == '?'){//查坐标
            std::cin >> k;
            std::cout << Upd(carX[k] + offsetX, minX, maxX) << " " << Upd(carY[k] + offsetY, minY, maxY) << "\n";
        }
    }
}
```
:::
## 性质 2
看了一圈之后，很明显，问题的关键就是 `!` 查询了，这玩意儿暴力统计太慢了。有什么方法给它加个速？  
回到题面：求当前位于同一个方格内的车的对数。什么时候在同一个方格内部？就是当前两个车的行列坐标一样。  
这很废话，但是，别忘了我们是有移动的啊。别忘了会有很多车被边界“拽”到窗口边上去啊。具体怎么拽的呢？  
设 $x+offsetX\le minX$，也就是说，所有第 $x$ 行的车，在移动之后，被挤到边界 $minX$，变形之后得到 $x\le minX - offsetX$。我们记 $A = minX-offsetX$，那么所有 $x \le A$ 的车最终会被挤到第 $minX$ 行。同时，记 $B=maxX-offsetX$，也就是所有 $x \ge B$ 的车会被挤到第 $maxX$ 行。中间那些 $A\lt x \lt B$ 的车还没被挤，且初始状态不在同一格，因此无需判断。  
相应地，对于列号，记 $C=minY-offsetY,\ D=maxY-offsetY$，所以 $y\le C$ 的车在第 $minY$ 列，$y \ge D$ 的车在第 $maxY$ 列。  
## 统计答案
我们求的“车的对数”，必须要**行列同时相等**。对于那些 $A\lt x \lt B$ 或者 $C\lt y\lt D$ 的车，不会挤到窗口边上，而初始每辆车的行、列两两不同，因此最后的答案只会从 $\bm{x\in [1,A]\cup[B,n]}$ **且** $\bm{y\in[1,C]\cup[D,n]}$ 的车子里统计出来。  
我们一看，哎呀！这不就是四个矩形吗！分别是这些：
- $x\in[1,A], y\in[1,C]$ 的车，最后被挤到**坐标** $(minX,minY)$；
- $x\in[1,A], y\in[D,n]$ 的车，最后被挤到**坐标** $(minX,maxY)$；
- $x\in[B,n], y\in[1,C]$ 的车，最后被挤到**坐标** $(maxX,minY)$；
- $x\in[B,n], y\in[D,n]$ 的车，最后被挤到**坐标** $(maxX,maxY)$。

对于任意一个点，如果有 $cnt$ 辆车，那么就会产生 $\dfrac{cnt(cnt-1)}{2}$ 对。四个角的结果加一块儿，就是我们要输出的答案了！  
不过我们要注意一个问题：在移动的时候，有可能窗口被压成只剩一行（一列），甚至只有一个点了！这个时候至少两个角重合，会导致重复计数。对这种情况，我们只需要特判就行。  
如果只剩一格了（$minX=maxX,minY=maxY$），答案就是 $\dfrac{n(n-1)}{2}$。  
否则，如果都挤到同一行了，此时的 $minY, maxY$ 依然不相等，那么 $C,D$ 也是不相等的。所有 $y\le C$ 的在列 $minY$ 这里，所有 $y\ge D$ 的在列 $maxY$ 这里。于是乎，答案就是这两格的方案数相加。  
挤到同一列的求法相似，不再赘述。 

## 快速计算每次 `!` 查询时，棋盘的状态
知道答案怎么来还不行，得知道答案怎么算。首先可以想到用前缀和求二维矩形内部有多少车。也就是 $sum_{X,Y}$ 表示矩形 $[1,X]\times[1,Y]$ 里有多少车。于是乎，在四个角的车的总数就是这样的：
- 对于 $(minX,minY)$，覆盖了 $[1,A]\times[1,C]$，答案为 $sum_{A,C}$。
- 对于 $(minX,maxY)$，覆盖了 $[1,A]\times[D,n]$，答案为 $sum_{A,n}-sum_{A,D-1}$。
- 对于 $(maxX,minY)$，覆盖了 $[B,n]\times[1,C]$，答案为 $sum_{n,C}-sum_{B-1,C}$。
- 对于 $(maxX,maxY)$，覆盖了 $[B,n]\times[D,n]$，答案为 $sum_{n,n}-sum_{B-1,n}-sum_{n,D-1}+sum_{B-1,D-1}$。

但是这样单单一遍查询就已经要 $\operatorname{O}(n^{2})$ 级别的时间和空间了。车到山前必有路，有什么可能有用，但我们目前没有使用的性质呢？
> 一开始，**每行或每列恰好包含一个车**。

说明什么？一开始的 $x,y$ 是**一一对应**的！考虑定义 $pos_{x}=y$，表示“行号 $x$ 的车在第 $y$ 列”。现在再来看，我们发现，$sum_{X,Y}$ 还表示：所有 $x\le X$ 的车里，有多少的 $y\le Y$，换成 $pos_{x}$ 就是 $x\in[1,X]$ 的，$pos_{x}\le Y$ 的个数。  
这里就比较明显了，用**树状数组**维护，先把 $x$ 升序排序，按顺序插入 $pos_{x}$，把它丢进树状数组 $BIT$ 里，所以 $BIT_{Y}$ 就是 $sum_{X,Y}$ 的值（升序处理 $x$ 保证了目前的所有车都满足 $x\le X$，而树状数组本身记录的就是前缀和）。  
既然答案最后只从四个点来的，所以我们可以把所有 `!` 查询离线下来统一处理，因为已经被我们优化成了“前缀和询问”，所以当然可以统一更新答案，统一处理移动。即便如此，我们还是需要大量的前缀和，前文提到计算方式：
> 对于 $(minX,minY)$，覆盖了 $[1,A]\times[1,C]$，答案为 $sum_{A,C}$。  
> 对于 $(minX,maxY)$，覆盖了 $[1,A]\times[D,n]$，答案为 $\bm{sum_{A,n}}-sum_{A,D-1}$。  
> 对于 $(maxX,minY)$，覆盖了 $[B,n]\times[1,C]$，答案为 $\bm{sum_{n,C}}-sum_{B-1,C}$。  
> 对于 $(maxX,maxY)$，覆盖了 $[B,n]\times[D,n]$，答案为 $\bm{sum_{n,n}}-\bm{sum_{B-1,n}}-\bm{sum_{n,D-1}}+sum_{B-1,D-1}$。

注意标黑的项，它们的下标都有至少一个 $n$，这有什么呢？  
> 一开始，**每行或每列恰好包含一个车**。

所以，如果问的是“总共有 $n$ 行（列）和 $k$ 列（行）”有多少车，那结果必然是 $k$，因为每行（列）都必须有一辆车！所以我们可以省掉这些和：
- $sum_{A,n}\rarr A$
- $sum_{n,C}\rarr C$
- $sum_{n,n}\rarr n$
- $sum_{B-1,n}\rarr B-1$
- $sum_{n,D-1}\rarr D-1$

再使用树状数组 $BIT$，这里假设我们**按正确的顺序先后处理了修改与查询**，也就是说**每次查询时，用到的“当前状态”是最新的和正确的**：
- 对于 $(minX,minY)$，覆盖了 $[1,A]\times[1,C]$，答案为此时的 $BIT_{C}$（处理了所有 $x\le \bm{A}$ 的车）。
- 对于 $(minX,maxY)$，覆盖了 $[1,A]\times[D,n]$，答案为此时的 $A-BIT_{D-1}$（处理了所有 $x\le \bm{A}$ 的车）。
- 对于 $(maxX,minY)$，覆盖了 $[B,n]\times[1,C]$，答案为此时的 $C-BIT_{C}$（处理了所有 $x\le \bm{B-1}$ 的车）。
- 对于 $(maxX,maxY)$，覆盖了 $[B,n]\times[D,n]$，答案为此时的 $n-(B-1)-(D-1)+BIT_{B-1}$（处理了所有 $x\le \bm{B-1}$ 的车）。

那么，一次 `!` 查询最多需要 $4$ 次访问 $BIT$，大大减少了常数。不过，我们需要**完整地知道**每次查询时，棋盘的状态；同时需要对应每次访问 $BIT$ 对应的是哪个 `!` 查询，不然有的查询用到了同一点，但却由于移动对应了不同状态，十分难缠。  
因此定义两个结构体辅助查询，`Query` 用来记录“是第 $id$ 个查询，四个角的数量分别是 $cnt_{1},cnt_{2},cnt_{3},cnt_{4}$，同时此时的棋盘状态（$6$ 个数字就可以还原整个棋盘）”；`PreQ` 就是 `Query` 之前的意思，也就是每次查询需要知道“什么时候”的“树状数组哪里”的值。
```cpp
struct Query{
    int id;
    int cnt[5];//四个角的车数
    int mnX, mxX, mnY, mxY, offX, offY;
    //此次查询的“快照”
};
struct PreQ{
    int X, Y, qid, corner, add;
    //查询sum[X][Y] 的值，也就是“更新前 X 的车”之后的 BIT[Y]
    //qid：对应Query的第qid次查询
    //corner：这次查询的哪个角
    //add：应该加上还是减去
    bool operator<(const PreQ rhs) const;
};
bool PreQ::operator<(const PreQ rhs) const{
    return X < rhs.X;//按 X 升序处理
}
```
由此就可以得到如下代码，首先保存每个 `!` 查询：
:::success[保存 `!` 查询要用的东西]
```cpp
struct Ans{//储存答案的结构体，y=-1表示 ! 查询，只输出一个数
    int x, y;
};
int totq;
Ans ans[MAXN+5];
int totbg, totpb;
Query bang[MAXN+5];
PreQ preq[MAXN<<2|5];
void Solve(){
    rep(i, 1, n) pos[carX[i]] = carY[i];//更新pos
    char op;
    int k;
    rep(i, 1, m){
        std::cin >> op;
        if(op == 'U' || op == 'D' || op == 'L' || op == 'R'){
            //......
        }else if(op == '?'){
            //......
        }else if(op == '!'){
            ++totq;//总共的询问次数，包括 ? 查询
            int bid = ++totbg;//! 查询的次数
            bang[bid].id = totq,
            bang[bid].mnX = minX, bang[bid].mxX = maxX, bang[bid].mnY = minY, bang[bid].mxY = maxY, bang[bid].offX = offsetX, bang[bid].offY = offsetY;//保存当前点的快照（虽然不会用到，但是便于调试）
            bool oneX = (minX == maxX), oneY = (minY == maxY);//是否只有一行/一列
            if(oneX && oneY)//退化成一个点
                ans[totq].x = n * (n-1) >> 1, ans[totq].y = -1,
                bang[bid].id = -1;//这个意思是不需要对bang修改了
            else if(oneX){//只有一行，计算列的贡献，使用前文的Upd函数
                int up = Upd(minY-offsetY, 0, n),
                    down = n - Upd(maxY-offsetY-1, 0, n);
                ans[totq].x = (up * (up-1) >> 1) + (down * (down-1) >> 1), ans[totq].y = -1;
                bang[bid].id = -1;//保存答案之后再次标记为“不处理”
            }else if(oneY){
                int left = Upd(minX-offsetX, 0, n),
                    right = n - Upd(maxX-offsetX-1, 0, n);
                ans[totq].x = (left * (left-1) >> 1) + (right * (right-1) >> 1), ans[totq].y = -1;
                bang[bid].id = -1;
            }else{
                int A = minX - offsetX,
                    B = maxX - offsetX,
                    C = minY - offsetY,
                    D = maxY - offsetY;
                A = Upd(A, 0, n), B = Upd(B, 1, n+1), C = Upd(C, 0 ,n), D = Upd(D, 1, n+1);
                //注意：A,C可能<1，也就是左边、上边没有车被挤过来，所以此时赋值为0
                //同理，B,D可能>n，右边、下边没有车，赋值为n+1
                bang[bid].cnt[1] = 0,                 preq[++totpb] = {A,   C,   bid, 1, +1};//minX,minY
                bang[bid].cnt[2] = A,                 preq[++totpb] = {A,   D-1, bid, 2, -1};//minX,maxY
                bang[bid].cnt[3] = C,                 preq[++totpb] = {B-1, C,   bid, 3, -1};//maxX,minY
                bang[bid].cnt[4] = n - (B-1) - (D-1), preq[++totpb] = {B-1, D-1, bid, 4, +1};//maxX,maxY
                //一一对应，往里存就行
                //这里先把cnt[]赋一个初始值，方便计算。
            }
        }
    }
    CalcQ();//在这里统一处理！
}
```
:::
接下来是重头戏，计算**没有退化成单行/单点**的 `!` 查询。  
按照前面的分析，首先按照每辆车的 $x$ 从小到大处理树状数组，这样在每一个需要访问树状数组的时候，能保证目前需要的东西都已经处理好。然后，直接在 `Query` 的“对应角落”加上树状数组返回的结果，就是这个查询时，最终四个角里有什么。  
接着，就直接计算答案。把四个角的方案数加起来就可，但是“退化”情况中多个角重合了，所以应该跳过这些查询的计算。
:::success[计算 `!` 查询的答案]
```cpp
inline void CalcQ(){
    std::sort(preq+1, preq+totpb+1);//先排序
    int curX = 1, res;//当前处理了哪些行
    rep(i, 1, totpb){
        PreQ &pq = preq[i];
        while(curX <= pq.X && curX <= n)
            bitt.Add(pos[curX++], 1);//把所有x<=当前询问的答案全部计入bitt
        res = bitt.Query(pq.Y);//然后再计算答案
        bang[pq.qid].cnt[pq.corner] += res * pq.add;//哪个角落，加还是减
    }
    rep(i, 1, totbg){
        Query &bg = bang[i];
        if(bg.id == -1) continue;//跳过退化情况
        res = 0;
        rep(j, 1, 4) res += (bg.cnt[j]) * (bg.cnt[j]-1) >> 1;//加上四个角的
        ans[bg.id].x = res, ans[bg.id].y = -1;//记得让y=-1
    }
}
void Answer(){//最后输出就很简单了
    rep(i, 1, totq){
        std::cout << ans[i].x;
        if(ans[i].y != -1) std::cout << " " << ans[i].y;
        std::cout << "\n";
    }
}
```
:::
# 代码
## 时间复杂度分析
::cute-table{tuack}
|代码任务|复杂度|备注|
|:-:|:-:|:-|
|预处理|$\operatorname{O}(n)$|清空树状数组，初始化|
|输入|$\operatorname{O}(n+m)$|读入车的坐标，以及 $m$ 次操作|
|处理每个操作|$\operatorname{O}(m)$|移动与 `?` 查询都是 $\operatorname{O}(1)$ 做法，`!` 查询放在后面处理|
|将 `PreQ` 排序|$\operatorname{O}(k\log k)$|这里 $k$ 是 `!` 查询的个数，每个查询最多访问树状数组 $4$ 次（常数忽略），故最终的 `PreQ` 数组里存储了之多 $4k$ 个需要计算的前缀和。|
|处理树状数组|$\operatorname{O}((n+k)\log n)$|`curX` 单向从 $1$ 到 $n$，每次修改树状数组 $\log n$|
|累计答案|$\operatorname{O}(k)$|把四个角加起来|
|输出|$\operatorname{O}(q)$|这里 $q$ 是查询的次数|
|总复杂度|$\operatorname{O}((n+m)\log n+m\log m)$|对于单组测试而言。这里 $k\le 4m,q\le m$，直接用 $m$ 代换|
|最终复杂度（多组测试）|$\operatorname{O}(T((n+m)\log n+m\log m))$ 或 $\operatorname{O}((\sum n+\sum m)\log(\max n)+\sum m\log(\max m))$|<|

按照数据范围的上限计算，$\sum n \le 10^{6},\sum m\le 10^{6},\max n\le 3\times 10^{5},\max m\le 3\times 10^{5}$，代入得到计算次数约为 $3\times 10 ^{6}\times\log_{2}{10^{5}}\approx 4.98\times 10^{7}$，这个计算量级是能通过本题的。

## Talk is cheap, show me the code!
:::success[AC Code]
```cpp
//Someone tell Vedal there is a problem with my AI.
#include<iostream>
#include<cstdio>
#include<algorithm>
#define int long long
#define rep(v, s, e) for(int v=(s);v<=(e);v++)
#define dec(v, e, s) for(int v=(e);v>=(s);v--)
const int MAXN = 3e5;
template<typename T>struct BIT{
    T bit[MAXN+5];
    inline void Add(int pos, T val);
    inline T Query(int pos);
    inline void Reset();
};
struct Query{
    int id;
    int cnt[5];
};
struct PreQ{
    int X, Y, qid, corner, add;
    bool operator<(const PreQ rhs) const;
};
struct Ans{
    int x, y;
};
BIT<int>bitt;
int n, m;
int carX[MAXN+5], carY[MAXN+5], pos[MAXN+5]; //pos[carX] = carY
int offsetX, offsetY, minX, maxX, minY, maxY;
int totq;
Ans ans[MAXN+5];
int totbg, totpb;
Query bang[MAXN+5];
PreQ preq[MAXN<<2|5];
inline int Upd(int x, int low, int up);
inline void CalcQ();
void Init(), PreSolve(), Input(), Solve(), Answer(), AC();
signed main(){
    AC();
    return 0;
}
void Init(){
    std::ios::sync_with_stdio(false),
    std::cin.tie(0),std::cout.tie(0);
    #ifndef ONLINE_JUDGE
    std::freopen("FILE.in" , "r", stdin );
    std::freopen("FILE.out", "w", stdout);
    #endif
}
void AC(){
    Init();
    int T = 1;
    std::cin >> T;
    while(T--){
        PreSolve();
        Input();
        Solve();
        Answer();
    }
}
void PreSolve(){
    std::cin >> n >> m;
    offsetX = offsetY = 0,
    minX = minY = 1,
    maxX = maxY = n;
    totq = 0;
    bitt.Reset();
    totbg = totpb = 0;
}
void Input(){
    int x, y;
    rep(i, 1, n){
        std::cin >> x >> y;
        carX[i] = x, carY[i] = y, pos[x] = y;
    }
}
void Solve(){
    char op;
    int k;
    rep(i, 1, m){
        std::cin >> op;
        if(op == 'U' || op == 'D' || op == 'L' || op == 'R'){
            std::cin >> k;
            if(op == 'U')
                offsetX -= k,
                minX = std::max(1ll, minX - k),
                maxX = std::max(1ll, maxX - k);
            else if(op == 'D')
                offsetX += k,
                minX = std::min(n,   minX + k),
                maxX = std::min(n,   maxX + k);
            else if(op == 'L')
                offsetY -= k,
                minY = std::max(1ll, minY - k),
                maxY = std::max(1ll, maxY - k);
            else
                offsetY += k,
                minY = std::min(n,   minY + k),
                maxY = std::min(n,   maxY + k);
        }else if(op == '?'){
            std::cin >> k;
            ans[++totq] = {Upd(carX[k] + offsetX, minX, maxX), 
                Upd(carY[k] + offsetY, minY, maxY)};
        }else if(op == '!'){
            ++totq;
            int bid = ++totbg;
            bang[bid].id = totq;
            bool oneX = (minX == maxX), oneY = (minY == maxY);
            if(oneX && oneY)
                ans[totq].x = n * (n-1) >> 1, ans[totq].y = -1,
                bang[bid].id = -1;
            else if(oneX){
                int up = Upd(minY-offsetY, 0, n),
                    down = n - Upd(maxY-offsetY-1, 0, n);
                ans[totq].x = (up * (up-1) >> 1) + (down * (down-1) >> 1), ans[totq].y = -1;
                bang[bid].id = -1;
            }else if(oneY){
                int left = Upd(minX-offsetX, 0, n),
                    right = n - Upd(maxX-offsetX-1, 0, n);
                ans[totq].x = (left * (left-1) >> 1) + (right * (right-1) >> 1), ans[totq].y = -1;
                bang[bid].id = -1;
            }else{
                int A = minX - offsetX,
                    B = maxX - offsetX,
                    C = minY - offsetY,
                    D = maxY - offsetY;
                A = Upd(A, 0, n), B = Upd(B, 1, n+1), C = Upd(C, 0 ,n), D = Upd(D, 1, n+1);
                bang[bid].cnt[1] = 0,                 preq[++totpb] = {A,   C,   bid, 1, +1};
                bang[bid].cnt[2] = A,                 preq[++totpb] = {A,   D-1, bid, 2, -1};
                bang[bid].cnt[3] = C,                 preq[++totpb] = {B-1, C,   bid, 3, -1};
                bang[bid].cnt[4] = n - (B-1) - (D-1), preq[++totpb] = {B-1, D-1, bid, 4, +1};
            }
        }
    }
    CalcQ();
}
void Answer(){
    rep(i, 1, totq){
        std::cout << ans[i].x;
        if(ans[i].y != -1) std::cout << " " << ans[i].y;
        std::cout << "\n";
    }
}
template<typename T>
inline void BIT<T>::Add(int pos, T val){
    for(;pos <= n; pos += pos&-pos) bit[pos] += val;
}
template<typename T>
inline T BIT<T>::Query(int pos){
    T res={};
    for(; pos; pos -= pos&-pos) res += bit[pos];
    return res;
}
template<typename T>
inline void BIT<T>::Reset(){
    rep(i, 0, n) bit[i] = 0;
}
bool PreQ::operator<(const PreQ rhs) const{
    return X < rhs.X;
}
inline int Upd(int x, int low, int up){
    if(x > up) x = up;
    if(x < low) x = low;
    return x;
}
inline void CalcQ(){
    std::sort(preq+1, preq+totpb+1);
    int curX = 1, res;
    rep(i, 1, totpb){
        PreQ &pq = preq[i];
        while(curX <= pq.X && curX <= n)
            bitt.Add(pos[curX++], 1);
        res = bitt.Query(pq.Y);
        bang[pq.qid].cnt[pq.corner] += res * pq.add;
    }
    rep(i, 1, totbg){
        Query &bg = bang[i];
        if(bg.id == -1) continue;
        res = 0;
        rep(j, 1, 4) res += (bg.cnt[j]) * (bg.cnt[j]-1) >> 1;
        ans[bg.id].x = res, ans[bg.id].y = -1;
    }
}
```
:::
