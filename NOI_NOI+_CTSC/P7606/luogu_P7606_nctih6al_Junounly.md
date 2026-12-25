UPD: 重写了题解，补充了证明。

UPD2：背景链接有更改。

背景知识请先阅读 https://www.luogu.com.cn/article/8oun97b1

---

> 初始有两个变量 $L=G=0$。有一个蜂窝状网格，从原点出发，一共要走 $n$ 步，每步可以从 $6$ 个方向中任选一个，并朝该方向走 $1$ 单位长度，假设第 $i$ 步选择了第 $j$ 个方向，$L$ 和 $G$ 分别会变成 $(L+a_{i,2j-1}) \bmod p$ 和 $(G+a_{i,2j}) \bmod p$，问走 $n$ 步后回到原点，且此时 $L=L^{\ast},G=G^{\ast}$ 的可行性。
>
> $1 \le n,p \le 100$。

发现蜂窝状网格性质不太好，而网格的形状不影响最终答案，所以进行变换，表示为直角三角形网格，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/28tr35ly.png)

注意到 $p$ 很小，考虑设计一个暴力 $\text{DP}$，设 $f_{i,l,g,j,k} = 0/1$ 表示走到第 $i$ 步，坐标为 $(j,k)$，此时 $L=l , G=g$ 的可行性。

则转移式为：

$$f_{i,l,g,j,k} = \bigvee \limits_{p=1}^{6} f_{i-1,(l-a_{i,2p-1}+p)\bmod p,(g-a_{i,2p}+p)\bmod p,j+dx_p,k+dy_p}$$

其中 $dx=\{0,1,1,0,-1,-1\},dy=\{-1,0,1,1,0,-1\}$，分别表示对应方向 $\text{x}$ 坐标与 $\text{y}$ 坐标的增量。为避免越界，全部坐标都要加上一个偏移量。

考虑优化空间，第一维可以用滚动数组去掉。

注意到转移方式是整体可行性平移，然后合并，所以可以用 $\text{bitset}$ 优化。

此时的时间复杂度为 $\Theta(\frac{n^3 p^2}{\omega})$，空间复杂度为 $\Theta(\frac{n^2 p^2}{\omega})$。

注意到，我们最终的答案只与加和有关，与顺序无关，可以任意乱序。

于是就可以转化为一个随机游走模型，考虑将序列 $a$ 随机打乱，我们断言这样答案路径中距离原点最远的 $j,k$ 大概率不会很大。

接下来给出对于 $j,k$ 取值范围的分析。

考虑 $\text{x}$ 坐标 $j$，最劣情况下，会有 $n$ 步对 $\text{x}$ 坐标产生改动。

每一个坐标被改动的概率是相同的，考虑去掉改动为 $0$ 的位置，剩下有 $i$ 个位置，就是值为 $-1$ 或 $1$ 的二项分布。

事实上，事件 $\{$所有随机变量取值为 $-1$ 或 $1$，且和为 $j\}$ 等价于事件 $\{$所有随机变量取值为 $0$ 或 $1$，且和为 $\frac{i+j}{2}\}$。

这样我们就把问题转化为了若干次的 $\text{Bernoulli}$ 分布。记随机变量 $X$ 反映 $\frac{i+j}{2}$ 的取值，且 $X$ 的期望值为 $\mu=iP$，其中 $P$ 为单个随机变量取 $1$ 的概率，为 $\frac{1}{2}$。

$X$ 出现频率较高的范围是一段连续区间，不妨设这一段区间为 $\big[(1-B_1)\mu,(1+B_2)\mu\big]$，且 $B_1,B_2>0$，令算法成功概率为 $1-\varepsilon$。

代入 $\text{Multiplicative Chernoff Bound}$ 可以得到：

$$\textbf{Pr}\big(X \ge (1+B_2) \mu \big) \le e^{-\frac{B_2^2 \mu}{B_2+2}} \le \varepsilon$$

$$\textbf{Pr}\big(X \le (1-B_1) \mu \big) \le e^{-\frac{B_1^2 \mu}{2}} \le \varepsilon$$

不等式两边同时取对数的相反数：

$$\frac{B_2^2 \mu}{B_2+2} \ge \ln \varepsilon^{-1}$$

$$\frac{B_1^2 \mu}{2} \ge \ln \varepsilon^{-1}$$

解二次不等式组得：

$$B_2 \ge \frac{\ln \varepsilon^{-1} + \sqrt{\ln^2 \varepsilon^{-1}-8\mu \ln \varepsilon^{-1}}}{2\mu}$$

$$B_1 \ge \sqrt{\frac{2\ln \varepsilon^{-1}}{\mu}}$$

舍去常数，由于 $0 \le \mu \le i$，所以可以视为 $n,\mu$ 同阶，且 $\ln \varepsilon^{-1}$ 相对于 $n$ 是小量，所以：

$$B_1,B_2 \ge \sqrt{\frac{\ln \varepsilon^{-1}}{n}}$$

取等号时最优，得到满足条件的区间为 $X \in \big[\mu - \sqrt{n \ln \varepsilon^{-1}},\mu + \sqrt{n \ln \varepsilon^{-1}}\big]$，代入 $j=2X-i$，舍弃常数，得：

算法成功概率为 $1-\varepsilon$ 时，

$$-\sqrt{n \ln \varepsilon^{-1}} \le j \le \sqrt{n \ln \varepsilon^{-1}}$$

同时考虑 $\text{y}$ 坐标 $k$ ，即算法成功概率为 $(1-\varepsilon)^2$ 时，

$$-\sqrt{n \ln \varepsilon^{-1}} \le j,k \le \sqrt{n \ln \varepsilon^{-1}}$$

最终的时间复杂度为 $\Theta(\frac{n^2 p^2 \ln \varepsilon^{-1}}{\omega})$，空间复杂度为 $\Theta(\frac{n p^2 \ln \varepsilon^{-1}}{\omega})$。

这题轻微卡常，所以要加取模优化，实际可以取 $j,k$ 的范围为 $[-20,20]$，经测试，正确率非常高。

核心代码：

```c++
constexpr int N=105,M=42,B=20;
namespace Junounly
{
    int n,mod,L,G,a[N][15];
    random_device rd;
    mt19937 rnd(rd());
    bitset<M> f[2][N][N][M];
    #define T(x,y) ((x)>=y?(x)-(y):(x)-(y)+mod)
    void main()
    {
        scanf("%d%d",&n,&mod);
        for(int i=1;i<=n;i++)
            for(int j=1;j<=12;j++) scanf("%d",&a[i][j]);
        scanf("%d%d",&L,&G);
        shuffle(a+1,a+n+1,rnd);
        f[0][0][0][B][B]=1;
        for(int i=1;i<=n;i++)
            for(int l=0;l<mod;l++)
                for(int g=0;g<mod;g++)
                    for(int j=0;j<=B<<1;j++)
                    {
                        f[i&1][l][g][j].reset();
                        f[i&1][l][g][j]|=f[~i&1][T(l,a[i][1])][T(g,a[i][2])][j]<<1;
                        f[i&1][l][g][j]|=f[~i&1][T(l,a[i][3])][T(g,a[i][4])][j+1];
                        f[i&1][l][g][j]|=f[~i&1][T(l,a[i][5])][T(g,a[i][6])][j+1]>>1;
                        f[i&1][l][g][j]|=f[~i&1][T(l,a[i][7])][T(g,a[i][8])][j]>>1;
                        if(j) f[i&1][l][g][j]|=f[~i&1][T(l,a[i][9])][T(g,a[i][10])][j-1];
                        if(j) f[i&1][l][g][j]|=f[~i&1][T(l,a[i][11])][T(g,a[i][12])][j-1]<<1;
                    }
        printf(f[n&1][L][G][B][B]?"Chaotic Evil\n":"Not a true problem setter\n");
    }
}
```
