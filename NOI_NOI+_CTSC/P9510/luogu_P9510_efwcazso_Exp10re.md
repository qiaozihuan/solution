有趣数学推导题。

## 解题思路

先把要算的结果拆开：

$$Ans=\sum_{i=1}^n\operatorname{fib}(i)\cdot(f(i-2)+\operatorname{fib}^2(i)+\operatorname{fib}(i))$$

$$Ans=\sum_{i=1}^n\operatorname{fib}(i)f(i-2)+\operatorname{fib}^3(i)+\operatorname{fib}^2(i)$$

$$Ans=\sum_{i=1}^n\operatorname{fib}(i)f(i-2)+\sum_{i=1}^n\operatorname{fib}^3(i)+\sum_{i=1}^n\operatorname{fib}^2(i)$$

$$Ans=\sum_{i=1}^n\operatorname{fib}(i)f(i-2)+\sum_{i=1}^n\operatorname{fib}^3(i)+f(n)$$

显然我们需要先算出 $f(n)$ 的通项公式。

引理：$\displaystyle f(n)=\sum_{i=1}^n\operatorname{fib}^2(i)=\operatorname{fib}(n)\operatorname{fib}(n+1)$

证明：

$$\sum_{i=1}^n\operatorname{fib}^2(i)=\sum_{i=1}^n\operatorname{fib}(i)\cdot(\operatorname{fib}(i+1)-\operatorname{fib}(i-1))$$

$$\sum_{i=1}^n\operatorname{fib}^2(i)=\sum_{i=1}^n(\operatorname{fib}(i)\operatorname{fib}(i+1)-\operatorname{fib}(i)\operatorname{fib}(i-1))$$

显然裂项可得：

$$\sum_{i=1}^n\operatorname{fib}^2(i)=\operatorname{fib}(n)\operatorname{fib}(n+1)-\operatorname{fib}(1)\operatorname{fib}(0)$$

则：

$$\sum_{i=1}^n\operatorname{fib}^2(i)=\operatorname{fib}(n)\operatorname{fib}(n+1)$$

代入 $Ans$ 可得：

$$Ans=\sum_{i=1}^n\operatorname{fib}(i)\operatorname{fib}(i-1)\operatorname{fib}(i-2)+\sum_{i=1}^n\operatorname{fib}^3(i)+\operatorname{fib}(n)\operatorname{fib}(n+1)$$

考虑 $\displaystyle\sum_{i=1}^n\operatorname{fib}(i)\operatorname{fib}(i-1)\operatorname{fib}(i-2)+\sum_{i=1}^n\operatorname{fib}^3(i)$ 怎么拆：

引理：$\displaystyle\operatorname{fib}^2(n)\operatorname{fib}(n-1)=\displaystyle\sum_{i=1}^n\operatorname{fib}(i)\operatorname{fib}(i-1)\operatorname{fib}(i-2)+\sum_{i=1}^{n-1}\operatorname{fib}^3(i)$

证明：

$$\operatorname{fib}^2(n)\operatorname{fib}(n-1)=\operatorname{fib}^2(n-1)\operatorname{fib}(n)+\operatorname{fib}(n)\operatorname{fib}(n-1)\operatorname{fib}(n-2)$$

$$\operatorname{fib}^2(n)\operatorname{fib}(n-1)=\operatorname{fib}^2(n-1)\operatorname{fib}(n-2)+\operatorname{fib}^3(n)+\operatorname{fib}(n-1)\operatorname{fib}(n-1)\operatorname{fib}(n-2)$$

显然可以递归得到：

$$\operatorname{fib}^2(n)\operatorname{fib}(n-1)=\displaystyle\sum_{i=1}^n\operatorname{fib}(i)\operatorname{fib}(i-1)\operatorname{fib}(i-2)+\sum_{i=1}^{n}\operatorname{fib}^3(i-1)$$

$$\operatorname{fib}^2(n)\operatorname{fib}(n-1)=\displaystyle\sum_{i=1}^n\operatorname{fib}(i)\operatorname{fib}(i-1)\operatorname{fib}(i-2)+\sum_{i=1}^{n-1}\operatorname{fib}^3(i)$$

代入 $Ans$ 可得：

$$Ans=\operatorname{fib}^2(n)\operatorname{fib}(n-1)+\operatorname{fib}^3(n)+\operatorname{fib}(n)\operatorname{fib}(n+1)$$

$$Ans=\operatorname{fib}^2(n)\operatorname{fib}(n+1)+\operatorname{fib}(n)\operatorname{fib}(n+1)$$

矩阵乘法即可。

代码太丑，不放了。
