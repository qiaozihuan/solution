**还能优化？？？**

已经有 $9.5n$ 的做法，严格小于现有算法。

:::info[操作数省流]{open}
::cute-table
| 范围 | 操作数 |
|:-:|:-:|
| $n=2$ | $4$ |
| $n=3$ | $10$ |
| $n=4$ | $16$ |
| $n=5$ | $23$ |
| $5 < n$ | $10n - 22$ |
| $5 \le n$ | $\lfloor9.5n\rfloor - 10$ |
:::

> 感谢 @liangliang517 提供的 $10n - 20$ 的做法带来的启发。
>
> 图片由 AI 生成。

:::info[$n \le 5$]
爆搜。

- $n=2$：$\texttt{DRDD}$。
- $n=3$：$\texttt{DDURDRDLDD}$。
- $n=4$：$\texttt{DRDDDURDDRDLDLDD}$。
- $n=5$：$\texttt{DRRDDURDRDLDULDLDDRRDDD}$。
:::

### 做法 A，$10n - 22$
首先直接向下走 $n - 1$ 步，一定可以卡到左角。

然后通过 $\texttt{URRD}$ 可以向右上走。

走 $n - 2$ 次即可。因为最后会走两步 $\texttt{R}$。

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/6zhx49ip.webp)

此时卡在 $\color{purple}{2}$ 点，原因是有一个 $\texttt{D}$ 可以帮助向下走。

然后向左走，卡到左台阶的右侧或者第 $3$ 列。

然后接下来一直向下即可。

这里的一个 $\texttt{D}$ 是为了防止被左台阶的右侧卡住的，最后一个 $\texttt{D}$ 是因为最后一行无障碍可以直接下。

不过这个方法在 $n=5$ 时有反例：
:::info[反例]
```
       列 1 2 3 4 5
第 1 行   S . . . .
第 2 行   . . . . #
第 3 行   # . . . .
第 4 行   . . # . .
第 5 行   T # . . .
第 6 行   . . . . . 
```
:::
故需要特判。

最终实现：$\texttt{D}^{n-1}(\texttt{URRD})^{n-2}\,\texttt{L}^{n-3}\,\texttt{D}\,(\texttt{LDRD})^{n-3}\,\texttt{D}$

### 做法 B，$\lfloor9.5n\rfloor - 10$
观察做法 A，可以发现：在左侧有向上台阶时，本来应该可以绕到台阶下方就不用使用 $\texttt{LDRD}$ 避障了。

但是如果是一个下坡就没办法知道是否已经离开台阶了。

考虑这样：如果有可以通过 $\texttt{RDDL}$ 绕下来，就说明离开了。

考虑既包含 $\texttt{RDDL}$，又每次向右一格，并且尽量不浪费步数。找到：$\texttt{RDRDDLD}$。

可以发现这个很完美，如果有左角就会卡在左角，否则也一定能绕到台阶下。

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/6ylybi7x.webp)

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/cqqhvedl.webp)

可以发现：这个可以稳定走两个 $\texttt{D}$，所以只要执行 $n \div 2$ 次即可。

不过第一行没有障碍，可以先加一个 $\texttt{D}$。

然后现在可能掉进一个左角。

用 $\texttt{URRD}$ 爬坡即可。

接下来一直 $\texttt{L}$，再 $\texttt{DL}$ 一定可以卡到一个障碍下面。

最后一直向下即可。

最终构造：$\texttt{D}\,(\texttt{RDRDDLD})^{\lfloor n/2\rfloor}\,(\texttt{URRD})^{n-2}\,\texttt{L}^{n-3}\,\texttt{DL}\,\texttt{D}^{n-2}$

---

万一还能优化呢？
