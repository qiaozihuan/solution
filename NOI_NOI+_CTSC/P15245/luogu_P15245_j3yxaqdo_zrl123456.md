:::::info[闲话]
如何写出没有 bug 的证明是值得研究的，不然你就会变成[这个样子](https://www.luogu.com.cn/discuss/1249768)。  
所以这篇题解证明会很严谨（可能会略显繁琐）。  
:::::
:::::info[题目基本信息]
考察：数学（省选/NOI-）。  

题目简介：  
本题为函数式交互题，也就是说你可以忽略输入输出耗费的时间。  
$t$ 组数据，每组数据给定 $x,y$，求问你可以通过最少多少次下面四种操作将这两个数变成相等的？  
- $x\leftarrow x+1$
- $y\leftarrow y+1$
- $x\leftarrow 2x$
- $y\leftarrow 2y$

数据范围：  
- $1\le t\le 5\times 10^7$
- $1\le x<y\le 10^{18}$

时空限制：
- 时间限制：1.2s。
- 空间限制：1GB。
:::::
你优先考虑哪些操作序列是一定不优的，首先一个显然的性质就是 $x$ 和 $y$ 的最后一步操作一定不相同（我们简称性质一），然后另一个也比较显然的观察就是对于 $x$ 和 $y$，它们进行一个乘二操作后不能在出现两次连续的加一操作，否则它们在上一次乘二前合并成一个加一操作（我们简称性质二），但是这两个性质看上去还是不够强，我们连 $x$ 和 $y$ 在操作过程中的大小的上界都分析不出来，考虑继续分析。

考虑性质二，我们联想到经典题目（即本题题目背景提到的题目：一个数 $x$ 初始为 $1$，通过乘二和加一操作和 $y$ 相等的最少操作次数），在这个题目中我们通过 $x$ 的奇偶性就能得出 $x$ 上一步的操作是什么，在本题也有类似的结论：对于 $x$ 和 $y$，在它们进行完第一次乘二操作后，上一步操作能通过 $x$ 和 $y$ 的奇偶性唯一确定，反过来也成立（我们简称性质二推论）。 

这时我们有了三个性质，继续考虑哪些操作序列是不优的，从两个数的操作序列末尾考虑，相同可通过性质一消去，不同在两数均被进行过乘二操作时由于性质二推论可推出奇偶性不同，与最终两数相同矛盾，所以我们能得出性质三：最多有一个数被进行了乘二操作。  

我们继续考虑这个数是 $x$ 还是 $y$，感性理解会是 $x$，实际证明容易发现如果这个数是 $y$，那么一开始的操作数还只是 $y-x$，那么操作一次后操作次数就变成了 $2y-x+1$，更大了，肯定不优，所以我们得到性质三推论一：我们不会对 $y$ 进行乘二操作。  

对 $y$ 的加一操作是无法避免的，比如 $x=1$ 和 $y=7$，那么我们转而研究 $x$ 乘二操作的次数。  
直观上我们会觉得乘二后离 $y$ 越近越好，也就是会进行乘二操作 $\displaystyle\log_2\left(\frac y x\right)\pm\Theta(1)$ 次，至于考虑实际上证明和 $\Theta(1)$ 常数会取多少我们需要先列出操作次数关于乘二的次数的关系式再作讨论。  
设乘二的次数为 $k$，那么 $x$ 乘二 $k$ 次后变成了 $2^kx$，这时我们列关系式需要根据 $2^kx$ 和 $y$ 的大小关系分类讨论：  
- $2^kx\ge y$：  
  这时我们不断地对 $y$ 加一，那么最终的操作次数就为：
  $$k+2^kx-y$$
  容易发现这个式子随 $k$ 单增，所以 $k$ 要尽可能小。  
  这一部分容易 $\Theta(1)$ 计算。

- $2^kx<y$：  
  这时我们设最终我们对 $y$ 进行了 $i$ 次加一操作，至于 $i$ 的取值我们还是在推出关系式后再决定。  
  这时我们还需要给 $x$ 补 $y+i-2^kx$，该值设为 $d$，依旧考虑 $d$ 的二进制位，高于第 $k$ 位（包含它本身，位数编号从 $0$ 开始）的部分我们只能在所有乘二前暴力加一，剩余的二进制位我们可以在适当的乘二操作后进行加一操作，那么我们得到关系式：
  $$k+i+\left\lfloor\frac{d}{2^k}\right\rfloor+\text{popcount}(d\bmod 2^k)$$
  这时我们枚举 $i,k$（$k$ 天然就是 $\Theta(\log V)$ 级别，而 $i$ 对于同一个 $k$ 只有 $\text{popcount}$ 那一项可能减小，而只有 $\log V$ 的势能，所以 $i$ 也是 $\log V$ 级别），就能得到 $\Theta(t\log^2 V\log\log V)$ 做法。

  但是别忘了我们的初衷是要证明 $k$ 在满足这个条件下越大关系式越小越好，然后看起来这个东西是随 $k$ 单减（至少单不增）的，考虑证明它。  
  设这个关系式为 $f(k)$，考虑证明 $f(k)\ge f(k+1)$，移项来证明 $f(k)-f(k+1)\ge 0$：
  $$\begin{aligned}\Delta&=f(k)-f(k+1)\\&=\left(k+i+\left\lfloor\frac{y+i-2^kx}{2^k}\right\rfloor+\text{popcount}((y+i-2^kx)\bmod 2^k)\right)-\left(k+1+i+\left\lfloor\frac{y+i-2^{k+1}x}{2^{k+1}}\right\rfloor+\text{popcount}((y+i-2^{k+1}x)\bmod 2^{k+1})\right)\\&=\left(\left\lfloor\frac{y+i-2^kx}{2^k}\right\rfloor-\left\lfloor\frac{y+i-2^{k+1}x}{2^{k+1}}\right\rfloor\right)+(\text{popcount}((y+i-2^kx)\bmod 2^k)-\text{popcount}((y+i-2^{k+1}x)\bmod 2^{k+1}))-1\\&=\left(\left\lfloor\frac{y+i}{2^k}\right\rfloor-\left\lfloor\frac{y+i}{2^{k+1}}\right\rfloor\right)+(\text{popcount}((y+i)\bmod 2^k)-\text{popcount}((y+i)\bmod 2^{k+1}))-1\end{aligned}$$
  设 $p$ 为 $y+i$ 在二进制下第 $k$ 位的值，那么：
  $$\begin{aligned}\Delta&=\left(\left\lfloor\frac{y+i}{2^k}\right\rfloor-\left\lfloor\frac{y+i}{2^{k+1}}\right\rfloor\right)+(\text{popcount}((y+i)\bmod 2^k)-\text{popcount}((y+i)\bmod 2^{k+1}))-1\\&=\left(\left\lfloor\frac{y+i}{2^{k+1}}\right\rfloor+p\right)-p-1\\&=\left\lfloor\frac{y+i}{2^{k+1}}\right\rfloor-1\end{aligned}$$
  由于 $2^{k+1}x<y$，所以 $y+i-2^{k+1}x$ 非负，即 $y+i\ge 2^{k+1}$，所以 $\Delta$ 非负。  
  证毕。

  然后我们省去了枚举 $k$ 的部分，时间复杂度变成 $\Theta(t\log V\log\log V)$。

  依旧不够快，考虑继续优化枚举 $i$ 的部分，由于枚举 $i$ 时我们希望的是令 $\text{popcount}$ 那一项减少，所以我们每次要加上一个 $\text{lowbit}$，时间复杂度变成 $\Theta(t\log^2\log V)$。

  你注意到我们还有一个 `init` 函数没用呢，考虑这个有啥用。  
  你考虑在整个加 $\text{lowbit}$ 的过程中，$y+i$ 的高位基本上不会变，毕竟你在 $i$ 超过 $\log V$ 的时候肯定是不优的，所以我们不妨只考虑低六位，在预处理时我们枚举低六位可能是什么然后不断加 $\text{lowbit}$ 直到低六位溢出导致低六位变成 $0$ 了，容易发现这时再加就不会更优了，那么在询问时我们保留后六位并调用预处理得到的值即可。

这样我们就做完了。  
时间复杂度为 $\Theta(t\log\log V+\log V\log\log V\log\log\log V)$，空间复杂度为 $\Theta(\log V)$。  

[code](https://www.luogu.com.cn/paste/bjlu5wzg)
