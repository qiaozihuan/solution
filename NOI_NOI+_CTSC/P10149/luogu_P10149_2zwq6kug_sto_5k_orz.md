怎么这年头 Ynoi 都有水题了 /jy。

非常好莫队水题。

对于每个元素，统计 $c_i=\sum\limits_{j=1}^{i-1} [a_j<a_i]$，这个用 BIT 维护一下即可。

不难发现每次加入一个元素产生的贡献即为 $\sum\limits_{i=l}^r[a_i=a_r](c_r-c_i)$。

统计 $\sum\limits_{i=l}^r[a_i=a_r]$ 与 $\sum\limits_{i=l}^r[a_i=a_r]c_i$ 即可进行计算。

删除同理可得。

复杂度 $\mathcal{O}(m\sqrt n)$。

[CODE](https://www.luogu.com.cn/paste/nvpv2ipo)
