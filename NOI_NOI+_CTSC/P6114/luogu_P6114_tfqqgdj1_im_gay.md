## 算法介绍

Lyndon 串的定义：一个串 $s$ 的字典序严格小于其所有真后缀的字典序。

而 Lyndon 分解就是将一个串划分成若干 Lyndon 串 $w_1,w_2,\dots,w_k$ 使得 $w_1 \ge w_2 \ge \dots \ge w_k$。这种分解存在且唯一。

为什么说其“存在且唯一”呢？这是因为它可以通过简单的贪心过程求出，详情请见 [此篇题解](https://www.luogu.com.cn/article/6p6n6uok)。

> 省流：可以通过不断合并相邻字符串 $U<V$（字典序）得到 Lyndon 分解。

但是这看上去没有什么可实操性，我们要介绍的是 $\mathcal O(n)$ 求 Lyndon 分解的算法：Duval 算法！

## 算法实例

它的核心思想是 **增量构造**，通过在右侧添加字符 $c$ 不断维护当前分解结果。

我们维护当前前缀分解结果如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/cpg99yre.png)

> 设 $w_2>w_3$，且 $w_4$ 是 $w_3$ 前缀。
>
> ~~什么你问我图里面为什么是等号，我只能说懒得改了~~

有两种决策：$c$ 接在 $w_4$ 后，或者 $w_3+w_4+c$ 拼接成一个 Lyndon 串。

:::info[关于 $w_3+w_4+c$ 为何是 Lyndon 串]

注意到下面的算法要求 $w_3<w_4+c$，且 $w_4+c$ 自然是一个 Lyndon 串，而根据上面的 [神秘资料](https://www.luogu.com.cn/article/6p6n6uok)，这样拼接出来的还是 Lyndon 串。

$w_4+c$ 是 Lyndon 串是自然的，因为相当于将 $w_3$ 的最后一个字符自增，这对整串字典序的加成是最小的，所以 Lyndon 串的定义性质仍然满足。

:::

我们尝试将 $c$ 接在 $w_4$ 后，如果 $w_4+c$ 仍然是 $w_3$ 前缀，那么我们就加入；否则比较 $c$ 与 $w_3$ 中对应的字符 $c'$。

+ 如果 $c>c'$，使 $w_4+c$ 会造成 $w_4>w_3$，但是可以让 $w_3+w_4+c$ 成为一个新的 Lyndon 串；
+ 如果 $c<c'$，这会永久造成 $w_3>w_4$。

> $c=c'$ 其实对应了“$w_4+c$ 仍然是 $w_3$ 前缀”。

更一般地，我们把整个串 $s$ 实时看成三个部分：

+ 已经确定的 $s_1$；
+ 中间近似 Lyndon 串 $s_2$；
+ 未处理部分 $s_3$。

其中 $s_2$ 的结构是 $ww\dots w\overline w$，最后 $\overline w$ 是 $w$ 的前缀。

> 在上述例子中，$w_1,w_2$ 是 $s_1$；$w_3,w_4$ 是 $s_2$；以 $c$ 开头的部分是 $s_3$。

## 算法流程

我们的算法流程就是，试图将 $s_3$ 开头字符 $c$ 加入到 $s_2$。

具体地，我们用 $i,j$ 指向 $s_2,s_3$ 的开头位置，$k$ 指向 $c'$ 位置。

每回我们比较 $s_j,s_k$（其实就是上述的 $c,c'$）：

+ 如果 $s_j=s_k$：令 $j,k$ 自增，将 $j$ 添加到 $s_2$；
+ 如果 $s_j>s_k$：我们发现 $s_2s_j$ 是 Lyndon 串，令 $j$ 自增，$k$ 指向 $s_2$ 首字符；
+ 如果 $s_j<s_k$：这个时候 $s_2$ 已经无法拓展，我们需要用 $s_1$ 吞噬掉 $s_2$。具体地，$|w|=j-k$，我们从 $i$ 开始不断跳该长度直至无法再跳为止，此时仅剩余（实际例子中的）$w_3,w_4,c$，前面的循环节都归进了 $s_1$。此时我们重置 $j=i+1, k=i$。

贴一个 oiwiki 的代码。

```cpp
// duval_algorithm
vector<string> duval(string const& s) {
  int n = s.size(), i = 0;
  vector<string> factorization;
  while (i < n) {
    int j = i + 1, k = i;
    while (j < n && s[k] <= s[j]) {
      if (s[k] < s[j])
        k = i;
      else
        k++;
      j++;
    }
    while (i <= k) {
      factorization.push_back(s.substr(i, j - k));
      i += j - k;
    }
  }
  return factorization;
}
```

## 时间复杂度证明

这个东西的复杂度是不是对的呢？发现 $i$ 最多自增 $n$ 次，第二个内层循环（统计答案）也是 $\mathcal O(n)$ 次。考虑 $j$ 的跳跃，也即第一个内层循环。

> PS：说实话，这个分析我也没看懂。贴上 oiwiki 的分析吧，不过这个真有人会在意吗？
>
> 很容易发现，每一次在外层循环中找到的 Lyndon 串是比我们所比较过的剩余的串要长的，因此剩余的串的长度和要小于 $n$，于是我们最多在内层循环 $\mathcal O(n)$ 次．事实上循环的总次数不超过 $4n-3$，时间复杂度为 $\mathcal O(n)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;

string s;
int n, ans;

int main() {
    cin.tie(0)->sync_with_stdio(false);
    cin>>s;n=s.size();s=" "+s;
    for(int i=1;i<=n;){
        int j=i,k=i+1;
        while(k<=n&&s[j]<=s[k]){
            if(s[j]<s[k])j=i;
            else j++;
            k++;
        }
        while(i<=j){
            ans^=i+k-j-1;
            i+=k-j;
        }
    }
    cout<<ans;
}
```
