:::info[前置约定]{open}

为了方便，我们设三个字符串分别为 $S1$，$S2$，$S3$，字符串下标从 $1$ 开始。

:::

先建出子序列自动机，然后设 $f_{i ,j ,k}$ 为 $S1_{[i\dots n]}$，$S2_{[j\dots n]}$，$S3_{[k\dots n]}$ 这三个子串中的不同公共子序列个数。

同子序列自动机，我们设 $nxt_{0/1/2 ,i,j}$ 为第 $1/2/3$ 个字符串中，在 $s_{0/1/2,[i+1\dots n]}$ 中下一个字符 $j$ 出现下标的值加一（即右边一个字符。），如果没有则 $nxt_{0/1/2,i,j} = 0$（这边把字符的 ASCII 码减去 $97$ 来压缩空间）。

:::info[子序列自动机部分代码]
```cpp
up (j ,1 ,3) {//枚举字符串编号。
    up (i ,1 ,n) cin >> ch[j][i];
    dn (i ,n ,1) {
        up (k ,0 ,25) nxt[j][i][k] = nxt[j][i + 1][k];//先让每个 nxt[j][i][k] 继承下一个位置，即 nxt[j][i + 1][k]。
        nxt[j][i][ch[j][i] - 'a'] = i + 1;//对于当前位置，ch[j][i] 的出现位置为 i，下一个即为 i + 1。
    }
} 
```
:::

转移的话我们枚举下一个公共字符 $ch$，需要满足 $S1$，$S2$，$S3$ 接下来的位置**都存在至少**一个字符 $ch$，我们贪心选择最接近的字符（所以要用子序列自动机），则一定可以通过 DP 来求解问题。

特别的，我们在建子序列自动机的时候，会存在 $nxt_{0/1/2 ,n ,s_n} = n + 1$，这样答案会多统计一个，所以我们最后在答案处要**减一**。

转移式如下（我们记 $nxt_{0 ,i ,ch}$ 为 $nxt0$，$nxt_{1 ,j ,ch}$ 为 $nxt1$，$nxt_{2 ,k ,ch}$ 为 $nxt2$）：

$$f_{i ,j ,k} = 1 + \sum\limits_{ch = 0}^{25} [nxt0 \neq 0][nxt1\neq 0][nxt2\neq 0]\times f_{nxt0 ,nxt1 ,nxt2}$$

其中包含 $+1$，是因为自己本身也算一个字符串。

然后用记忆化实现即可，时间复杂度为 $\mathcal O(n^3)$，答案即为 $f_{1 ,1 ,1} - 1$。

:::info[记忆化部分代码]
```cpp
inline int devide (int x ,int y ,int z){
  if (f[x][y][z]) return f[x][y][z];//记忆化的体现。
  up (i ,0 ,25) {
    int nxtx = nxt[1][x][i] ,nxty = nxt[2][y][i] ,nxtz = nxt[3][z][i];
    if (!nxtx || !nxty || !nxtz) continue;//都存在即可转移。
    f[x][y][z] += devide (nxtx ,nxty ,nxtz) ,f[x][y][z] %= mod;
  } ++ f[x][y][z];//包括自己本身。
  return f[x][y][z] % mod;
}
```
:::
