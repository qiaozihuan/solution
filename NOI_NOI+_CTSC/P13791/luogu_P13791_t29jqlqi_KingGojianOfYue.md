前言：在赛前上午发现这个题可能可以三分，但当时证不出来且没时间了。

**注：本篇题解仅证明三分做法的正确性，若有不严谨的地方，请指出。**

经过化简，我们其实再求：设 $m=n+1$，已知 $x$ 为 $1$ 到 $m$ 之间的正整数，求函数 $f(x)=\frac{w}{2}\left[m(m-2\lfloor\frac{m}{x}\rfloor-1)+x\lfloor\frac{m}{x}\rfloor(\lfloor\frac{m}{x}\rfloor+1)\right]-(x-1)(m-1)^2$ 的最大值。

整理可得：$f(x)=(m-1)^2\left[\frac{w}{2(m-1)^2}\lfloor\frac{m}{x}\rfloor(x\lfloor\frac{m}{x}\rfloor+x-2m)-x\right]+\frac{m(m-1)w}{2}+(m-1)^2$。

设 $k=\frac{w}{2(m-1)^2}$，$g(x)=k\lfloor\frac{m}{x}\rfloor(x\lfloor\frac{m}{x}\rfloor+x-2m)-x$。

证明 $f(x)$ 可三分，也就是证明 $g(x)$ 可三分，即证明 $g(x)$ 单调或单峰（理论上讲不能算作单峰，也可能是函数随 $x$ 递增先增再不变再递减，我们在这里也把这种情况也成为单峰，因为这种情况也可以三分）。

我们先把函数的定义域扩展到 $(0,+\infty)$。判断该函数是否在 $(0,+\infty)$ 连续，根据连续的定义，剩下的就只需证明是否任意 $x\in(0,+\infty)$ 均满足 $\lim_{\Delta x\to0}g(x+\Delta x)=g(x)$ 。

若 $m$ 不能被 $x$ 整除，$\lim_{\Delta x\to0}\lfloor\frac{m}{x+\Delta x}\rfloor=\lfloor\frac{m}{x}\rfloor$，则 $\lim_{\Delta x\to0}g(x+\Delta x)=g(x)$。

若 $m$ 能被 $x$ 整除，$\lim_{\Delta x\to0^+}\lfloor\frac{m}{x+\Delta x}\rfloor=\lfloor\frac{m}{x}\rfloor-1=\frac{m}{x}-1$，则 $\lim_{\Delta x\to0^+}g(x+\Delta x)=k(\lfloor\frac{m}{x}\rfloor-1)\left[x(\lfloor\frac{m}{x}\rfloor-1)+x-2m\right]-x=km-\frac{km^2}{x}-x=g(x)$。

综上，$g(x)$ 在 $(0,+\infty)$ 处连续。

设 $s=\lfloor\frac{m}{x}\rfloor$，则 $g(x)=\left[ks(s+1)-1\right]x-2mks$。$s$ 随 $x$ 递增而递减。所以 $ks(s+1)-1$ 随 $x$ 增加而递减至 $-1$。

又因为 $g(x)$ 在 $(0,+\infty)$ 处连续，所以函数 $g(x)$ 在 $(0,+\infty)$ 处单调或单峰，所以函数 $f(x)$（$x$ 为 $1$ 到 $m$ 之间的正整数）可三分。
