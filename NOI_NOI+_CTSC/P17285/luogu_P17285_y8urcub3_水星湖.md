显然答案是 $\binom{n}{k}\left[\frac{x^m}{m!}\right]\left(\frac{e^x-e^{-x}}{2}\right)^k\left(\frac{e^x+e^{-x}}{2}\right)^{n-k}$。

只需要求 $\left[\frac{x^m}{m!}\right](e^x-e^{-x})^k(e^x+e^{-x})^{n-k}=\left[\frac{x^m}{m!}\right]e^{-nx}(e^{2x}-1)^k(e^{2x}+1)^{n-k}$。

设 $F(x)=(x-1)^k(x+1)^{n-k}=\sum_{i=0}^n f_ix^i$。

$$\begin{aligned}&\phantom{=}\left[\frac{x^m}{m!}\right]e^{-nx}(e^{2x}-1)^k(e^{2x}+1)^{n-k}\\&=\left[\frac{x^m}{m!}\right]e^{-nx}F(e^{2x})\\&=\left[\frac{x^m}{m!}\right]\sum_{i=0}^n f_i e^{(2i-n)x}\\&=\sum_{i=0}^n f_i (2i-n)^m\end{aligned}$$

$(2i-n)^m$ 可以线性筛求。只需要线性求出 $F(x)$ 的系数 $f_i$。

求导得到 $(x^2-1)F'(x)=(nx+2k-n)F(x)$。比较 $x^j$ 的系数，$(j-1)f_{j-1}-(j+1)f_{j+1}=nf_{j-1}+(2k-n)f_j$。递推即可。
