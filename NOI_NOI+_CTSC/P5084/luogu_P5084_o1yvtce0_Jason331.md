$$
\gdef\dis{\displaystyle}
$$

一道水紫。注意到 $n \le 4$，我们可以对 $n$ 进行分类讨论，但这是不优雅的，这里给一个通用解法。

考虑进行递推。

设 $x_i$ 为第 $i$ 个字母，设 $\dis f_i = \sum_{j = 1}^{n} x_j^i$。

于是进行一些容斥，我们显然有：

$$
\begin{aligned}
&f_i
\\
=& f_{i - 1}a_1 - \sum_{j = 1}^n \sum_{k = 1}^n [j \neq k] x_j^{i - 1} x_k
\\
=& f_{i - 1}a_1 - (f_{i - 2}a_{2} - \sum_{j = 1}^n \sum_{k = 1}^n \sum_{d = 1}^n [j \neq k] [j \neq d] x_j^{i - 2} x_k x_d)
\\
& \cdots
\\
= & \bigg (\sum_{j = 1}^{\min(n,i - 1)} (-1)^{j + 1} f_{i - j} a_j \bigg) - [n \ge i](-1)^{i + 1}ia_i
\end{aligned}
$$

注意最后一项的修正是必要的，你会发现最后一次推式子不能按前面的规则来。

复杂度 $O(m \min(n,m))$。

然后就是模拟题了。

因为我太懒了，$(-1)^k$ 用快速幂算的，给出代码的时间复杂度实际上是 $O(m \min(n,m) \log m)$，但也能通过。

```python
n,m = list(map(int,input().split()))
nl = [0] + list(map(int,input().split()))
ans = [0] * (m + 1)
for i in range(1,m + 1):
    for j in range(1,min(n,i - 1) + 1):
        ans[i] += pow(-1,j + 1) * ans[i - j] * nl[j]
    if n >= i:
        ans[i] += pow(-1,i + 1) * nl[i] * i
    ans[i] %= 10000029
print(ans[m])
```

如此简单，是不是？比分类讨论 $n$ 的做法好写多了。

如有助，勿忘赞。
