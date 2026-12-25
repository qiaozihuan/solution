感觉自己的思路不如 @hdkk 的，终究是太蒻了，这里我讲下 @hdkk 的思路。

做这道题前可以先去做一下 [P2158 [SDOI2008] 仪仗队](https://www.luogu.com.cn/problem/P2158)，了解欧拉函数，莫比乌斯反演，数论分块，杜教筛等知识，下面就不过多阐述。

## subtask 1：

留给有耐心的人打表的，下面给出表：

$a_1=1$，$a_2=6$，$a_3=15$，$a_4=32$，$a_5=49$，$a_6=86$，$a_7=111$，$a_8=160$。

## subtask 2：

若一条直线经过了点，那它经过的第一个点 $(i,j)$ 必有 $\gcd(i,j)=1$ 并且它经过的点数应该是 $\lfloor \frac{n}{\max(i,j)} \rfloor$ 因为下一个点横坐标增加 $i$，纵坐标增加 $j$。

可以从 $(1,1)$ 到 $(n,n)$ 画一条对角线，左上部分贡献式子为：

$$ \sum\limits_{i=2}^n \sum\limits_{j=1}^{j<i} [\gcd(i,j)=1]\times\lfloor \frac{n}{i} \rfloor^2 $$

$i$ 是纵坐标，$j$ 是横坐标，因为有对角线，所以 $j<i$。

很明显右下和左上对称，贡献相同，所以把上面那个式子乘二加上对角线贡献就是最终答案，对角线上有 $n$ 个点且对角线上所有点在同一条直线，所以对角线贡献为 $n^2$。

最终等于：

$$ n^2+2\times\sum\limits_{i=2}^n \sum\limits_{j=1}^{j<i} [\gcd(i,j)=1]\times\lfloor \frac{n}{i} \rfloor^2 $$

计算这个式子，时间复杂度为 $O(n^2\log n)$。

## subtask 3：

我们可以简化一下求和符号后的式子，得出：

$$ \sum\limits_{i=2}^n \sum\limits_{j=1}^{j<i} [\gcd(i,j)=1]\times\lfloor \frac{n}{i} \rfloor^2=\sum\limits_{i=2}^n\varphi(i)\times\lfloor \frac{n}{i} \rfloor^2 $$

计算这个式子加上预处理欧拉函数，时间复杂度为 $O(n)$。

## subtask 4：

我们继续优化，对 $\lfloor \frac{n}{i} \rfloor^2$ 进行数论分块，设这个块左端为 $l$，右端为 $r$，则这个块的贡献为：

$$ \lfloor \frac{n}{l} \rfloor^2\times\sum\limits_{i=l}^r\varphi(i)$$

设：

$$ f(x)=\sum\limits_{i=1}^x\varphi(i) $$

则贡献为：

$$ \lfloor \frac{n}{l} \rfloor^2\times(f(r)-f(l-1)) $$

用杜教筛求解 $f(x)$，时间复杂度为 $O(n^{\frac{2}{3}})$。

[这里](https://www.luogu.com.cn/paste/rc5p0r55)是所有除打表外部分分的代码。

本题还可以莫比乌斯反演为主求解，只不过写题解的比较懒，就留给你们自己思考。

~~记得要取模~~。
