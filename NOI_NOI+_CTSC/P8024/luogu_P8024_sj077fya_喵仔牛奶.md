# Solution

考慮線段樹。信息記錄區間中的最大值，標記記錄 $a,p,q$，表示對於區間中的 $x$，執行 $x\gets \min(\max(x+a,p),q)$。

信息的合併與標記對信息的作用是容易的，來考慮標記的複合。設後兩個標記是 $(a,p,q),(a',p',q')$。

$$
\begin{aligned}
x\gets& \min(\max(\min(\max(x+a,p),q)+a',p'),q') \\
=&\min(\max(\min(\max(x+a+a',p+a'),q+a'),p'),q')
\end{aligned}
$$

這步用了加法對 $\min/\max$ 的分配律。接下來我們來看：
$$
\begin{aligned}
&\max(\min(\max(A,B),C),D)\\
=&\min(\max(A,B,D),\max(C,D))
\end{aligned}
$$

這個不難理解，分討 $\min(\max(A,B),C)$ 和 $D$ 的大小關係容易證明。接下來：

$$
\begin{aligned}
x\gets&\min(\max(\min(\max(x+a+a',p+a'),q+a'),p'),q')\\
=&\min(\min(\max(x+a+a',p+a',p'),\max(q+a',p')),q')\\
=&\min(\max(x+a+a',p+a',p'),\max(q+a',p'),q')\\
=&\min(\max(x+a+a',\max(p+a',p')),\min(\max(q+a',p'),q'))
\end{aligned}
$$

可以發現，令 $a''=a+a'$，$p''=\max(p+a',p')$，$q''=\min(\max(q+a',p'),q')$，標記又變回了 $x\gets\min(\max(x+a'',p''),q'')$ 的形式。這樣就複合完了。

時間複雜度 $\mathcal{O}(n+q\log n)$。

# Code

給出主要部分。`ad`、`mx`、`mn` 分別表示上文的 $a,p,q$。

```cpp
struct info {
	LL mx; void set(int x) { mx = x; }
} s[N << 2];
struct tag {
	LL ad, mx, mn;
	void reset() { ad = 0, mx = -1e9, mn = 1e9; }
} tg[N << 2];
info merge(const info& x, const info& y) {
	return {max(x.mx, y.mx)};
}
info apply(const info& x, const tag& y) {
	return {min(max(x.mx + y.ad, y.mx), y.mn)};
}
tag compose(const tag& x, const tag& y) {	
	return {x.ad + y.ad, max(x.mx + y.ad, y.mx), min(max(x.mn + y.ad, y.mx), y.mn)};
}
```
