树剖，每次修改一条重链的前缀。

用栈维护这条重链的 $a$ 值颜色段。

这样能拆分成若干段 $b$ 的区间覆盖，线段树维护。

时间复杂度 $O((n+m)\log^2 n)$。

跑得很快。

[Submission](https://www.luogu.com.cn/record/227687324)
