暴力好像可以拿 $8 \operatorname{pts}$，但是能过好多测试点。  
这就是开捆绑测试的理由吗，出题人你这家伙……  
篇幅较长，但思路比较清晰，建议搭配草稿纸耐心观看。
## 思路
### 暴力
如果想看正解，就把它折叠起来吧。  
::::info[贪心解法]{open}
贪心地想，我们可以让 Alice 和 Bob 两个人一直用跳板，尽可能扩大两个人的距离，于是他们就拥有大量的“缓冲地带”，可以慢慢往终点走。毕竟跳远了还能走回来，不会导致无解。  
比如样例 $2$ 的第一组询问，Alice 从 $a=5$，Bob 从 $b=6$，开始使用跳板。于是：
1. Bob 用跳板 $6\rarr 8$。
2. Alice 用跳板 $7 \rarr 4$。
3. Bob 用跳板 $5\rarr 10$。

三次之后，Alice不能通过跳板**减小**位置坐标，Bob 也不能用跳板**增大**坐标。这个时候，我们就说两个人走到“极限”了，此时慢慢往回走，就可以走到两端内任意一对“终点坐标”，比如这组起点的“极限”是 $4, 10$，就可以走到 $4,10$，或者 $5,7$ 之类的。  
所以，对于每次询问，考虑暴力扩展 Alice 和 Bob 最远能到哪里。我们扫描这俩人框起来的区间 $[a,b]$，看看两个人能往外面走多远。具体的，借助这个区域内的跳板，找到跳跃的最小值最大值，就是这个区间里俩人能走的最远距离。因为两个人不能“交叉”，为了保证这个点，需要不断重复这个“扩大区间”的过程，直到不能再扩大了。  
复杂度 $\operatorname{O}(n^{2}q)$。
:::success[暴力，部分分，捆绑测试 $8\operatorname{pts}$]
```cpp
//Someone tell Vedal there is a problem with my AI.
#include<iostream>
#include<cstdio>
#include<vector>
#include<algorithm>
#define int long long
#define rep(v, s, e) for(int v=(s);v<=(e);v++)
#define dec(v, e, s) for(int v=(e);v>=(s);v--)
const int MAXN = 2e5;
int n, m, q;
int minj, maxj;
int toa[MAXN+5],tob[MAXN+5];
inline bool Judge(int a, int b, int c, int d);
void Init(), PreSolve(), Input(), Solve(), Answer(), AC();
signed main(){
    AC();
    return 0;
}
void Init(){
    std::ios::sync_with_stdio(false),
    std::cin.tie(0),std::cout.tie(0);
    #ifndef ONLINE_JUDGE
    std::freopen("query.in" , "r", stdin );
    std::freopen("query.out", "w", stdout);
    #endif
}
void AC(){
    Init();
    int T = 1;
    //std::cin >> T;
    while(T--){
        PreSolve();
        Input();
        Solve();
        Answer();
    }
}
void PreSolve(){}
void Input(){
    std::cin >> n >> m;
    int x, y;
    minj = n+10, maxj = 0;
    rep(i, 1, n) toa[i] = i+1, tob[i] = i-1;
    rep(i, 1, m){
        std::cin >> x >> y;
        if(x < y) maxj = std::max(maxj, y);
        else minj = std::min(minj, y);
        toa[x] = std::min(toa[x], y);
        tob[x] = std::max(tob[x], y);
        //保存 A,B 在 i 点最小/最大能到哪
        //minj/maxj是 A,B 全局最远点
    }
    std::cin >> q;
}
void Solve(){}
void Answer(){
    int a, b, c, d;
    while(q--){
        std::cin >> a >> b >> c >> d;
        bool res = Judge(a, b, c, d);
        if(res) std::cout << "YES\n";
        else std::cout << "NO\n";
    }
}
inline bool Judge(int a, int b, int c, int d){
    while(1){//这就是暴力。
        int at = a, bt = b;
        int resa = a, resb = b;
        if(a<=minj && b>=maxj) break;//优化，这里不可能再往两边跳了，退出
        //找 A B 的最远位置，注意此时不能用对方脚下的跳板
        rep(i, at, bt-1)
            resa = std::min(resa, toa[i]);
        rep(i, at+1, bt)
            resb = std::max(resb, tob[i]);
        // std::cout << a << " -> " << resa << ", " << b << " -> " << resb << "\n";
        if(resa>=a && resb<=b) break;//这里找不到更大的区间了，退出
        a = resa, b = resb;
    }
    if(a <= c && d <= b) return 1;//于是往回走，是否能走到终点
    else return 0;
}
```
:::
::::
### ST 表解法
剧透一下，我们一共要建三次 ST 表：
1. 第一次：基于原始跳板，求 Alice 和 Bob 在区间内能跳到的最远位置。
2. 第二次：基于跳板数组，求 Alice 和 Bob 为了到达某个位置，至少需要走到哪里（“拐点”）。
3. 第三次：基于“拐点”的限制，求在 Bob 最终停在 $r$ 时，Alice 最左能到哪里（以及对称版本），从而解决“两人不能交叉”的问题。

这个暴力扩展区间的思路肯定是对的，我们看看有什么方法加速，就比如……能不能把一个 $n$ 的因子优化成 $\log n$？  
#### 第一次求 ST 表
注意到~~作者很久没写 ST 表了~~跳板是不会被修改的，所以我们可以用处理“静态数据”的 ST 表加速。建表 $\operatorname{O}(n\log n)$，查询 $\operatorname{O}(1)$。  
以 Alice 为例，考虑用 ST 表查询 Alice 在位置 $[l,r]$ 最小能到达的位置；Bob 的 ST 表同理。由于本质上是查找区间的最值，因此确实可以用 ST 表处理。  
于是，对于每次查询 $a,b,c,d$，Alice 能用 $[a,b-1]$ 的跳板，求出跳跃的最小距离即可。这样一次查询就把 $\operatorname{O}(n)$ 优化成 $\operatorname{O}(1)$。查询的复杂度 $\operatorname{O}(nq)$，还是不够。  
:::success[更新 jump]
```cpp
void Input(){
    std::cin >> n >> m;
    int x, y;
    rep(i, 1, m){
        std::cin >> x >> y;
        jumpA[x] = std::min(jumpA[x], y),
        jumpB[x] = std::max(jumpB[x], y);
    }
}
void Solve(){
    Alice.Init(jumpA), Bob.Init(jumpB);
    //Alice, Bob 是关于他俩的 ST 表，这里仅仅展示核心部分，具体实现看后文
    //......
}
```
:::

#### 第二次求 ST 表
观察每次扩展的过程，我们发现：
- 对于 Alice，由于每次扩展区间时 Bob 都在往右走，所以 Alice 能用的跳板越来越多，就可以往左走的更多。
- 对于 Bob，同理，随着 Alice 往左“解锁了”更多的跳板，往右走的位置就可能越远。

换句话说：令函数 $F(p)$ 表示 Alice 在位置 $p$，此时 Bob 往右走的最远的点是哪里。如此一来，$F(p)$ 肯定是一个单调的函数。同理，令 $G(p)$ 表示 Bob 在 $p$ 时，Alice 最左能到哪里，这个 $G(p)$ 也是单调的。  
定义数组 $limitA_{i}$ 表示 Alice 从 $i$ 出发，往右走到哪里，才能找到一个跳板，让 Alice 跳到 $i$ 左边（这里存储的是满足条件的最小值）。我们把这种点叫做“拐点”，因为 Alice 要走到这里“拐一下”才能到 $i$ 左侧。同理，$limitB_{i}$ 表示 Bob 从 $i$ 往左到哪里能“拐到”$i$ 右边，选满足条件的最大值。  
依旧以 Alice 为例，求 $limitA_{i}$，要看 $[i,n]$ 的所有点（因为是往右走找跳板嘛），找到**第一个**跳板终点 $\lt i$ 的点。根据前面得到的 $F(p)$ 是单调函数，我们二分找到这个“第一点”，然后存进去。  
Bob 同理，不过要注意二分的方向（也就是在哪里写 `r = mid + 1`）。
:::success[更新 limit]
```cpp
void Solve(){
    //......
    /**
     * A: When Alice in l, she can go right to A_l, then she can get left than l
     * B: the same
     * Use Binary Search to get each pos's "inflection point"
     */
    rep(i, 1, n){
        limitA[i] = FindSmall(i, n+1, [i](int x){
            return Alice.Query(i, x) < i;
        });//找最小的、满足条件的那个值
        limitB[i] = FindLarge(0, i, [i](int x){
            return Bob.Query(x, i) > i;
        });//同理，往大了找（最大值）
    }
    Alice.Init(limitB), Bob.Init(limitA);
    //可以覆盖，我们不太需要原来 jump 的 ST 表了
    //......
}
//binary search
inline int FindSmall(int l, int r, std::function<bool(int)>Chk){//最后一个参数是“传入一个函数类型的参数”，可以在内部直接调用
    int mid, res = r;
    while(l <= r){
        mid = l+r >> 1;
        if(Chk(mid)) res = mid, r = mid - 1;
        else l = mid + 1;
    }
    return res;
}
inline int FindLarge(int l, int r, std::function<bool(int)>Chk){
    int mid, res = l;
    while(l <= r){
        mid = l+r >> 1;
        if(Chk(mid)) res = mid, l = mid + 1;
        else r = mid - 1;
    }
    return res;
}
```
:::

#### 第三次求 ST 表
然而，到这一步我们没有把“两个人不能交叉”（Bob 不能跑到 Alice 左边）写进代码里。我们只考虑了“一个人能往两端的方向走，至少和必须去哪里”，没有考虑“这个位置能不能走到，由于另一人的阻挡”。  
因此，第三次求 ST 表正是为了解决这个！  
我们再次定义，$lft_{r}$ 表示 **Bob** **最终**在位置 $\bm{r}$ 的时候，Alice 最左能走到哪。  
假设 $lft_{r}=L$，也就是说，当 Bob **最终停在了 $\bm{r}$**，Alice 走到 $L$ 就不能往左走了。  
所以，我们不能让 Bob 继续往右！  
由于 Bob 走到 $limitB_{r}$ 就肯定能接着往右了，而我们的 $r$ 是 Bob 停下的地方，于是就不能让 Bob 走到这里。于是：$\bm{L \ge limitB_{r}}$。  
同理，Alice 到达 $lft_{r}$ 之后也不能继续往左了，所以就要 $[L,r-1]$ 里的所有位置 $k$，都满足 $\bm{limitA_{k}\ge r}$。这样 Alice 就不能往左了，也就确定了 $L$ 确实是限制之下的最左点。  
综合一下，我们要找到的 $L$，必须满足以下条件：
1. $L\in [limitB_{r},r]$，这是需要查找的范围（来自 Bob 的限制）。
2. $\forall k \in [L,r-1],limitA_{k} \ge r$，这是来自 Alice 的限制。
3. 在所有满足条件的 $L$ 中，找到最小的那个。

第二条，由于是“任意的”，所以只要最小的 $\ge r$，那么所有值就都能 $\ge r$。巧了，我们用 ST 表维护的，正好是 $limitA_{[L,r-1]}$ 的最小值！  
第三条，跑一遍二分就成，因为答案是单调的：
- 如果 $L$ 合法，$L+1$ 就一定合法，毕竟 $L$ 到 $r-1$ 的数都满足了，$L+1$ 为什么不满足呢？
- 如果 $L$ 不合法，$L-1$ 也一定不合法。

所以再来一个 $\log n$ 就能过查询了。  
Bob 同理（~~我真的不想再讲一遍了呜呜呜~~），不过以依旧注意，方向是相反的。代码里这个东西叫 $rgt_{l}$。
:::success[第三次求 ST 表]
```cpp
void Solve(){
    //......
    /**
     * A: when Alice in l, Bob can go A_l
     * B: the same
     * Still binary
     */
    rep(i, 1, n){
        lft[i] = FindSmall(limitB[i], i, [i](int x){
            return Bob.Query(limitB[i], x) >= i;
        });//照抄条件
        rgt[i] = FindLarge(i, limitA[i], [i](int x){
            return Alice.Query(x, limitA[i]) <= i;
        });
    }
    Alice.Init(lft), Bob.Init(rgt);
}
```
:::
#### 使用这些 ST 表：询问的实现
于是，对于每次查询，找到最终的 $lft_{R}=L, rgt_{L}=R$，这样的一对 $L,R$，且这对是从起点 $a,b$ 推过来的。以 $L$ 为例（$L$ 是 Alice 最后到达的点），$L$ 要满足这些条件：
1. $L\le a$，我们找的是最左边嘛。
2. $\exists x \in [L,a], rgt_{x} \ge b$，这样 Bob 就至少能到 $b$，满足题目的“Bob 起点在 $b$”。

这里有一个性质：$rgt_{x}$ 是单调的！  
因为，当 $x$ 增大时，Bob 就不可能来到更右边的地方（Alice 往右，可能会“锁上”更多的跳板，而 Bob 本来可以用它们再往右一点的）。所以，这里的第二条可以改写成 $rgt_{L}\ge b$（存在值，大于等于 $b$，所以找到最大的那个，它大于等于 $b$ 了就一定满足条件）。  
于是我们找 $[1,a]$ 的值里，满足条件的**最大** $\bm{L}$。而且，我们存储的确实是 $rgt$ 的最大值，这挺好，直接用就成。  
等会儿，怎么成**最大的**了？  
这样思考：
- 如果 $L$ 再大一些，会让 $rgt_{L}\lt b$，这不满足 Bob 的要求；
- 如果 $L$ 再小一些，虽然 Bob 确实能动了，但是 Alice 不一定能到这啊！况且，我们的 $L$ 已经是“Alice 走到的**最小**值”，是她一定能到的点，不能再往小了推。
- 事实上，这里的 $L$ 就是**恰好**的“Alice 移动边界”——大了 Bob 走不动，小了 Alice 走不到。只是说，求这个**恰好**需要用“往大了找”的**最大值**求法（因为，那些比 $L$ 小的值“看起来”也是满足条件的）。

由于我们把“对方”的限制包括在了 $lft,rgt$ 数组里，于是可以分开写判断。只要记得 Bob 和 Alice 的全是相反的就够了！  
:::success[Query 的实现]
```cpp
//check each query
inline bool Check(int stA, int stB, int edA, int edB){
    int l = FindLarge(1, stA, [=](int x){
        return Bob.Query(x, stA) >= stB;
    });//依旧抄条件。。
    int r = FindSmall(stB, n, [=](int x){
        return Alice.Query(stB, x) <= stA;
    });
    //l, r 分别是Alice，Bob 最远能走到的地方
    return l <= edA && r >= edB;
}
```
:::
## 代码
想必各位看我这一片一片的代码块也很难受吧……这题三个 ST 表确实很绕，写起来倒没有很复杂就是了，不过每个判断条件一定要搞清楚！
### 复杂度分析
::cute-table{tuack}
|代码任务|复杂度|备注|
|:-:|:-:|:-:|
|预处理|$\operatorname{O}(N)$|预处理 $\log_{2}{n}$ 的值，我选择直接算到最大值 $N=2\times10^{5}$。|
|输入|$\operatorname{O}(n+m)$|就是输入。询问的输入在后头。|
|预处理 ST 表|$\operatorname{O}(\bm{6}n\log n)$|$3$ 次 ST 表，每次 $2$ 个人（常数因子应该不写的，这里是强调一下）。|
|输出|$\operatorname{O}(q\log n)$|有 $q$ 组询问，每一次可以 $\operatorname{O}(\log n)$ 得到 Alice 和 Bob 两个人的信息。|
|总复杂度|$\operatorname{O}((n+q)\log n+m)$|<|

因此 ST 表解法可以通过此题。
### Talk is cheap, show me the code!
:::success[AC Code]
这里使用 $0$ 和 $n+1$ 作为“无解”的哨兵值。
```cpp
//Someone tell Vedal there is a problem with my AI.
#include<iostream>
#include<cstdio>
#include<algorithm>
#include<functional>
// #define int long long
#define rep(v, s, e) for(int v=(s);v<=(e);v++)
#define dec(v, e, s) for(int v=(e);v>=(s);v--)
const int MAXN = 2e5, MAXQ = 5e5, MAXLOG = 25, INF = 1e9+987;
template<typename T>
struct ST{
    ST(std::function<T(T, T)>F);
    T val[MAXN+5][MAXLOG+5];
    std::function<T(T, T)>Func;
    inline void Init(T a[]);
    inline T Query(int ql, int qr);
};
template<typename T>
inline T Max(T x, T y);
template<typename T>
inline T Min(T x, T y);

int log2[MAXN+5];
int n, m, q;
int jumpA[MAXN+5], jumpB[MAXN+5];

ST<int>Alice([](int x, int y){
    return Min<int>(x, y);
});
ST<int>Bob([](int x, int y){
    return Max<int>(x, y);
});

int limitA[MAXN+5], limitB[MAXN+5];
int lft[MAXN+5], rgt[MAXN+5];

inline int FindSmall(int l ,int r, std::function<bool(int)>Chk);
inline int FindLarge(int l ,int r, std::function<bool(int)>Chk);
inline bool Check(int stA, int stB, int edA, int edB);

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
    //std::cin >> T;
    while(T--){
        PreSolve();
        Input();
        Solve();
        Answer();
    }
}
void PreSolve(){
    rep(i, 1, MAXN) jumpA[i] = jumpB[i] = i;
    log2[1] = 0;
    rep(i, 2, MAXN) log2[i] = log2[i>>1] + 1;
}
void Input(){
    std::cin >> n >> m;
    int x, y;
    rep(i, 1, m){
        std::cin >> x >> y;
        jumpA[x] = std::min(jumpA[x], y),
        jumpB[x] = std::max(jumpB[x], y);
    }
    std::cin >> q;
}
void Solve(){
    //A(l, r): the min pos that Alice can jump to, st from l to r
    //B(l, r): the max pos that Bob can jump to, st from l to r
    Alice.Init(jumpA), Bob.Init(jumpB);
    /**
     * A: When Alice in l, she can go right to A_l, then she can get left than l
     * B: the same
     * Use Binary Search to get each pos's "inflection point"
     */
    rep(i, 1, n){
        limitA[i] = FindSmall(i, n+1, [i](int x){
            return Alice.Query(i, x) < i;
        });
        limitB[i] = FindLarge(0, i, [i](int x){
            return Bob.Query(x, i) > i;
        });
    }
    Alice.Init(limitB), Bob.Init(limitA);
    /**
     * A: when Alice in l, Bob can go A_l
     * B: the same
     * Still binary
     */
    rep(i, 1, n){
        lft[i] = FindSmall(limitB[i], i, [i](int x){
            return Bob.Query(limitB[i], x) >= i;
        });
        rgt[i] = FindLarge(i, limitA[i], [i](int x){
            return Alice.Query(x, limitA[i]) <= i;
        });
    }
    Alice.Init(lft), Bob.Init(rgt);
}
void Answer(){
    int a, b, c, d;
    while(q--){
        std::cin >> a >> b >> c >> d;
        std::cout << (Check(a, b, c, d) ? "YES" : "NO") << "\n";
    }
}
//ST
template<typename T>
ST<T>::ST(std::function<T(T, T)>F): Func{F} {}
template<typename T>
inline void ST<T>::Init(T a[]){
    rep(i, 0, n+1) val[i][0] = a[i];
    rep(i, 1, MAXLOG) rep(j, 0, n + 2 - (1 << i))
        val[j][i] = Func(val[j][i-1], val[j + (1 << i-1)][i-1]);
}
template<typename T>
inline T ST<T>::Query(int ql ,int qr){
    //按理说这里要判断 qr<ql 的越界，但我们自己使用时不会出现这种情况，可以省略（其他题目就不一定了）。
    int len = log2[qr - ql + 1];
    return Func(val[ql][len], val[qr + 1 - (1 << len)][len]);
}
//min and max
template<typename T>
inline T Min(T x, T y){
    return x < y ? x : y;
}
template<typename T>
inline T Max(T x, T y){
    return x < y ? y : x;
}
//binary search
inline int FindSmall(int l, int r, std::function<bool(int)>Chk){
    int mid, res = r;
    while(l <= r){
        mid = l+r >> 1;
        if(Chk(mid)) res = mid, r = mid - 1;
        else l = mid + 1;
    }
    return res;
}
inline int FindLarge(int l, int r, std::function<bool(int)>Chk){
    int mid, res = l;
    while(l <= r){
        mid = l+r >> 1;
        if(Chk(mid)) res = mid, l = mid + 1;
        else r = mid - 1;
    }
    return res;
}
//check each query
inline bool Check(int stA, int stB, int edA, int edB){
    int l = FindLarge(1, stA, [=](int x){
        return Bob.Query(x, stA) >= stB;
    });
    int r = FindSmall(stB, n, [=](int x){
        return Alice.Query(stB, x) <= stA;
    });
    return l <= edA && r >= edB;
}
```
:::
