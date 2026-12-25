**Upd on 2026/6/15**：修改了卡双哈希时间复杂度。

---

感性理解，有错请指出谢谢。

## 题目概括

卡双哈希~~~

## Hash 冲突

首先我们先了解 Hash 冲突：

[以下定义证明参考 OI-wiki](https://oi-wiki.org/string/hash/#hash-%E5%86%B2%E7%AA%81)

在一个以下称为大小为 d 的哈希表中，有 m 个**不同**键值对，此中至少发生一次冲突的概率为：

- $\displaystyle{p(m, d) \approx 1 - \exp(-\frac{m(m - 1)}{2d})}$

::::info[证明]
Hash **不冲突**概率为：$\displaystyle{\overline{p}(m, d) = \prod_{i = 1}^{m - 1}(1 - \frac{i}{d})}=\frac{d!}{d^n(d-m)!}$

根据泰勒公式：

$\displaystyle{\exp(x) = \sum_{k=0}^\infty \frac{x^k}{k!} = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \frac{x^4}{4!} + \dots}$

于是当 $x$ 趋于极小值时，$\exp(x)$ 趋近于 $1 + x$

$\displaystyle{\overline{p}(m, d) = \prod_{i = 1}^{m - 1}(1 - \frac{i}{d}) \approx \prod_{i = 1}^{m - 1}\exp(-\frac{i}{d}) = \exp(-\sum_{i = 1}^{m - 1}\frac{i}{d}) = \exp(-\frac{m(m-1)}{2d})}$

$\displaystyle{p(m, d) \approx 1 - \exp(-\frac{m(m-1)}{2d})}$
::::

## 卡单哈希

[P12200 Hash Killer Extra](https://www.luogu.com.cn/problem/P12200)

对于此题，哈希表键为哈希值，值为字符串。

$\displaystyle{p(m, d) \approx 1 - \exp(-\frac{m(m - 1)}{2d})}$（其中对于此题 $d = 26^n$，n 为字符串长度）

卡 Hash 要满足以下条件：

- $d$ 大于模数 $P$。

- $p(m, d)$ 尽可能小。

要让 $p(m, d)$ 尽可能小，相当于 $\exp(\displaystyle{\frac{m(m - 1)}{2d}})$ 尽可能大；

即让概率**尽可能高**最好满足 $\displaystyle{\frac{m(m - 1)}{2d}} \ge 1$，$m(m - 1) \ge 2d$（方便估算）

于是可得（前方一系列估算）：

- $d = 26^{n} \ge P$，$n$ 最小值大致为 7，$d = 26^7 = 8031810176$

- $m(m - 1) \ge 2d \Rightarrow m > \sqrt{2d} \approx 126743$

所以冲突概率 $p(m, d) \approx 0.6$

 （当 $m = 300000$ 时，每次生成长度为 $n = 7$ 的字符串，冲突概率 $p(m, d) \approx 1$）

于是我们不断**随机**找**不同**的字符串，然后检验这些字符串 Hash 是否冲突。

时间复杂度 $\Theta(m (n + \log{m}))$，具体见代码。

```cpp
const unsigned int Max26 = 321272408; // 321272407，7位26进制最大值

unsigned int pow26[10]; // 26 的次方
map<int, string> tong;

...

int main()
{
    ...
	len = log(P) / log(26) + 1;
	while (true)
	{
		V = myrand() % Max26, str = "";
		for (register int i = 0; i < len1; ++ i)
		{
			str = str + (char)(V / pow26[i] % 26 + 'a');
		}
		res = strhash(str, len, B, P); // 题目中的 hash 函数
		if (tong.find(res) != tong.end() && tong[res] != str) // 注意我们可能会生成相同的字符串，记得判重
		{
			cout << tong[res] << endl << str;
			return 0;
		}
		tong[res] = str;
	}
  ...
}
```

## 卡双哈希

[P12201 Hash Killer Phantasm](https://www.luogu.com.cn/problem/P12201)

对于此题，哈希表键为一对哈希值，值为一个字符串。

因此哈希表大小为 $d^2$ ，冲突概率即为 $p(m, d^2)$。

于是 $\displaystyle{m(m - 1) \ge 2d^2}$，又因为 $d \ge P$，

因此 $\displaystyle{m(m - 1) \ge 2P^2}$，$m > P$，$\Theta(m (n + \log{m}))$ 直接炸了。

考虑一个性质：

- 对于满足 $(B, P)$ Hash 冲突的字符串 $s_1$，$s_2$，以它们为 **“字符集”** 重新组成的任意两个**长度相同**的字符串 $S_1$，$S_2$，它们对于 $(B, P)$ 也是冲突的。

::::info[证明]
令 $H(s)$ 为字符串 $s$ 的哈希值，$n$ 为 $s_1$，$s_2$ 长度。

$H(s_1) \equiv H(s_2) \pmod{P}$

因此 $H(s_1) + H(s_1) \times B^n \equiv H(s_2) + H(s_2) \times B^n \pmod{P}$

所以 $H(s_1 + s_1) \equiv H(s_2 + s_2) \pmod{P}$

同理 $H(s_1) + H(s_2) \times B^n \equiv H(s_2) + H(s_1) \times B^n \pmod{P}$

得到 $H(s_1 + s_2) \equiv H(s_2 + s_1) \pmod{P}$

由此我们可以有许多组合 $S_1$，$S_2$，它们对于 $(B, P)$ 也是冲突的。
::::

由此我们可以先对 $(B_1, P_1)$ 寻找出 Hash 冲突字符串 $s_1$，$s_2$；

然后以 $s_1$，$s_2$ 为字符集，对于 $(B_2, P_2)$ 寻找出 Hash 冲突字符串。

### 分析时间复杂度

一系列估算——

- 第一步：先对 $(B_1, P_1)$ 寻找出 Hash 冲突字符串 $s_1$，$s_2$

  类比 卡单哈希。
  
  时间复杂度 $\Theta(m_1 (n_1 + \log{m_1}))$。

- 第二步：以 $s_1$，$s_2$ 为字符集，对于 $(B_2, P_2)$ 寻找出 Hash 冲突字符串

  $d_2 = 2^{n_2} \ge P_2$，$n_2$ 最小为 $30$，$d_2 = 1073741824$

  $m_2(m_2 - 1) \ge 2d_2 \Rightarrow m_2 \ge \sqrt{2d_2} \approx 46341$

  $p(m_2, d_2) \approx 0.6$
  
  时间复杂度 $\Theta(m_2 (n_2 \times n_1 + \log{m_2}))$。

  （当 $m_2 = 100000$ 时，每次生成长度为 $n_2 = 30$ 的字符串（字符集为 $s_1$，$s_2$），冲突概率 $p(m_2, d_2) \approx 1$）

具体见代码。

```cpp
const unsigned int Max26 = 321272408; // 321272407，7位26进制最大值
const unsigned int Max2 = 1073741824; // 1073741823，30位2进制最大值

unsigned int pow26[30], pow2[30];
map<int, string> tong;

...

int main()
{
    ...
    len1 = log(P1) / log(26) + 1;
	while (true)
	{
		V = myrand() % Max26, str = "";
		for (register int i = 0; i < len1; ++ i)
		{
			str = str + (char)(V / pow26[i] % 26 + 'a');
		}
		res = strhash(str, len1, B1, P1);
		if (tong.find(res) != tong.end() && tong[res] != str) // 判重
		{
			op[0] = tong[res], op[1] = str;
			break;
		}
		tong[res] = str;
	}

    ...
	len2 = log(P2) / log(2) + 1;
	while (true)
	{
		V = myrand() % Max2, str = "";
		for (register int i = 0; i < len2; ++ i)
		{
			str = str + op[V / pow2[i] % 2];
		}
		res = strhash(str, len2 * len1, B2, P2); // 字符集长度为 len1
		if (tong.find(res) != tong.end() && tong[res] != str) // 判重
		{
			cout << tong[res] << endl << str;
			break;
		}
		tong[res] = str;
	}

    ...
}
```
