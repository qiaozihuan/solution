提供一个不太像人的做法。

首先，注意到若 $[L\dots r]$ 是 $[L \dots R]$ 的 $\operatorname{border}$，则 $[L+1\dots r-1]$ 是 $[L+1 \dots R-1]$ 的 $\operatorname{border}$。可以发现，只要是一个长度 $\ge 2$ 的 $\operatorname{border}$，就必然可以通过唯一的长度比它少 $2$ 的一个 $\operatorname{border}$ 扩展而来，同时，若一个 $\operatorname{border}$ 可被扩展，那么显然它可扩展出的 $\operatorname{border}$ 显然也是唯一的。这启示我们可以对于每个空串及单个字符的串统计它们可以扩展得到的数量。

这个判定不难。左右分开考虑，显然答案是左端的 $\operatorname{LCP}$ 与右端 $\operatorname{LCP}$ 取 $\min$。这个可以使用 SA 和 ST 表完成。时间复杂度 $O(n\log n+nq)$。不知道能不能过，总之我没卡过。

考虑优化。复杂度瓶颈是 SA 和 ST 表预处理。SA 可以使用 SAM 优化，ST 表不太好弄。

考虑 ST 表实际上是在求 RMQ。那么有没有 $O(n)-O(1)$ RMQ？有的兄弟有的，可以用**四毛子**实现。

最终的复杂度为 $O(nq)$，应该能过了。
