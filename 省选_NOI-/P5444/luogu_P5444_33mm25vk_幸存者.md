考虑如果存在 $t_1<t_2$ 使 $(t_1+\lfloor\dfrac{t_1}{B}\rfloor)\bmod A = (t_2+\lfloor\dfrac{t_2}{B}\rfloor) \bmod A$，$t_1\bmod B=t_2\bmod B$。

那么不妨设 $t_2=t_1+xB$，则 $xB+x\equiv0\pmod A$，所以 $A\mid x(B+1)$，即 $x_{\min}=\dfrac{A}{\gcd(A,B+1)}$。

所以我们找到了最小循环节 $\dfrac{AB}{\gcd(A,B+1)}$，设其为 $k$。

对于一个区间 $[l,r]$：

- 若 $r-l+1\ge k+1$，直接输出 $k$，程序结束；
- 若 $l\bmod k\le r\bmod k$，则对区间 $[l\bmod k,r\bmod k]$ 染色；
- 否则，对区间 $[l\bmod k,k-1]$ 和区间 $[0,r\bmod k]$ 染色。

最终答案显然就是被染色的点的个数，但如果你用动态开点线段树显然存不下，所以可以考虑直接对所有区间左端点排序，然后随便搞一下就行了。

可以看一下代码：

```cpp
sort(v.begin(), v.end());
int last = v[0].first, now = last, ans = 0;
for (auto i : v)
{
	if (i.first > now)
	{
		ans += now - last + 1;
		last = i.first, now = i.second;
	}
	else now = max(now, i.second);
}
ans += now - last + 1;
```
