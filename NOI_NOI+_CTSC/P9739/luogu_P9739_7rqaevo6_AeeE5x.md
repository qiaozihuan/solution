## 前言

根本就没有这样的题。。

## Solution

欧拉示性数是什么东西。

> 欧拉示性数是代数拓扑中的拓扑不变量，由莱昂哈德·欧拉提出，其定义为多面体顶点数减边数加面数的计算结果（公式为 $\chi = V − E + F$）。对于球面同胚的凸多面体如立方体、四面体等，该数值恒为 $2$。
>
> 闭可定向曲面的欧拉示性数可以通过它们的亏格 $g$ 来计算：
> $$\chi = 2 - 2g$$

以上内容摘自百度百科。

---

说人话就是要数这个流形里的洞的数量，可以直接数它的点数 $V$、边数 $E$、面数 $F$，根据上面的公式就能得到它的亏格（洞）数量。

接下来一个一个解决。

### 面数

我们有直走、转向，还有一个特殊的标记操作，那么我们可以尝试模拟 DFS 过程，每次遇到一个新的还没有被标记的面，就打上标记，尝试继续往下走。

至于方向，因为我们没有绝对方向，所以我们可以认定初始状态的方向为 $0$，以初始状态为基准认相对方向，以下我们认为这就是绝对方向。

每左转 $90^\circ$，方向标记加 $1$，下文默认方向自动对 $4$ 取模。

由于这个流形不会有莫比乌斯环这样的东西出现，所以对于一个方格而言，在任意时刻走到它，朝向的四个绝对方向上的方格一定不会变。

---

- 记录进入当前点时的朝向 $\mathrm{fromdir}$ 和父亲方向的朝向 $\mathrm{backdir}$。
- 枚举当前点可以走的三或四个绝对方向 $d\in \{0, 1, 2, 3\}\setminus \{\mathrm{backdir}\}$。
- 转向到**绝对方向** $d$ 并前进一步，检查标记：
    - 若新格上已有标记，则这是一个已经访问过的方格，转向到 $d+2$，前进一步回到当前格子。
    - 若新格上没有标记，则这是一个没有访问过的格子：
         - 在当前格上添加标记，记录一个新的面。
         - 递归 DFS，$\mathrm{fromdir}=d, \mathrm{backdir}=d+2$。
         - 返回后，转向到 $d+2$，前进一步，此时回到出发格。
- 转向到 $\mathrm{fromdir}$，相当于回溯状态，DFS 结束。

我们在过程中记录了面数 $F$。

### 边数

虽然题目里没说，但这道题实际上不会出现下面这种情况（俯视图）：

```text
1 1 1
1 0 1
1 1 0
```

排除这种情况以后，我们能发现对于任意一条边，都有恰好两个面包含它。一个面贡献了四条边，所以 $E = \frac{4F}{2} = 2F$。

### 点数

这是最难的一段。

在边数那一栏排除了这种特殊情况之后，我们可以观察到下面的事实：

- 每个顶点相邻的边数只有 $3,4,5$ 三种可能，下面称其为点的度数。

一个突出去的角的顶点度数是 $3$；平面上或者一条直棱上的顶点度数是 $4$；凹进去的顶点度数是 $5$。

这部分可以自己画图理解。

---

我们记录下来面数那一部分的 DFS 的过程，在这一部分重跑一遍，注意此时所有面都有标记。

照原路走一遍，每次访问到一个新的面时，考虑计算这个面的四个方向上的顶点。

具体地，从当前的面出发，先取消当前面的标记，然后直走一步，之后重复左转、直走的循环，直到走到的面没有标记为止。

此时说明我们绕着这一个顶点走了一圈，走的步数就是这个顶点的度数。

但是这样每个度为 $d$ 的顶点会被计 $d$ 次，所以对于一个度为 $d$ 的点而言，我们贡献 $\frac{1}{d}$ 给全局，这样最终得到的就恰好是点数 $V$。

实现上避免浮点数，整体乘 $60$ 即可。

---

手玩一下能够发现，一次上面的循环过后，我们的绝对方向恰好转了 $90^\circ$，所以我们不需要进行额外的复位，直接进行四次操作，就能找出来四个点的度数，同时自动复位完成。

同时给前面的面数的 DFS 打上补丁：每次转向、直走操作时，记录下来操作次序，让计算点数的时候能直接使用这个操作序列。

具体地，DFS 过程中所有产生的 `K`、`L`、`D` 操作都需要写进去，这里有两种写法：

- 不加入 `X`，但是记录到达每个新的面的时候的操作序列长度，已经执行操作的数量达到的时候就是新的面。
- 加入 `X`，遇到 `X` 就是到达了新的面。

上面两种办法都能区分是不是当前第一次到达某个面。

答案是：

$$
g= \frac{2 - V + F}{2}.
$$

### 其他分析

简单说一下为什么不能出现边数那一块的形态，可以观察到：

- 这样的形态在缺口处的边被四个面共用，公式会失效。
- 顶点的度数在这种极端情况下会变成 $6$。
- 前进一步失去了具体的定义，因为你的下一步有三个面。

---

数面的 DFS 每个面会贡献大约 $12$ 个操作，总计 $12n$；数顶点的时候重走一遍，每个面有四个顶点，计算一个顶点需要 $2d-1$ 次，这个数不超过 $9$，总计 $36n$。

加一块 $12n+12n+36n = 60n$，实际上可能有波动，但还是远远达不到 $100n$ 的要求。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

int F,V;

// cur records the direction now. ABSOLUTE directions.
// 0 -> forward; 1 -> left; 2 -> back; 3 -> right;
int cur=0;

// pt records the modifies of directions' change in history dfs path.
// 1 -> TurnLeft; -1 -> TurnRight; 0 -> GoStraight;
vector<int> pt;
static inline void record(int t){pt.push_back(t);}

static inline bool GoStraight(bool rec=true){cout<<"K"<<endl;if(rec) record(0);char c;cin>>c;return (c=='1');}
static inline void Left(bool rec=true){cout<<"L"<<endl,(cur+=1)%=4;if(rec) record(1);}
static inline void Right(bool rec=true){cout<<"D"<<endl,(cur+=3)%=4;if(rec) record(-1);}
static inline void AddFlag(){cout<<"X"<<endl;}

// turn to the Relative direction. It's the cur's (delta).
static inline void turn_rel(int tg,bool rec=true){
    if(!tg) return;
    if(tg==1) Left(rec);
    else if(tg==2) Left(rec),Left(rec);
    else Right(rec);
}

// turn to the Absolute direction.
static inline void turn_abs(int tg,bool rec=true){turn_rel((tg-cur+4)%4,rec);}

// go straight.
static inline int go(bool rec=true){return GoStraight(rec);}

// arr records the record array's size at the first time that arrived a empty block.
vector<int> arr;

static void dfs(int from_dir,int back_dir){
    for(int d=0;d<4;d++) if(d!=back_dir){
        turn_abs(d);

        int v=go();
        if(!v){
            AddFlag(),F++;
            arr.push_back((int)pt.size());
            dfs(d,(d+2)%4);
            turn_abs((d+2)%4),go();
        }else turn_abs((d+2)%4),go();
    }
    turn_abs(from_dir);
}

static inline void check_V(){
    for(int c=0;c<4;c++){
        int v=go(false),step=1;
        while(v) Left(false),v=go(false),step++;
        V+=60/step;
    }
}

static inline void solve(){
    int p=0,n=(int)pt.size();
    for(int i=0;i<=n;i++){
        while(p<(int)arr.size()&&arr[p]==i) AddFlag(),check_V(),AddFlag(),p++;
        if(i==n) break;

        if(pt[i]==0) GoStraight(false);
        else turn_rel(pt[i],false);
    }
}

int main(){
    // freopen("samples/xxx/xxx.in","r",stdin);
    // freopen("samples/xxx/xxx.out","w",stdout);
    // freopen("xxx.in","r",stdin);
    // freopen("xxx.out","w",stdout);
    cin.tie(0)->sync_with_stdio(false);
    
    arr.push_back(0),AddFlag();
    F=1,dfs(0,-1);

    solve();
    V/=60;

    int g=(2-V+F)/2;
    cout<<"! "<<g<<endl;
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0l/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
