考虑记 $f_n$ 表示 $n$ 个点时的答案，$g_n$ 表示 $n$ 个点的竞赛图缩点后只有 $1$ 个 SCC 的连边方案数（要求 $g_0=0$），$h_n$ 表示 $n$ 个点的竞赛图随便连边的方案数，即 $h_n=2^{n\choose 2}$。

显然有 $g_n=h_n-\sum\limits_{i=0}^{n-1}{n\choose i}g_ih_{n-i}(n>0)$。考虑设 $f,g,h$ 的 EGF 分别为 $F,G,H$，有 $G=H-1-G(H-1)$，即 $G=\dfrac{H-1}H$。

注意到 $F=\sum\limits_{i=0}^{\infty}iG^i=\dfrac G{(1-G)^2}=H(H-1)$。

但是 $2\times 10^6$ 居然放 NTT。难评。
