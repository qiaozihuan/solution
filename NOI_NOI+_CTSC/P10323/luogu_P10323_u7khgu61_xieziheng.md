怒了，竟然没做出来这题。

赛时因为不会求偏导所以摆了，但显然不需要求。

先考虑对于固定 $v_i$ 后的答案是什么。

考虑 $\sum_{i=1}^{n} (ad_i+b-v_i)^2=\sum_{i=1}^{n} (ad_i+b)^2-2\sum_{i=1}^{n} (ad_i+b)v_i +\sum_{i=1}^{n} v_i^2=a^2\sum_{i=1}^{n} d_i^2+2ab\sum_{i=1}^{n} d_i+b^2n-2a\sum_{i=1}^{n} d_iv_i-2b\sum_{i=1}^{n} v_i+\sum_{i=1}^{n} v_i^2$。

记 $A=\sum_{i=1}^{n} d_i^2,B=\sum_{i=1}^{n} d_i,C=n,D=\sum_{i=1}^{n} d_iv_i,E=\sum_{i=1}^{n} v_i,F=\sum_{i=1}^{n} v_i^2$。

原式即 $Aa^2+2Bab+Cb^2-2Da-2Eb+F$。

以 $b$ 为主元，那么 $Cb^2+(2Ba-2E)b \geq - \frac {(2Ba-2E)^2} {4C}=- \frac {B^2a^2-2BEa+E^2} {C}$。

所以原式 $\geq Aa^2-2Da+F-\frac {B^2a^2-2BEa+E^2} {C}=
\frac {B^2a^2-2BEa+E^2} {C}=\frac {AC-B^2} {C}a^2+\frac {2BE-2CD} {C}a-\frac {E^2} {C} +F$。

再做一次，则原式 $\geq -\frac {(\frac {2BE-2CD} {C})^2} {4 \frac {AC-B^2} {C}}-\frac {E^2} {C} +F$

$=-\frac {(BE-CD)^2} {AC^2-B^2C}-\frac {E^2} {C} +F$

注意到 $A,B,C$ 是定值，所以只需要求出 $(BE-CD)^2,E^2,F$  的期望即可。

求 $F$ 是简单的，只需要分别求出 $v_i^2$ 的期望即可。

考虑 $(BE-CD)=\sum_{i=1}^{n} d_i \sum_{i=1}^{n} v_i-n\sum_{i=1}^{n} d_iv_i=\sum_{i=1}^{n} (B-nd_i)v_i$。

而 $B-nd_i$ 是常数，和求 $E^2$ 的期望类似。

只需要求对于定值 $a_1,\cdots,a_n$，$(\sum_{i=1}^{n} a_iv_i)^2$ 的期望即可。

这是一个经典套路，好像有一堆什么 OSU 题。

考虑 $f_{i,j}$ 表示 $(\sum_{k=1}^{i} a_kv_k)^j$ 的期望，那么把 $(\sum_{k=1}^{i} a_kv_k)^j$ 展开，就有 $f_{i,j}=\sum_{k=0}^{j} \binom{j}{k}f_{i-1,k}a_i^{j-k} \mathbb E[v_i^{j-k}]$。

这样就可以求出 $(BE-CD)^2$ 和 $E^2$ 的期望。
