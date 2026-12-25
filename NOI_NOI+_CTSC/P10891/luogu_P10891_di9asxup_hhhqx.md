这能忍住不想笛卡尔树的 🥵🥵🥵

### [luogu - P10891 【烂题杯 Round 1】消灭劳嗝](https://www.luogu.com.cn/problem/P10891)
> 见原题。

先处理一下，变成 $\sum_{x<l\land r<y}{|S_x\cap S_y|} - \sum_{l\le x \le y \le r}{|S_x \cap S_y|}$，通过笛卡尔树可得 $O(n)$ 个区间，然后可以直接暴力算+拆，能做到单 log 了，但大概率被卡。

放到二维平面上，画一个左上角的三角形，容斥一下容易发现变成 $\sum_{1\le x \le y \le n}{|S_x \cap S_y|} - \sum_{1\le x \le y \le r}{|S_x \cap S_y|} - \sum_{l\le x \le y \le n}{|S_x \cap S_y|}$

第一个可直接算，后面的其实也可以直接算了。

但题解的做法是，把 $|S_x \cap S_y|$ 转成 $\min_{x \le i < y}{|S_i| - 1}$（在 $x=y$ 时不同），首先这些区间都是包含关系，然后考虑找到最大值，这个位置减一就是 $|S_x \cap S_y|$，然后又不存在 $\le |S_x \cap S_y|$ 的。

所以注意不是 $|S_x \cap S_y|=\min_{x < i \le y}{|S_i| - 1}$……

对一个 $S_i$，计算前面的 $x$ 个数，再计算后面 $y$ 个数，就可直接贡献了。确实舒服一点。

luogu submission：https://www.luogu.com.cn/record/298315450
