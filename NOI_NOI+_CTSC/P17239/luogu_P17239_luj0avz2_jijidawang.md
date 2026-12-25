考虑
$$\newcommand{\L}{\left}\renewcommand{\R}{\right}\newcommand{\f}[2]{\L\lfloor\dfrac{#1}{#2}\R\rfloor}\L[\f{ax+b}c\le\f{dx+e}f\R]=\L[\dfrac{ax+b}c-1<\dfrac{dx+e}f\R]-\L[\dfrac{ax+b}c-1<\dfrac{dx+e}f<\dfrac{ax+b}c\R]\L[\f{ax+b}c>\f{dx+e}f\R]$$
对于不带整除的限制可以解不等式算出 $x\in[l,r]$，那么困难性在于
$$\newcommand{\L}{\left}\renewcommand{\R}{\right}\newcommand{\f}[2]{\L\lfloor\dfrac{#1}{#2}\R\rfloor}\sum_{x=l}^r\L[\f{ax+b}c>\f{dx+e}f\R]\cdot\f{ax+b}c$$
由于 bound 到的位置一定满足 $\newcommand{\L}{\left}\renewcommand{\R}{\right}\newcommand{\f}[2]{\L\lfloor\dfrac{#1}{#2}\R\rfloor}\f{ax+b}c-\f{dx+e}f\in\{0,1\}$，那么
$$\newcommand{\L}{\left}\renewcommand{\R}{\right}\newcommand{\f}[2]{\L\lfloor\dfrac{#1}{#2}\R\rfloor}\begin{aligned}0&=\left(\f{ax+b}c-\f{dx+e}f\right)\left(\f{ax+b}c-\f{dx+e}f-1\right)\\&=\f{ax+b}c^2-\f{ax+b}c+\f{dx+e}f^2+\f{dx+e}f-2\f{ax+b}c\f{dx+e}f\end{aligned}$$
所以可以转为
$$\newcommand{\L}{\left}\renewcommand{\R}{\right}\newcommand{\f}[2]{\L\lfloor\dfrac{#1}{#2}\R\rfloor}\begin{aligned}&=\sum_{x=l}^r\L(\f{ax+b}c-\f{dx+e}f\R)\f{ax+b}c\\&=\dfrac12\sum_{x=l}^r\left(\f{ax+b}c^2+\f{ax+b}c-\f{dx+e}f^2-\f{dx+e}f\right)\end{aligned}$$
类 欧 即 可
