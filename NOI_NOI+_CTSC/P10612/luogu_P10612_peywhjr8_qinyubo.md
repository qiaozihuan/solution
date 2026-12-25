[Box of Mirrors：一道有意思的构造题](https://www.luogu.com.cn/problem/P10612)

首先考虑什么样的 $\{a_i\}$ 才能有解。

首先 $\{a_i\}$ 得是一个排列，并且得是一个对换排列，即 $\forall i,a_i\ne i,a_{a_i}=i$，这是因为光路可逆。

其次，$\forall i\le n+m,a_i>n+m$，这是因为镜子是左下-右上型的，所以从左方或下方入射的光只能从右方或上方出来。

基于此，我们还可以得到一个更强一些的结论：$\forall 1\le i\le n，2n+m-i+1\le a_i\le 2(n+m)$，和 $\forall 1\le i\le m，n+m+1\le a_{n+i}\le 2(n+m)-i+1$，在图像上理解就是一束左下方入射的光只能往它的右上方走，如下图所示。

![](https://cdn.luogu.com.cn/upload/image_hosting/dwaj67pa.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/uu35vvip.png)

然后……我们发现，这就是充要条件了？

其必要性是显然的。接下来，我们将通过归纳地构造，证明其充分性。

我们将通过数学归纳法，证明当每束左下方入射的光都从它的右上方射出时，可以构造出一组合法的镜子。

上述命题当 $n=0$ 时显然成立，因为此时不存在左方或右方，那么题设条件等价于每一个下方入射的光都将从上方对应的出口射出。此时不需要放镜子。

现在，我们假设上述命题对于 $n-1$ 成立，试图推导出对于 $n$ 是成立的。

首先考虑第一行。

如果第一行左侧的光线（红色光）直接从右侧出去了，那么我们只需删除第一行并且什么也不用做。

![](https://cdn.luogu.com.cn/upload/image_hosting/b8v4mv42.png)

否则根据我们的假设，红色光只能从上方出去，不妨假设其要从第 $l$ 列上方出去，那么我们就可以确定第一行第 $l$ 列必然会放一面镜子。而此时第一行右侧的光线（绿色光）将会（在剩余的 $(n-1)$ 行看来）变成从第 $l$ 列上方射入：

![](https://cdn.luogu.com.cn/upload/image_hosting/73uoj98v.png)

而假设此时绿色光的出口在第 $l$ 列左侧，那么剩余 $(n-1)$ 行仍然是符合条件的。由归纳假设，存在一组合法的镜子。

![](https://cdn.luogu.com.cn/upload/image_hosting/p94t4ual.png)

若不然，即绿色光的出口在第 $l$ 列右侧，那么此时剩余 $(n-1)$ 行就不符合我们的假设（每束左下方入射的光都从它的右上方射出）了。

![](https://cdn.luogu.com.cn/upload/image_hosting/2pu70kiv.png)

不妨设其出口是第 $l_2$ 列下方，那么我们就在第一行、第 $l_2$ 列放一面镜子，那么绿色光就符合假设了。但是，考虑第 $l_2$ 行上方射入的光线（蓝色光），其将会（在剩余的 $(n-1)$ 行看来）变成从第 $l$ 列上方射入，我们又要考虑蓝色光的出口……

![](https://cdn.luogu.com.cn/upload/image_hosting/7m9i0pel.png)

容易发现，由于第 $l$ 列右边的列是有限的，所以上述步骤一定会在有限步之后终止，此时我们去掉第一行，剩下的 $(n-1)$ 行将会仍然符合假设。

于是，我们证明了上述条件（每束左下方入射的光都从它的右上方射出）的充分性，同时给出了一组构造性的解。

![](https://cdn.luogu.com.cn/upload/image_hosting/mdzocrug.png)

代码很好写，维护最上方是哪些光线就行了。

```cpp
#include <bits/stdc++.h>
using namespace std;
namespace QYB {
  int n, m, a[205], b[205], c[105], d[205], t[105][105];
  int main() {
    scanf("%d%d", &n, &m);
    for (int i = 1; i <= n + m; i++) {
      scanf("%d", a + i);
      a[i] = 2 * (n + m) + 1 - a[i];
      d[a[i]] = i - n;
    } for (int i = 1; i <= m; i++) b[i] = c[i] = i;
    for (int i = 1; i <= n; i++) {
      if (a[i] == i + m) continue;
      t[i][b[a[i]]] = 1;
      c[b[i + m] = b[a[i]]] = i + m;
      while (d[c[b[a[i]]]] > b[a[i]]) {
        t[i][d[c[b[a[i]]]]] = 1;
        swap(b[c[b[a[i]]]], b[c[d[c[b[a[i]]]]]]);
        swap(c[b[a[i]]], c[d[c[b[a[i]]]]]);
      }
    } for (int i = 1; i <= n; i++) {
      for (int j = 1; j <= m; j++) {
        printf("%d%c", t[i][j], " \n"[j == m]);
      }
    } return 0;
  }
} int main() { return QYB::main(); }
```
