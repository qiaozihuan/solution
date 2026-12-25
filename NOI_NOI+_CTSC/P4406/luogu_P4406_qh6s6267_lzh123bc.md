前置芝士：[辛普森积分](https://oi-wiki.org/math/numerical/integral/)

不难发现，此题可以用自适应辛普森积分。

那么怎么求 $f(a)$？

发现 $n\leq100$，每一次暴力得到直线 $x=a$ 与每个三角形相交线段，合并后线段长度就是 $f(a)$ 的值。

# 一些注意事项

- 要设置一个最小递归次数，防止精度过低

- 可以将要求的区间分段，提高精度

- 此题真的很卡精度，~~做好心理准备~~

[code](https://www.luogu.com.cn/paste/6s3mnzqu)
