不弱于区间逆序对，考虑以 $S$ 为块长分块。

对于散块对散块的贡献，直接依次加入树状数组，二维数点。单次复杂度为 $\displaystyle \mathcal{O}(m_iS \log n)$。

对于整块对其他部分的贡献，预处理出，$f_{x,y}$ 表示第 $x$ 块与前缀 $[1,y]$ 产生的贡献，然后暴力计算每个块的贡献。单次复杂度为 $\displaystyle \mathcal{O}(\frac{nm_i}{S})$。

简单平衡一下复杂度就是 $\displaystyle \mathcal{O}(n \sqrt{n \log n})$。空间离线逐块处理做到 $\mathcal{O}(n)$。
